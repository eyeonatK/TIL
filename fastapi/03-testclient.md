# FastAPI TestClient와 pytest 활용

서버를 실행하지 않고 API를 검증하는 `TestClient`, 공통 준비 코드를 재사용하는 `fixture`, 여러 케이스를 반복하는 `parametrize` 정리.

---

## 1. TestClient

Uvicorn으로 서버를 띄우지 않고 FastAPI 앱을 직접 호출하는 테스트 도구이다.

```text
[ 실제 요청 ]  Client → Uvicorn → FastAPI
[ 테스트 ]     TestClient ──────→ FastAPI
```

---

## 2. 공통 준비 코드 (`backend/tests/conftest.py`)

`conftest.py`에 작성한 fixture는 import 없이 같은 디렉터리의 테스트에서 매개변수 이름만으로 사용할 수 있다.

```python
import pytest
from fastapi.testclient import TestClient

from app.main import app


@pytest.fixture
def travel_doc() -> dict:
    return {"doc_id": "DOC-HR-014", "title": "국내출장 여비 규정", "version": "v2.0"}


@pytest.fixture
def client():
    with TestClient(app) as c:
        yield c
```

`yield` 이전은 테스트 준비, 이후는 정리 단계이다.

---

## 3. API 테스트 (`backend/tests/test_health.py`)

```python
def test_health_returns_ok(client) -> None:
    r = client.get("/health")
    assert r.status_code == 200
    assert r.json() == {"status": "ok"}


def test_documents_list_hides_secret(client) -> None:
    r = client.get("/api/v1/documents")
    assert r.status_code == 200
    # 응답 모델에 없는 필드는 밖으로 나가면 안 된다
    assert "secret_note" not in r.json()[0]


def test_unknown_document_returns_404_with_code(client) -> None:
    r = client.get("/api/v1/documents/DOC-HR-999")
    assert r.status_code == 404
    assert r.json()["code"] == "not_found"
    assert "DOC-HR-999" in r.json()["message"]
```

정상 응답뿐 아니라 **실패했을 때의 상태 코드와 에러 코드**도 함께 검증한다.

---

## 4. 여러 케이스 반복 (`parametrize`)

입력만 다르고 검증 방법이 같은 테스트는 하나의 함수로 작성한다.

```python
import pytest

from app.core.exceptions import AgentError, NotFound, PermissionDenied, RateLimited

CASES = [
    (NotFound, 404, "not_found"),
    (PermissionDenied, 403, "permission_denied"),
    (RateLimited, 429, "rate_limited"),
]


@pytest.mark.parametrize("exc_cls,status,code", CASES)
def test_domain_exception_maps_to_status_and_code(exc_cls, status, code) -> None:
    exc = exc_cls("문서를 찾을 수 없습니다: DOC-HR-014")
    assert issubclass(exc_cls, AgentError)
    assert exc.status_code == status
    assert exc.code == code
```

---

## 5. 핵심 정리

| 도구 | 역할 |
| :--- | :--- |
| `TestClient` | 서버 실행 없이 API 호출 |
| `@pytest.fixture` | 테스트 데이터와 객체 준비 및 정리 |
| `conftest.py` | fixture 공유 위치 |
| `@pytest.mark.parametrize` | 같은 검증을 여러 입력으로 반복 |
