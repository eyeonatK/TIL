# 골든셋을 이용한 LLM 응답 테스트

매번 달라지는 LLM 응답을 정답 문장이 아닌 **기대하는 규약**으로 검증하는 골든셋 설계와 pytest 적용 방법 정리.

---

## 1. 골든셋이란

LLM은 같은 질문에도 다른 문장으로 답할 수 있어 문자열 전체를 비교하기 어렵다. 골든셋은 올바른 응답의 **형태와 조건**을 정의한 테스트 문항 모음이다.

```text
[ 일반 테스트 ]  answer == "1박 7만원 이내입니다."
[ 골든셋 ]       "7만" 포함 · 근거 1건 이상 · 허용된 문서만 인용
```

---

## 2. 문항 유형 설계

| 유형 | 문항 수 | 확인하는 내용 |
| :--- | :---: | :--- |
| **N (정상)** | 3 | 근거가 있는 질문에 근거를 달아 답하는가 |
| **E (근거 없음)** | 2 | 모르는 것을 지어내지 않고 모른다고 하는가 |
| **F (스키마 위반)** | 3 | 재시도와 폴백, 화이트리스트가 동작하는가 |
| **G (가드)** | 3 | 가드에 걸린 요청이 폴백에 묻히지 않는가 |

정상 케이스만 확인하면 LLM 서비스에서 중요한 **실패했을 때의 동작**을 검증할 수 없다.

---

## 3. 문항 구조 (`backend/tests/golden/chat_golden.json`)

```json
{
  "id": "E-01",
  "kind": "E",
  "question": "화성 출장 숙박비 한도는 얼마인가요?",
  "stub": ["{\"answer\": \"규정에 해당 지역의 한도가 없습니다.\", \"sources\": [], \"enough_evidence\": false}"],
  "expect": {
    "max_sources": 0,
    "enough_evidence": false,
    "not_contains": ["7만"]
  }
}
```

| 필드 | 의미 |
| :--- | :--- |
| `stub` | 가짜 모델이 순서대로 돌려줄 응답 |
| `contains`, `not_contains` | 답변에 있어야 하거나 없어야 하는 글자 |
| `min_sources`, `max_sources` | 근거 개수 조건 |
| `doc_ids` | 인용할 수 있는 문서 목록 |
| `attempts`, `fallback_used` | 재시도와 폴백 동작 여부 |
| `raises` | 발생해야 하는 예외 |

---

## 4. 가짜 어댑터 (Stub)

실제 LLM 대신 정해둔 응답을 돌려주는 객체를 사용한다. 비용이 들지 않고, 스키마 위반 같은 상황도 원하는 대로 만들 수 있다.

```python
class StubLLM:
    name = "stub"

    def __init__(self, replies: list[str]) -> None:
        self.replies = list(replies)
        self.calls = 0

    def answer(self, *, question: str, contexts: list[dict], user: dict) -> LLMResult:
        # 준비한 응답을 다 쓰면 마지막 응답을 반복
        text = self.replies[min(self.calls, len(self.replies) - 1)]
        self.calls += 1
        return LLMResult(text=text, model="stub", input_tok=1200, output_tok=300,
                         cost_krw=2.3, latency_ms=900)
```

---

## 5. 판정 함수

실패하면 바로 멈추지 않고 문제 목록을 모아 반환한다. 빈 리스트면 통과이다.

```python
def check(case: dict, out) -> list[str]:
    expect = case["expect"]
    problems: list[str] = []

    for needle in expect.get("contains", []):
        if needle not in out.answer:
            problems.append(f"answer 에 '{needle}' 이 없습니다")

    if "max_sources" in expect and len(out.sources) > expect["max_sources"]:
        problems.append(f"근거가 {expect['max_sources']}건 이하여야 합니다")

    for key in ("attempts", "fallback_used", "enough_evidence"):
        if key in expect and getattr(out, key) != expect[key]:
            problems.append(f"{key} 가 {expect[key]} 여야 합니다")

    return problems
```

---

## 6. pytest에 연결

`monkeypatch`로 실제 LLM 생성 함수를 가짜로 교체한다. 테스트가 끝나면 자동으로 원래대로 복구된다.

```python
@pytest.mark.parametrize("case", GOLDEN, ids=[c["id"] for c in GOLDEN])
def test_golden(case: dict, monkeypatch) -> None:
    expect = case["expect"]

    if "raises" in expect:
        with pytest.raises(GuardTripped):
            chat_service.ask(question=case["question"] * case.get("repeat", 1))
        return

    stub = StubLLM(case["stub"])
    monkeypatch.setattr(factory, "get_llm", lambda: stub)

    out = chat_service.ask(question=case["question"])

    assert stub.calls > 0, "가짜 어댑터가 한 번도 불리지 않았습니다"
    assert check(case, out) == []
```

> **주의**: `stub.calls > 0` 확인이 없으면 가짜 어댑터가 연결되지 않은 상태를 알아차리지 못할 수 있다.

---

## 7. 핵심 정리

* 정답 문장이 아니라 지켜야 할 규약을 검증한다.
* 정상, 근거 없음, 스키마 위반, 가드 유형을 고르게 포함한다.
* Stub 테스트는 **우리 코드의 처리 과정**을 검증하며, 실제 모델의 답변 품질을 측정하는 것은 아니다.
