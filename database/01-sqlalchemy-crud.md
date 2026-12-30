# SQLAlchemy CRUD 기초

SQLAlchemy ORM의 Session 동작 원리와 등록, 조회, 수정, 삭제 및 `select()` 조건 작성법 정리.

---

## 1. 기본 흐름

```text
DB 연결 → 테이블 Model 정의 → Session 생성 → Insert / Select / Update / Delete
```

ORM은 테이블의 행을 파이썬 객체로 다룬다. SQL을 직접 작성하는 대신 객체를 추가하거나 속성을 변경한다.

---

## 2. Session 주요 메서드

| 메서드 | 역할 |
| :--- | :--- |
| `session.add(obj)` | 저장 대상으로 등록 (아직 DB에 전달되지 않음) |
| `session.add_all([...])` | 여러 건을 한 번에 등록 |
| `session.flush()` | 등록한 내용을 SQL로 전송 (아직 확정 아님) |
| `session.commit()` | 변경 확정 |
| `session.rollback()` | 확정 전 변경을 모두 되돌림 |
| `session.get(Model, key)` | 기본키로 한 건 조회 (없으면 `None`) |
| `session.delete(obj)` | 객체 단위 삭제 |
| `session.refresh(obj)` | DB에서 다시 읽어 객체 갱신 |
| `session.close()` | 연결 반납 (`with` 사용 시 자동) |

### flush와 commit의 차이

```text
add()  ──────>  flush()  ──────>  commit()
저장 대상 등록     SQL 전송          변경 확정
                 (rollback 가능)   (다른 세션에서도 조회 가능)
```

자동 발급된 id나 제약 조건 위반은 `flush()` 시점에 확인할 수 있다.

---

## 3. 등록, 수정, 삭제

```python
from demo_models import Department, Document, SessionLocal

with SessionLocal() as session:
    # Create
    session.add(Department(id="HR", name="인사"))
    session.flush()
    session.add(Document(id="DOC-HR-012", title="출장 여비 규정", dept_id="HR", page_count=18))
    session.commit()

with SessionLocal() as session:
    # Update: 별도 메서드 없이 객체의 속성을 변경
    document = session.get(Document, "DOC-HR-012")
    document.page_count = 20
    session.commit()

    # Delete
    session.delete(document)
    session.commit()
```

---

## 4. SELECT 조건 작성

| 도구 | 예시 | 의미 |
| :--- | :--- | :--- |
| `select(Model)` | `select(Document)` | 전체 열 조회 |
| `select(열, 열)` | `select(Document.id, Document.title)` | 필요한 열만 조회 |
| `.where()` | `.where(Document.page_count >= 20)` | 조건 (이어 쓰면 AND) |
| `and_()`, `or_()` | `.where(or_(A == 1, B < 10))` | 조건 묶기 |
| `.in_()` | `Document.dept_id.in_(["SE", "PMO"])` | 목록 포함 여부 |
| `.like()`, `.ilike()` | `Document.title.like("%규정%")` | 부분 일치 (`ilike`는 대소문자 무시) |
| `.is_(None)` | `Document.effective_date.is_(None)` | NULL 여부 |
| `.order_by()` | `.order_by(desc(Document.page_count))` | 정렬 |
| `.limit()`, `.offset()` | `.limit(10).offset(20)` | 개수 제한, 건너뛰기 |
| `func.count()` 등 | `select(func.sum(Document.page_count))` | 집계 |
| `.group_by()`, `.having()` | `.group_by(Document.dept_id)` | 묶기, 집계 결과 조건 |

```python
from sqlalchemy import desc, func, select

with SessionLocal() as session:
    # 여러 건 조회
    stmt = (
        select(Document)
        .where(Document.dept_id == "HRGA")
        .order_by(desc(Document.page_count))
        .limit(3)
    )
    documents = session.scalars(stmt).all()

    # 값 하나 조회
    total = session.scalar(select(func.count()).select_from(Document))
```

---

## 5. JOIN

문서 id와 부서명을 함께 조회하려면 두 테이블을 연결한다.

```python
stmt = (
    select(Document.id, Department.name)
    .join(Department, Document.dept_id == Department.id)
    .where(Department.name == "보안팀")
)

for doc_id, dept_name in session.execute(stmt):
    print(doc_id, dept_name)
```

| 실행 메서드 | 반환 |
| :--- | :--- |
| `session.scalars(stmt)` | 첫 번째 열(객체)만 모은 결과 |
| `session.scalar(stmt)` | 첫 번째 행의 첫 번째 값 |
| `session.execute(stmt)` | 여러 열을 가진 행 |

---

## 6. 핵심 정리

* `commit()`을 호출하지 않으면 변경 내용이 DB에 남지 않는다.
* 수정은 객체의 속성을 바꾸고 `commit()`하는 것으로 끝난다.
* NULL 비교는 `== None` 대신 `.is_(None)`을 사용한다.
* 결과가 예상과 다르면 `print(stmt)`로 만들어진 SQL을 먼저 확인한다.

---

## 7. 참고 레퍼런스

- [SQLAlchemy 2.0 - ORM API Features for Querying](https://docs.sqlalchemy.org/en/20/orm/queryguide/api.html)
