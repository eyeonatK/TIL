# LLM 구조화 응답 (Structured Output)

근거 문서를 프롬프트에 전달하고, LLM의 응답을 JSON으로 받아 Pydantic으로 검증하는 방법 정리.

---

## 1. 전체 흐름

```text
질문 + 근거 문서
      │
      ▼
근거 목록을 문자열로 변환 (_context_block)
      │
      ▼
LLM 호출 (시스템 프롬프트에 출력 형식 명시)
      │
      ▼
응답에서 JSON 추출 (_extract_json)
      │
      ▼
Pydantic 검증 (AnswerOut)
```

---

## 2. 근거 문서를 프롬프트로 변환

모델은 파이썬 리스트를 직접 읽지 않으므로 근거 목록을 하나의 문자열로 만든다.

```python
def _context_block(contexts: list[dict]) -> str:
    lines = []
    for i, c in enumerate(contexts, 1):
        lines.append(
            f"[근거 {i}] {c.get('title')} {c.get('version')} · {c.get('locator')} "
            f"(유사도 {c.get('score', 0):.2f})\n{c.get('quote') or c.get('text') or ''}"
        )
    return "\n\n".join(lines) if lines else "(근거 문서 없음)"
```

근거가 0건일 때도 빈 문자열이 아니라 `(근거 문서 없음)`을 전달해 모델이 상황을 알 수 있게 한다.

---

## 3. 요청과 응답 모델

| 모델 | 방향 | 내용 |
| :--- | :--- | :--- |
| `ChatRequest` | 입력 | 사용자가 보낸 질문 |
| `AnswerSource` | 출력 부품 | 인용한 근거 한 개 |
| `AnswerOut` | 출력 | 답변, 근거 목록, 근거 충분 여부 |

```python
from typing import Literal

from pydantic import BaseModel, Field

DOC_IDS = Literal["DOC-HR-014", "DOC-PU-007", "DOC-SE-003"]


class ChatRequest(BaseModel):
    question: str = Field(min_length=2, max_length=2000)


class AnswerSource(BaseModel):
    doc_id: DOC_IDS = Field(description="인용한 문서 번호")
    title: str
    version: str
    locator: str = Field(description="문서 안 위치. 예: 제12조 · p.6")


class AnswerOut(BaseModel):
    answer: str = Field(description="한국어 답변 본문")
    sources: list[AnswerSource]
    enough_evidence: bool = Field(description="근거가 부족하면 False")
```

`Literal`로 문서 번호를 제한하면 모델이 존재하지 않는 문서를 인용했을 때 검증 단계에서 걸러진다.

---

## 4. 프롬프트에 출력 형식 명시

* `answer`, `sources`, `enough_evidence` 세 필드를 가진 JSON만 응답한다.
* 목록에 없는 문서 번호를 지어내지 않는다.
* 근거가 없으면 `sources`는 빈 목록, `enough_evidence`는 `false`로 둔다.
* 설명 문장이나 코드 펜스를 붙이지 않는다.

---

## 5. 코드 펜스 제거

프롬프트에 "JSON만 응답"이라고 작성해도 모델이 JSON을 백틱 코드 블록으로 감싸는 경우가 있다. 첫 글자가 백틱이면 JSON 파서가 바로 실패하므로 전처리가 필요하다.

```python
import json
import re


def _extract_json(text: str) -> dict:
    # 1. 코드 펜스로 감싼 경우 안쪽만 추출
    fenced = re.search(r"```(?:json)?\s*(\{.*?\})\s*```", text, re.S)
    raw = fenced.group(1) if fenced else text

    # 2. 앞뒤 설명 문장 제거
    start, end = raw.find("{"), raw.rfind("}")
    if start == -1 or end == -1:
        return {}

    try:
        return json.loads(raw[start : end + 1])
    except json.JSONDecodeError:
        return {}
```

JSON을 찾지 못하면 빈 딕셔너리를 반환하고, 이후 `AnswerOut` 검증에서 필수 필드 누락으로 처리된다.

---

## 6. LLM 호출 어댑터

외부 API 호출을 `ClaudeLLM` 클래스에 모아 서비스 계층이 특정 SDK에 직접 의존하지 않게 한다.

| 처리 | 내용 |
| :--- | :--- |
| **키 확인** | `SecretStr` 값이 비어 있으면 `ExternalServiceError` 발생 |
| **예외 변환** | SDK 예외를 `raise ... from exc`로 도메인 예외에 연결 |
| **사용량 정리** | 입력, 캐시, 출력 토큰 수집 |
| **비용과 시간** | 토큰 단가로 비용을 어림 계산하고 `perf_counter()`로 소요 시간 측정 |

---

## 7. 핵심 정리

* 프롬프트의 지시는 보장이 아니므로 **응답은 반드시 코드로 검증**한다.
* 근거가 부족하다고 말할 수 있는 필드(`enough_evidence`)를 응답 모델에 포함한다.
* 모델별 단가는 바뀔 수 있으므로 상수로 한곳에서 관리한다.
