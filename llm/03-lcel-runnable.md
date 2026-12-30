# LangChain LCEL과 Runnable

`|` 연산자로 처리 단계를 연결하는 LCEL의 갈래 구성, 가짜 채팅 모델, 재시도와 폴백 정리.

---

## 1. Runnable과 LCEL

LangChain의 각 처리 단계는 `invoke()`로 실행하는 **Runnable**이다. LCEL은 여러 Runnable을 `|`로 이어 하나의 체인으로 만드는 문법이다.

```python
from langchain_core.runnables import RunnableLambda

chain = RunnableLambda(lambda s: s.strip()) | RunnableLambda(lambda s: f"질문: {s}")
print(chain.invoke("  부산 출장 숙박비?  "))   # 질문: 부산 출장 숙박비?
```

---

## 2. 갈래가 필요한 이유

RAG에서는 질문이 두 곳에 필요하다. 하나는 문서 검색에, 다른 하나는 프롬프트에 그대로 전달된다.

```text
                 "부산 출장 숙박비?"
                         │
             ┌───────────┴───────────┐
             ▼                       ▼
         Retriever          RunnablePassthrough
             │                       │
             ▼                       ▼
          context                 question
             └───────────┬───────────┘
                         ▼
   {"context": [...], "question": "부산 출장 숙박비?"}
```

| 구성 요소 | 역할 |
| :--- | :--- |
| `RunnablePassthrough()` | 입력을 그대로 전달 |
| `RunnablePassthrough.assign(키=단계)` | 입력 딕셔너리에 키 추가 |
| `RunnableParallel(a=..., b=...)` | 여러 갈래를 실행해 딕셔너리로 모음 |

```python
from langchain_core.runnables import RunnableLambda, RunnableParallel, RunnablePassthrough

# 1. 기존 딕셔너리에 값 추가
enrich = RunnablePassthrough.assign(doc_id=lambda d: "DOC-HR-014")
print(enrich.invoke({"question": "부산 출장 일비는?"}))
# {'question': '부산 출장 일비는?', 'doc_id': 'DOC-HR-014'}

# 2. 여러 갈래 실행
both = RunnableParallel(
    upper=RunnableLambda(lambda s: s.upper()),
    length=RunnableLambda(lambda s: len(s)),
)
print(both.invoke("DOC-hr-002"))
# {'upper': 'DOC-HR-002', 'length': 10}
```

체인 안에서 딕셔너리를 사용하면 자동으로 `RunnableParallel`로 변환된다.

---

## 3. 가짜 채팅 모델

`langchain-core`는 API 호출 없이 체인을 테스트할 수 있는 모델을 제공한다.

| 모델 | 동작 | 용도 |
| :--- | :--- | :--- |
| `FakeListChatModel(responses=[...])` | 답변 목록을 순서대로 반환 | `invoke`, `batch` 테스트 |
| `GenericFakeChatModel(messages=iter([...]))` | 메시지 이터레이터 사용 | 스트리밍 테스트 |
| `ParrotFakeChatModel()` | 입력을 그대로 반환 | 프롬프트 확인 |

---

## 4. 재시도 (`with_retry`)

일시적인 오류가 발생하면 정해진 횟수까지 다시 실행한다.

```python
calls = {"n": 0}


def flaky(payload: str) -> str:
    calls["n"] += 1
    if calls["n"] < 3:
        raise RuntimeError(f"일시 오류 {calls['n']}")
    return f"{payload} 성공"


safe = RunnableLambda(flaky).with_retry(
    stop_after_attempt=3,
    wait_exponential_jitter=False,
)
print(safe.invoke("요청"))   # 요청 성공 (실제 호출 3회)
```

`stop_after_attempt`는 재시도 횟수가 아니라 **첫 호출을 포함한 전체 시도 횟수**이다.

---

## 5. 폴백 (`with_fallbacks`)

주 경로가 실패하면 대체 경로를 실행한다.

```python
def always_fail(payload: dict) -> str:
    raise RuntimeError("주 경로 실패")


def fallback_notice(payload: dict) -> str:
    return "지금은 답변할 수 없습니다. 담당자에게 문의해 주세요."


safe = RunnableLambda(always_fail).with_fallbacks([RunnableLambda(fallback_notice)])
print(safe.invoke({"question": "부산 출장 일비는?"}))
```

---

## 6. 두 종류의 재시도

| 구분 | 체인의 `with_retry()` | 서비스의 검증 반복문 |
| :--- | :--- | :--- |
| **대상** | 네트워크 오류 등 호출 실패 | 호출은 성공했으나 응답 형식이 잘못됨 |
| **다음 요청** | 같은 입력으로 다시 호출 | 직전 오류를 힌트로 추가해 다시 호출 |

```python
chain = build_result_chain(llm, contexts=contexts, user=user).with_retry(stop_after_attempt=2)

hint = ""
for attempt in range(1, MAX_ATTEMPTS + 1):
    prompt = q if not hint else f"{q}\n\n[직전 응답의 문제] {hint}"
    result = chain.invoke({"question": prompt})
    try:
        data = _extract_json(result.text)
        AnswerOut.model_validate(data)
        break
    except ValidationError as e:
        hint = _hint_from(e.errors(include_url=False))
```

반복문에서 모두 실패하면 미리 정해둔 폴백 답변을 `fallback_used=True`로 반환한다.

---

## 7. 핵심 정리

* 순서대로 처리할 때는 `|`, 갈래가 필요할 때는 `RunnableParallel`을 사용한다.
* 통신 오류와 응답 형식 오류는 원인이 다르므로 재시도 방법도 구분한다.
* 폴백이 실행되면 사용자에게는 안내 문구를, 개발자에게는 로그를 남긴다.
* 재시도할 때마다 비용이 발생하므로 최대 횟수를 정하고 사용량은 응답 검증 전에 기록한다.
