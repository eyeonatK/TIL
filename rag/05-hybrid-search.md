# 하이브리드 검색 (벡터 + BM25)

의미를 찾는 벡터 검색과 단어를 찾는 BM25를 RRF로 결합하는 하이브리드 검색 정리.

---

## 1. 두 검색 방식의 차이

| 비교 항목 | 벡터 검색 | 키워드 검색 (BM25) |
| :--- | :--- | :--- |
| **기준** | 문장의 의미 | 단어의 빈도와 희소성 |
| **강점** | 표현이 달라도 비슷한 내용을 찾음 | 문서 번호, 직급, 금액처럼 정확한 단어에 강함 |
| **약점** | 고유 명사나 숫자를 놓칠 수 있음 | 동의어를 찾지 못함 |

---

## 2. BM25 키워드 검색

단어가 문서에 얼마나 자주 나오는지와 그 단어가 전체 문서에서 얼마나 드문지로 점수를 계산한다.

```bash
python -m pip install rank-bm25
```

```python
import re

from rank_bm25 import BM25Okapi


def _tokenize(text: str) -> list[str]:
    # 두 글자 이상의 한글, 영문, 숫자만 사용
    return [t for t in re.findall(r"[가-힣A-Za-z0-9]+", text or "") if len(t) > 1]


bm25 = BM25Okapi([_tokenize(text) for text in texts])
scores = bm25.get_scores(_tokenize(question))
```

문서와 질문은 **같은 토큰화 규칙**을 사용해야 한다.

---

## 3. 점수를 바로 더하지 않는 이유

벡터 유사도와 BM25 점수는 값의 범위가 다르다. 가중치를 두고 더하면 범위가 큰 점수가 결과를 좌우할 수 있다.

```text
벡터 유사도   0.48 ~ 0.91
BM25 점수     0 ~ 제한 없음
```

---

## 4. RRF (Reciprocal Rank Fusion)

점수 대신 각 검색 결과의 **순위**를 이용해 합친다.

```text
RRF = Σ 1 / (k + rank)      (k 기본값: 60)
```

```python
def fuse(vector_rows: list[dict], keyword_rows: list[dict], *, k: int = 60) -> list[dict]:
    merged: dict[int, dict] = {}
    for rows in (vector_rows, keyword_rows):
        for rank, row in enumerate(rows, 1):
            entry = merged.setdefault(row["chunk_id"], {**row, "_rrf": 0.0})
            entry["_rrf"] += 1.0 / (k + rank)
    return sorted(merged.values(), key=lambda r: r["_rrf"], reverse=True)
```

| 청크 | 벡터 순위 | 키워드 순위 | RRF 점수 |
| :--- | :---: | :---: | :--- |
| A | 1 | - | 1/61 = 0.0164 |
| B | 2 | 1 | 1/62 + 1/61 = 0.0325 |

두 검색에서 모두 상위에 있는 B가 최종 1위가 된다.

---

## 5. 벡터 유사도를 따로 유지하는 이유

RRF 점수는 순서를 정하는 값일 뿐, 질문과 실제로 관련이 있는지는 알려주지 않는다. BM25도 최고 점수로 나누어 정규화하면 문서에 없는 질문이라도 1위의 점수가 항상 1.0이 된다.

```text
문서에 없는 질문: "해외 출장 비즈니스석 기준은?"
      │
      ├── 정규화한 BM25 1위 = 1.0   (단어 '출장'만 겹쳐도 발생)
      └── 벡터 유사도               ← 근거 충분 여부는 이 값으로 판단
```

따라서 순서는 RRF로 정하고, 합격 여부는 원래 질문과의 벡터 유사도를 다시 계산해 판단한다.

---

## 6. Multi-Query

질문을 여러 표현으로 바꾸어 검색하면 사용자의 표현과 문서의 용어 차이를 줄일 수 있다.

| 순서 | 질의 | 예시 |
| :---: | :--- | :--- |
| 1 | 원래 질문 | `부산 출장비 얼마` |
| 2 | 동의어 추가 | `부산 출장비 얼마 여비 일비 숙박비 식비` |
| 3 | 핵심어만 남긴 질문 | 한 글자 단어를 제외한 질문 |

각 결과는 `chunk_id`를 기준으로 중복을 제거한다.

---

## 7. 핵심 정리

* 의미 검색과 단어 검색은 서로의 약점을 보완한다.
* 범위가 다른 점수는 직접 더하지 않고 RRF처럼 순위로 합친다.
* **정렬에 쓰는 점수**와 **근거 충분 여부를 판단하는 점수**를 구분한다.
