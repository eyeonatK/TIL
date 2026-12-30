# pgvector 벡터 검색

질문과 의미가 가까운 청크를 찾는 벡터 검색의 원리, 거리 연산자, HNSW 인덱스 적용 방법 정리.

---

## 1. 벡터 검색 흐름

```text
[ 적재 ]  청크 본문 ──( 임베딩 )──> 벡터 ──> chunks.embedding 저장

[ 검색 ]  질문 ──( 같은 모델로 임베딩 )──> 질문 벡터
                                          │
                                          ▼
                              거리가 가까운 청크 순으로 정렬
```

문장의 의미를 숫자 배열로 바꾸어 비교하므로 단어가 정확히 같지 않아도 비슷한 내용을 찾을 수 있다.

---

## 2. pgvector 거리 연산자

| 연산자 | 이름 | 의미 | 인덱스 연산자 클래스 |
| :---: | :--- | :--- | :--- |
| `<=>` | 코사인 거리 | 두 벡터의 방향 차이 (`1 - 코사인 유사도`) | `vector_cosine_ops` |
| `<->` | L2 거리 | 두 점 사이의 직선 거리 | `vector_l2_ops` |
| `<#>` | 내적의 음수 | 두 벡터의 내적에 마이너스를 붙인 값 | `vector_ip_ops` |

세 연산자 모두 **값이 작을수록 가깝다**. 따라서 오름차순으로 정렬한다.

---

## 3. SQLAlchemy로 검색

```python
def vector_search(session: Session, query_vec: list[float], *, limit: int = 12) -> list[dict]:
    if not query_vec:
        return []

    distance = Chunk.embedding.cosine_distance(query_vec).label("distance")
    stmt = (
        select(Chunk, DocumentVersion, Document, distance)
        .join(DocumentVersion, Chunk.version_id == DocumentVersion.id)
        .join(Document, DocumentVersion.doc_id == Document.id)
        .where(Chunk.embedding.is_not(None))
        .order_by("distance")
        .limit(limit)
    )
    return [
        _row(chunk, version, doc, 1.0 - float(dist))
        for chunk, version, doc, dist in session.execute(stmt)
    ]
```

DB는 거리를 기준으로 정렬하고, 화면에는 이해하기 쉽도록 `1 - 거리`로 계산한 유사도를 전달한다.

```text
거리 0.09  →  유사도 0.91   (가까움)
거리 0.52  →  유사도 0.48   (멂)
```

---

## 4. HNSW 인덱스

인덱스가 없으면 모든 벡터와 거리를 계산한다. HNSW는 가까운 벡터끼리 연결한 그래프를 이용해 일부만 탐색하는 근사 검색 인덱스이다.

```sql
CREATE INDEX chunks_embedding_hnsw
ON chunks USING hnsw (embedding vector_cosine_ops);
```

> **주의**: 인덱스의 연산자 클래스와 검색에 사용하는 연산자가 같아야 한다. `vector_cosine_ops`로 만든 인덱스는 `<=>` 검색에만 사용된다.

### 실행 계획 확인

```sql
EXPLAIN ANALYZE
SELECT id FROM chunks
ORDER BY embedding <=> CAST(:q AS vector)
LIMIT 5;
```

데이터가 적을 때는 PostgreSQL이 전체 탐색을 선택할 수 있고, 인덱스를 사용해도 속도 차이가 거의 나타나지 않는다.

---

## 5. 핵심 정리

* 문서와 질문은 반드시 같은 임베딩 모델을 사용한다.
* 거리는 작을수록, 유사도는 클수록 가깝다.
* 같은 내용이 여러 번 저장되어 있으면 상위 결과가 중복으로 채워질 수 있다.
* HNSW는 근사 검색이므로 속도와 정확도를 함께 확인한다.
