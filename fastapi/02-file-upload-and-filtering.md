# FastAPI 파일 업로드와 목록 필터링

`multipart/form-data` 기반 문서 업로드 API 작성법과 Query Parameter를 이용한 목록 검색 조건 확장 정리.

---

## 1. 파일 업로드는 JSON이 아니다

일반적인 요청은 JSON으로 데이터를 전달하지만, 파일 자체는 JSON에 그대로 담을 수 없다. 브라우저는 글자 칸과 파일 칸을 나누어 보내는 **멀티파트** 형식을 사용한다.

| 구분 | JSON 요청 | 파일 업로드 요청 |
| :--- | :--- | :--- |
| **Content-Type** | `application/json` | `multipart/form-data` |
| **FastAPI 수신** | Pydantic 모델 | `Form()`, `File()` |

---

## 2. 업로드 Endpoint

```python
import shutil
from datetime import date
from pathlib import Path
from typing import Annotated

from fastapi import APIRouter, File, Form, UploadFile

from app.core.exceptions import ValidationFailed
from app.schemas.document import DocumentCreateOut
from app.services import document_service

router = APIRouter(prefix="/documents", tags=["documents"])

UPLOAD_DIR = Path("uploads")
ALLOWED_EXTS = {".docx", ".pdf"}


@router.post("", response_model=DocumentCreateOut, status_code=201)
def upload_document(
    doc_id: Annotated[str, Form()],
    title: Annotated[str, Form()],
    dept_id: Annotated[str, Form()],
    security_level: Annotated[str, Form()],
    version: Annotated[str, Form()],
    effective_from: Annotated[date, Form()],
    file: Annotated[UploadFile, File()],
) -> dict:
    # 1. 파일명에서 경로를 제거하고 확장자 검사
    safe_name = Path(file.filename or "").name
    ext = Path(safe_name).suffix.lower()
    if ext not in ALLOWED_EXTS:
        raise ValidationFailed(f"{ext or '확장자 없는'} 파일은 등록할 수 없습니다.")

    # 2. 저장할 파일명은 서버가 정한다
    UPLOAD_DIR.mkdir(parents=True, exist_ok=True)
    dest = UPLOAD_DIR / f"{doc_id}_{version}{ext}"

    # 3. 파일을 조금씩 나누어 복사
    with dest.open("wb") as out:
        shutil.copyfileobj(file.file, out)

    # 4. 파일 정보는 Service를 거쳐 DB에 저장
    return document_service.create_document(
        doc_id=doc_id,
        title=title,
        dept_id=dept_id,
        security_level=security_level,
        version=version,
        effective_from=effective_from,
        file_path=dest.as_posix(),
        file_format=ext.lstrip("."),
    )
```

```text
Client (multipart/form-data)
   │
   ▼
Router ── 확장자 검사 ── 허용되지 않으면 422
   │
   ├── uploads/ 에 실제 파일 저장
   │
   ▼
Service → Repository → DB 에 파일 정보 저장
```

---

## 3. 목록 검색 조건 추가

모든 조건을 선택 값으로 두면 하나의 Endpoint에서 전체 조회와 조건 조회를 함께 처리할 수 있다.

```python
@router.get("", response_model=list[DocumentOut])
def list_documents(
    dept_id: str | None = None,
    security_level: str | None = None,
    status: str | None = None,
    q: str | None = None,
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
) -> list[dict]:
    return document_service.list_documents(
        dept_id=dept_id,
        security_level=security_level,
        status=status,
        q=q,
        limit=limit,
    )
```

| 요청 | 의미 |
| :--- | :--- |
| `/documents` | 전체 조회 |
| `/documents?dept_id=HRGA` | 특정 부서 문서 |
| `/documents?security_level=일반&status=현행` | 보안 등급과 상태 조건 조합 |
| `/documents?q=출장` | 검색 키워드 조회 |

---

## 4. 실무 주의사항

* **파일명 신뢰 금지**: 사용자가 보낸 파일명은 경로 조작에 쓰일 수 있으므로 `Path(...).name`으로 정리하고, 저장 이름은 서버에서 새로 만든다.
* **허용 목록 방식**: 막을 확장자가 아니라 허용할 확장자(`ALLOWED_EXTS`)를 정의한다.
* **저장소 제외**: 업로드 파일과 로컬 DB는 `.gitignore`에 등록한다.

```text
*.db
uploads/
```
