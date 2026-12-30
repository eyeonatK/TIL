# 초기 데이터 적재와 비밀번호 해시

개발용 초기 데이터(Seed)를 반복 실행해도 안전하게 적재하는 방법과 비밀번호 해시 저장, 인증 실패 예외 추가 정리.

---

## 1. Seed 데이터

개발과 테스트에 필요한 기본 데이터를 코드로 관리하면 DB를 초기화해도 같은 상태를 다시 만들 수 있다.

```text
backend/app/db/
├── seed_data.py     # 부서, 사용자, 문서 데이터 (값만 정의)
└── seed.py          # DB에 적재하는 로직
```

데이터와 적재 로직을 분리하면 값이 바뀌어도 로직을 수정하지 않아도 된다.

```python
# seed_data.py
DEPARTMENTS: list[dict] = [
    {"id": "HRGA", "name": "인사총무"},
    {"id": "SE", "name": "보안팀"},
]
```

---

## 2. 사용자 모델에 비밀번호 해시 추가

비밀번호 원문은 저장하지 않고 해시 값만 저장한다.

```python
class User(Base, TimestampMixin):
    __tablename__ = "users"

    # ...
    clearance: Mapped[str] = mapped_column(String(10))
    password_hash: Mapped[str] = mapped_column(String(100), default="")
```

컬럼이 실제로 추가되었는지는 `inspect()`로 확인한다.

```python
from sqlalchemy import inspect

columns = [c["name"] for c in inspect(get_engine()).get_columns("users")]
print("password_hash" in columns)
```

---

## 3. 멱등성을 고려한 적재 로직

같은 작업을 여러 번 실행해도 결과가 달라지지 않는 성질을 **멱등성**이라고 한다. 이미 데이터가 있으면 추가하지 않고 종료한다.

```python
def _seed(session: Session) -> dict[str, int]:
    # 1. 이미 적재되어 있으면 현재 개수만 반환
    if session.scalar(select(func.count()).select_from(Document)):
        return count_rows(session)

    # 2. 참조되는 테이블부터 적재
    session.add_all(Department(**row) for row in DEPARTMENTS)

    temp_hash = hash_password(TEMP_PASSWORD)
    session.add_all(User(**row, password_hash=temp_hash) for row in USERS)
    session.flush()

    # 3. 문서 → 문서 버전 순서로 적재
    for doc in DOCUMENTS:
        fields = {k: v for k, v in doc.items() if k != "versions"}
        session.add(Document(**fields))
        session.flush()
        session.add_all(DocumentVersion(doc_id=doc["id"], **ver) for ver in doc["versions"])

    session.flush()
    return count_rows(session)
```

```text
Department → User → Document → DocumentVersion
(외래 키로 참조되는 테이블을 먼저 저장)
```

---

## 4. 인증 실패 예외

기존 도메인 예외 계층에 401 예외를 추가한다.

```python
class AuthFailed(AgentError):
    status_code = 401
    code = "auth_failed"

    def __init__(
        self,
        message: str = "사번 또는 비밀번호가 올바르지 않습니다.",
        *,
        detail: str | None = None,
    ) -> None:
        super().__init__(message, detail=detail)
```

> **주의**: 사번과 비밀번호 중 무엇이 틀렸는지 구분해서 알려주지 않는다. 구분하면 존재하는 계정을 추측할 수 있다.

---

## 5. 핵심 정리

* 초기 데이터는 값과 적재 로직을 분리한다.
* 적재 코드는 여러 번 실행해도 중복 데이터가 생기지 않게 작성한다.
* 외래 키가 있으면 참조되는 테이블부터 저장하고 `flush()`한다.
* 비밀번호는 원문이 아닌 해시로 저장한다.
