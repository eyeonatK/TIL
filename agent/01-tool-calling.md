# LLM 도구 호출 (Tool Calling)

모델이 필요한 도구와 인자를 선택하고, 애플리케이션이 실제 함수를 실행하는 도구 호출 루프 정리.

---

## 1. 동작 원리

모델은 함수를 직접 실행하지 않는다. 어떤 도구를 어떤 인자로 호출할지 **요청**하고, 실행은 우리 코드가 담당한다.

```text
사용자 질문 + 도구 목록
        │
        ▼
      LLM ──── tool_use (도구 이름, 인자) ────> 애플리케이션
        ▲                                         │
        │                                         ▼
        └──────── tool_result (실행 결과) ──── 도구 함수 실행

도구 요청이 없으면 → 최종 답변
```

### 기존 RAG와의 차이

| 비교 항목 | 기존 방식 | 도구 호출 방식 |
| :--- | :--- | :--- |
| **검색 여부** | 항상 검색 | 모델이 필요할 때 검색 |
| **검색어** | 사용자 질문 그대로 사용 | 모델이 결정 |
| **응답 형식** | JSON | 일반 문장 |

---

## 2. 도구 정의

```python
NAME = "search_documents"
SIDE_EFFECT = "none"          # 조회만 수행

SCHEMA = {
    "name": NAME,
    "description": "사내 규정 문서를 검색해 근거 문단을 돌려준다.",
    "input_schema": {
        "type": "object",
        "properties": {
            "query": {"type": "string", "description": "찾을 내용"},
        },
        "required": ["query"],
    },
}


def run(*, query: str, user: dict) -> dict:
    with session_scope() as session:
        found = LiveRetriever().search(question=query, user=user, session=session)
    return {"sources": found.sources, "passed": found.passed, "steps": found.steps}
```

모델은 `description`을 읽고 도구를 선택하므로 언제 사용하는 도구인지 명확하게 작성한다.

> **주의**: `user`는 스키마에 넣지 않고 애플리케이션이 직접 전달한다. 모델이 사용자 정보나 권한을 정할 수 없게 하기 위해서이다.

---

## 3. 도구 호출 루프

```python
MAX_TOOL_TURNS = 3
TOOLS = [search_documents.SCHEMA]
TOOL_RUNNERS = {search_documents.NAME: search_documents.run}

messages = [{"role": "user", "content": question}]
text = "(도구 호출 상한에 닿아 답을 마치지 못했습니다)"

for turn in range(1, MAX_TOOL_TURNS + 1):
    result = llm.answer_with_tools(messages=messages, tools=TOOLS, user=user)
    calls = result.extras.get("tool_calls") or []

    # 1. 도구를 요청하지 않으면 최종 답변
    if not calls:
        text = result.text
        break

    # 2. 모델의 응답을 대화 기록에 그대로 추가
    messages.append({"role": "assistant", "content": result.extras["blocks"]})

    # 3. 도구를 실행하고 결과 전달
    blocks = []
    for c in calls:
        runner = TOOL_RUNNERS.get(c.name)
        out = runner(**c.args, user=user) if runner else {"error": f"모르는 도구: {c.name}"}
        blocks.append({
            "type": "tool_result",
            "tool_use_id": c.id,
            "content": json.dumps(out, ensure_ascii=False, default=str),
        })
    messages.append({"role": "user", "content": blocks})
```

| 항목 | 이유 |
| :--- | :--- |
| `MAX_TOOL_TURNS` | 도구 호출이 끝없이 반복되는 상황 방지 |
| `tool_use_id` | 어떤 요청에 대한 결과인지 연결 |
| 모르는 도구 처리 | 예외로 중단하지 않고 모델에게 오류 전달 |

---

## 4. 대화 기록의 구조

```text
1  user        질문
2  assistant   tool_use      (search_documents 요청)
3  user        tool_result   (검색 결과)
4  assistant   최종 답변
```

모델은 이전 호출을 기억하지 않으므로 매번 전체 대화 기록을 다시 전달한다.

---

## 5. 핵심 정리

* 모델은 도구를 **선택**하고, 애플리케이션은 도구를 **실행**한다.
* 출처는 모델에게 다시 묻지 않고 도구의 실행 결과를 그대로 사용한다.
* 반복 횟수에는 반드시 상한을 둔다.
* 사용자 정보와 권한은 모델이 만든 인자가 아닌 서버의 값을 사용한다.
