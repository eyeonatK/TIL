# FastAPI 백그라운드 작업과 진행 상태 조회

오래 걸리는 문서 적재 작업을 `BackgroundTasks`로 분리하고, 작업 번호(`job_id`)로 진행 상태를 확인하는 구조 정리.

---

## 1. 백그라운드 작업이 필요한 이유

문서 업로드 후에는 파싱, 청킹, 임베딩, 저장이 이어진다. 이 과정을 요청 안에서 모두 처리하면 사용자는 끝날 때까지 응답을 받지 못한다.

```text
Client                    FastAPI                    Background
  │── POST /documents ──────>│                            │
  │                          │── add_task(job_id) ───────>│ 파싱 → 청킹
  │<── 201 { job_id } ───────│                            │ → 임베딩 → 저장
  │                          │                            │
  │── GET /documents/jobs/{job_id} ──>│  (1초마다 반복)     │
  │<── { status, progress, steps } ───│                   │
```

---

## 2. 작업 등록

```python
from fastapi import BackgroundTasks


@router.post("", response_model=DocumentCreateOut, status_code=201)
def upload_document(background: BackgroundTasks) -> dict:   # 기존 Form, File 매개변수 생략
    result = document_service.create_document(...)

    job_id = document_service.start_ingest_job(
        doc_id=doc_id, version=version, path=dest.as_posix()
    )
    # 함수를 호출하지 않고, 함수와 인자를 나누어 전달
    background.add_task(document_service.run_ingest_job, job_id)

    return {**result, "job_id": job_id}
```

> **주의**: `add_task(run_ingest_job(job_id))`처럼 작성하면 등록이 아니라 그 자리에서 바로 실행된다.

---

## 3. 진행 상태 조회

```python
@router.get("/jobs/{job_id}", response_model=JobOut)
def read_job(job_id: str) -> dict:
    return document_service.get_job(job_id)


# 동적 경로는 고정 경로보다 아래에 선언
@router.get("/{doc_id}", response_model=DocumentOut)
def get_document(doc_id: str) -> dict:
    return document_service.get_document(doc_id=doc_id)
```

---

## 4. 재임베딩 API

이미 등록된 문서 버전을 다시 적재하는 작업도 같은 구조를 재사용한다. 파일을 다시 업로드하지는 않는다.

```python
@router.post(
    "/{doc_id}/versions/{version}/reindex",
    response_model=JobOut,
    status_code=202,
)
def reindex_version(doc_id: str, version: str, background: BackgroundTasks) -> dict:
    job_id = document_service.start_reindex_job(doc_id=doc_id, version=version)
    background.add_task(document_service.run_ingest_job, job_id)
    return document_service.get_job(job_id)
```

| 상태 코드 | 의미 | 사용 위치 |
| :--- | :--- | :--- |
| `201 Created` | 자원이 생성됨 | 문서 등록 |
| `202 Accepted` | 요청은 접수했으나 처리는 끝나지 않음 | 재임베딩 |

---

## 5. Streamlit 화면에서 진행 상태 표시

작업 번호를 `session_state`에 보관하고, 완료될 때까지 1초 간격으로 다시 조회한다.

```python
def _render_progress(job_id: str) -> None:
    job = api_client.get_job(job_id, emp_no=session.emp_no())
    steps(job["steps"])
    progress(job["progress"])

    # 끝나지 않았으면 1초 뒤 화면을 다시 실행
    if job["status"] not in ("완료", "실패"):
        time.sleep(1)
        st.rerun()
```

---

## 6. 핵심 정리

* 오래 걸리는 작업은 접수와 실행을 분리하고 `job_id`를 먼저 반환한다.
* 반복 조회는 **완료뿐 아니라 실패 상태에서도 멈추도록** 작성한다.
* `BackgroundTasks`는 같은 서버 프로세스에서 실행되므로 서버가 종료되면 작업도 중단된다. 규모가 커지면 별도의 작업 큐를 검토한다.
