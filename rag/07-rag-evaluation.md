# RAG 검색 평가와 골든셋 운영

질문과 정답 위치를 정의한 골든셋으로 검색 정확도를 측정하고, 오답을 분석해 개선하는 과정 정리.

---

## 1. 검색 평가와 답변 평가

| 구분 | 확인 내용 | 채점 방법 | 지표 |
| :--- | :--- | :--- | :--- |
| **검색 평가** | 정답 청크를 가져왔는가 | 규칙 | Hit@k, Recall@k, MRR, nDCG |
| **답변 평가** | 근거에 맞게 질문에 답했는가 | 사람 또는 LLM | 근거 충실도, 답변 적합도 |

답변이 잘못되었을 때 검색과 생성 중 어디가 문제인지 알 수 있도록 두 평가를 구분한다.

---

## 2. 질문 유형

| 유형 | 작성 방법 |
| :--- | :--- |
| **단일 조항** | 조항 하나에 답이 있는 질문 |
| **표 안의 조건 조합** | 표의 행과 열을 함께 확인해야 하는 질문 |
| **개정 전후 비교** | 이전 버전의 내용을 묻는 질문 |
| **타 부서 문서 참조** | 보안 등급이 높은 문서의 내용을 묻는 질문 |
| **규정에 없는 사항** | 어떤 문서에도 답이 없는 질문 |

---

## 3. 골든셋 작성 순서

1. 문서 번호, 현행 버전, 보안 등급을 목록으로 정리한다.
2. 문서와 질문 유형별로 만들 문항 수를 배분한다.
3. 사용자가 실제로 입력할 말투로 질문을 작성한다.
4. 원본 문서를 열어 정답 위치를 확인한다.
5. 정답 청크에 실제로 있는 키워드를 1~2개 고른다.
6. 답이 없는 질문, 과거 버전 질문 등에 필요한 항목을 추가한다.
7. 점검 후 `v1`로 확정하고, 이후 변경할 때마다 버전을 올린다.

```yaml
meta:
  name: 사내 규정 골든셋
  version: v1
  threshold: 0.55     # 임베딩 모델을 바꾸면 다시 측정

items:
  - id: T01
    question: 1~2급 직원의 숙박비 상한은 얼마인가요?
    type: 표 안의 조건 조합
    expect_doc: DOC-HR-014
    expect_version: v2.0
    expect_kind: 표
    expect_keywords: ["100,000"]

  - id: T02
    question: 해외 출장 시 비즈니스석 탑승 기준이 어떻게 되나요?
    type: 규정에 없는 사항
    unanswerable: true
```

---

## 4. 채점 규칙

```python
def judge(item: dict, hits: list[dict], threshold: float) -> tuple[bool, str]:
    best = max((h["score"] for h in hits), default=0.0)

    # 1. 답이 없는 질문은 임계값을 넘지 않아야 정답
    if item.get("unanswerable"):
        ok = best < threshold
        return ok, "근거 부족 정상" if ok else f"임계값 초과({best:.2f})"

    if best < threshold:
        return False, f"임계값 미달({best:.2f})"

    # 2. 문서, 버전, 종류, 키워드가 모두 맞는 청크가 있으면 정답
    for h in hits:
        if h.get("doc_id") != item.get("expect_doc"):
            continue
        if item.get("expect_version") and h.get("version") != item["expect_version"]:
            continue
        if item.get("expect_kind") and h.get("kind") != item["expect_kind"]:
            continue
        if not all(k in h.get("text", "") for k in item.get("expect_keywords") or []):
            continue
        return True, f"{h['doc_id']} {h['version']} · {h['locator']}"

    return False, "정답 문서가 상위에 없음"
```

---

## 5. 설정별 비교

같은 문항으로 기능을 하나씩 추가하며 정확도를 비교한다.

```bash
python evals/run_eval.py --config "기본 검색" --no-save
python evals/run_eval.py --config "+ Multi-Query" --no-save
python evals/run_eval.py --config "+ 하이브리드" --no-save
```

전체 정확도뿐 아니라 **유형별 정확도와 오답 사유**를 함께 저장해야 다음에 개선할 부분을 정할 수 있다.

---

## 6. 문서 개정 시 점검

문서가 바뀌면 골든셋의 정답 위치도 틀어질 수 있다. 다음 항목은 모델 없이 코드로 확인할 수 있다.

| 확인 항목 | 오류의 의미 |
| :--- | :--- |
| 문서가 DB에 있는가 | 번호 오류 또는 문서 폐기 |
| 해당 버전이 있고 현행인가 | 개정으로 버전 변경 |
| 버전에 청크가 있는가 | 적재되지 않음 |
| 표 청크가 있는가 | 표가 조항으로 잘못 분류됨 |
| 키워드가 한 청크에 모두 있는가 | 내용 변경 또는 청킹 위치 변경 |

```text
적재 상태 점검 → 정답 위치 점검 → 후보 문항 생성 → 사람이 검수 → 새 버전 확정 및 측정
└────────────────── 자동 ──────────────────┘   └── 수동 ──┘   └────── 자동 ──────┘
```

---

## 7. 핵심 정리

* 답이 없는 질문을 포함해야 지어내는 문제를 확인할 수 있다.
* 운영 중 실패한 질문을 새 문항으로 추가하되, 한쪽으로 치우치지 않도록 무작위 문항을 섞는다.
* 문항 후보는 자동으로 만들 수 있지만 최종 채택은 문서 담당자가 검수한다.
* 비교할 때는 같은 버전의 골든셋을 사용한다.
