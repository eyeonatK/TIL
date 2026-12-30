# 여러 도구 연결과 문서 초안 생성

검색 도구에 문서 초안 작성 도구를 추가하고, 도구별 실행 결과를 구분해 응답하는 방법 정리.

---

## 1. 여러 도구의 연속 실행

```text
"부산 출장 숙박비 기준을 찾아서 출장 신청서를 써줘"
      │
      ▼
1회차  search_documents  → 규정 검색
      │
      ▼
2회차  create_draft      → 신청서 초안 저장
      │
      ▼
3회차  도구 요청 없음      → 최종 답변
```

---

## 2. 도구의 부작용 등급

도구가 시스템에 주는 영향을 구분해 둔다.

| 등급 | 의미 | 예시 |
| :--- | :--- | :--- |
| `none` | 조회만 수행 | `search_documents` |
| `internal` | 내부 데이터 변경 | `create_draft` |
| 외부 실행 | 외부로 전송되어 되돌리기 어려움 | Slack 메시지 전송 |

영향이 큰 도구일수록 사람의 승인을 받도록 설계한다.

---

## 3. 초안 작성 도구

```python
NAME = "create_draft"
SIDE_EFFECT = "internal"
DOC_TYPES = ("국내출장 신청서",)

SCHEMA = {
    "name": NAME,
    "description": "업무 문서 초안을 만들어 저장한다. 양식이 정해진 문서를 쓸 때 부른다.",
    "input_schema": {
        "type": "object",
        "properties": {
            "doc_type": {"type": "string", "enum": list(DOC_TYPES)},
            "fields": {"type": "object", "description": '양식의 칸과 값. 예: {"출장지": "부산"}'},
        },
        "required": ["doc_type", "fields"],
    },
}


def run(*, run_id: str, doc_type: str, fields: dict, user: dict) -> dict:
    if doc_type not in DOC_TYPES:
        return {"error": f"모르는 양식입니다: {doc_type}"}

    rows = {k: str(v) for k, v in fields.items()}
    # 작성자 정보는 모델이 아닌 서버의 값으로 채운다
    rows["성명 / 소속"] = f"{user.get('name', '')} / {user.get('dept', '')}"
    body = "\n".join([f"[{doc_type}]", *(f"{k}: {v}" for k, v in rows.items())])

    with session_scope() as session:
        session.add(Draft(run_id=run_id, doc_type=doc_type, fields=rows, body=body))
    return {"doc_type": doc_type, "fields": rows, "body": body}
```

스키마에 `enum`을 지정했더라도 실행 함수에서 값을 다시 확인한다.

---

## 4. 도구마다 다른 서버 인자 전달

```python
server_args = {
    search_documents.NAME: {"user": user},
    create_draft.NAME: {"user": user, "run_id": run_id},
}

out = runner(**c.args, **server_args[c.name])
```

모델이 만든 인자(`c.args`)와 서버가 채우는 인자를 구분할 수 있다.

---

## 5. 트러블슈팅: 출처가 사라지는 문제

### 문제

검색 후 초안을 만들면 답변의 근거 문서가 0건으로 표시되었다.

### 원인

모든 도구의 결과를 변수 하나(`last_out`)에 저장해 초안 결과가 검색 결과를 덮어썼다.

```text
search_documents 실행 → last_out = {"sources": [3건], ...}
create_draft 실행     → last_out = {"doc_type": ..., "body": ...}   ← sources 사라짐
```

### 해결

초안 결과를 별도의 변수에 저장한다.

```python
if runner and c.name == create_draft.NAME:
    made = out
elif runner:
    last_out = out
```

응답 모델에도 초안 필드를 별도로 추가한다.

```python
class DraftOut(BaseModel):
    doc_type: str
    fields: dict[str, str]
    body: str


class AskOut(AnswerOut):
    # ...
    draft: DraftOut | None = None
```

도구가 오류를 반환한 경우를 구분하기 위해 `body`가 있을 때만 초안으로 전달한다.

```python
draft = made if made and "body" in made else None
```

---

## 6. 핵심 정리

* 도구가 늘어나면 결과의 성격에 따라 저장할 변수를 나눈다.
* 작성자, 실행 번호 같은 값은 서버에서 채운다.
* 화면에는 초안이며 아직 전송되지 않았다는 사실을 명확히 표시한다.
