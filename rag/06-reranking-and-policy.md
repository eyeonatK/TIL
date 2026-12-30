# 정책 필터와 리랭킹 (Reranking)

검색 후보에서 권한이 없는 문서를 제외하고, 크로스 인코더로 순위를 다시 매긴 뒤 근거 충분 여부를 판단하는 과정 정리.

---

## 1. 전체 검색 파이프라인

```text
질문
 │
 ▼
질의 재작성 (Multi-Query)
 │
 ▼
벡터 검색 + 키워드 검색 → RRF
 │
 ▼
정책 필터 (버전, 보안 등급)
 │
 ▼
리랭킹 (상위 3건)
 │
 ▼
임계값 판정 ── 미달 → 근거 부족 응답 (LLM 호출 안 함)
 │
 ▼
LLM 답변 생성
```

---

## 2. 정책 필터

| 정책 | 기본 동작 |
| :--- | :--- |
| **문서 버전** | 현행 버전만 검색, 질문에 `개정 전` 등이 있으면 과거 버전 포함 |
| **보안 등급** | 사용자의 권한보다 높은 등급의 문서 제외 |

리랭킹 전에 필터를 적용해야 제외될 문서가 상위 자리를 차지하지 않는다. 또한 권한 판단은 LLM에게 맡기지 않고 코드에서 처리한다.

---

## 3. 바이 인코더와 크로스 인코더

| 비교 항목 | 바이 인코더 (벡터 검색) | 크로스 인코더 (리랭킹) |
| :--- | :--- | :--- |
| **입력** | 질문과 문서를 따로 임베딩 | 질문과 문서를 한 쌍으로 함께 입력 |
| **속도** | 빠름 (문서 벡터를 미리 계산) | 느림 (쌍마다 계산) |
| **정확도** | 상대적으로 낮음 | 상대적으로 높음 |
| **사용 위치** | 전체 문서에서 후보 추출 | 추출한 후보의 순위 조정 |

빠른 방법으로 후보를 줄인 다음 정확한 방법으로 다시 정렬한다.

---

## 4. 크로스 인코더 어댑터

```python
import math

import torch
from sentence_transformers import CrossEncoder


def _sigmoid(x: float) -> float:
    if x >= 0:
        return 1.0 / (1.0 + math.exp(-x))
    z = math.exp(x)
    return z / (1.0 + z)


class LocalCrossEncoder:
    name = "cross_encoder"

    def __init__(self, folder: str, max_length: int) -> None:
        self._model = CrossEncoder(
            folder, max_length=max_length, activation_fn=torch.nn.Identity()
        )

    def score_pairs(self, query: str, texts: list[str]) -> list[float]:
        if not texts:
            return []
        raw = self._model.predict([[query, t] for t in texts], show_progress_bar=False)
        return [round(_sigmoid(float(x)), 4) for x in raw]
```

* `Identity()`로 모델의 원래 점수를 받은 뒤 sigmoid로 0~1 범위로 변환한다.
* 모델은 처음 여는 데 시간이 걸리므로 생성 함수에 `@lru_cache`를 적용해 한 번만 불러온다.

---

## 5. 리랭커 교체

설정값에 따라 두 방식을 바꾸어 사용할 수 있다.

```bash
# .env
RERANKER=cross_encoder        # 모델 없이 사용하려면 simple
RERANK_MODEL_DIR=../models/bge-reranker-v2-m3
```

| 방식 | 점수 계산 |
| :--- | :--- |
| `simple` | 벡터 유사도 70% + 질문 단어 포함 비율 30% (표는 소폭 가산) |
| `cross_encoder` | 모델이 질문과 본문을 함께 읽고 계산 |

---

## 6. 임계값 판정

리랭커마다 점수의 의미가 다르므로 합격선도 구분한다.

```python
def judge_gate(rows: list[dict]) -> tuple[float, float, bool]:
    settings = get_settings()
    if any(r.get("rerank_by") == "cross_encoder" for r in rows):
        best = max((float(r.get("rerank_score", 0.0)) for r in rows), default=0.0)
        threshold = settings.rerank_threshold
    else:
        best = max((float(r.get("score", 0.0)) for r in rows), default=0.0)
        threshold = settings.retrieval_threshold
    return best, threshold, best >= threshold
```

임계값을 넘지 못하면 LLM을 호출하지 않고 근거 부족으로 응답한다. 비용을 줄이면서 모델이 답을 지어낼 가능성도 낮출 수 있다.

---

## 7. 핵심 정리

* 순서는 **검색 → 정책 필터 → 리랭킹 → 판정**이다.
* 보안 등급과 버전 정책은 프롬프트가 아닌 코드로 강제한다.
* 모델이나 리랭커를 바꾸면 임계값도 다시 측정한다.
* 만료된 버전이 제외된 경우 그 사실을 사용자에게 함께 알려준다.
