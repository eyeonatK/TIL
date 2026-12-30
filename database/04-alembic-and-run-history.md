# Alembic 마이그레이션과 실행 기록 저장

Alembic으로 DB 테이블 변경 이력을 관리하고, AI 질문 한 건의 실행 과정을 `runs` 테이블에 기록하는 방법 정리.

---

## 1. Alembic이 필요한 이유

모델 클래스를 수정해도 이미 만들어진 DB 테이블은 자동으로 바뀌지 않는다. Alembic은 모델과 DB의 차이를 비교해 변경 스크립트(리비전)를 만들고 순서대로 적용한다.

```text
Model 수정 → revision (변경 스크립트 생성) → 내용 확인 → upgrade (DB 적용)
```

```bash
# 1. 모델과 DB를 비교해 리비전 생성
alembic -c backend/alembic.ini revision --autogenerate -m "add runs and run_steps"

# 2. 최신 리비전까지 적용
alembic -c backend/alembic.ini upgrade head

# 3. 테이블 확인
docker compose exec postgres psql -U agent -d agent -c "\dt"
```

---

## 2. 모델을 한곳에서 공개

`--autogenerate`는 import된 모델만 인식한다. `models/__init__.py`에 모델을 모아 두면 누락을 막을 수 있다.

```python
# backend/app/models/__init__.py
from app.models.base import Base, TimestampMixin
from app.models.document import Document, DocumentVersion
from app.models.org import Department, User
from app.models.run import Run, RunStep

__all__ = [
    "Base", "TimestampMixin", "Department", "User",
    "Document", "DocumentVersion", "Run", "RunStep",
]
```

---

## 3. 실행 기록 저장 흐름

질문 처리 전에 기록을 먼저 만들고, 처리가 끝나면 같은 행에 결과를 채운다.

```text
질문 접수
   │
   ▼
runs 행 생성 (status = 진행중)
   │
   ▼
LLM 호출 및 응답 검증
   │
   ▼
같은 행 갱신 (answer, sources, latency_ms, status = 완료)
```

```python
started = time.perf_counter()

with session_scope() as session:
    run_id = next_run_id(session)
    session.add(Run(id=run_id, user_id=user_id, question=q, status="진행중"))

# ... LLM 호출 (DB 세션을 열어 두지 않는다)

with session_scope() as session:
    run = session.get(Run, run_id)
    run.answer = out.answer
    run.status = "완료"
    run.latency_ms = int((time.perf_counter() - started) * 1000)
    run.sources = [s.model_dump() for s in out.sources]
```

LLM 호출은 오래 걸리므로 그 앞뒤로 세션을 나누어 DB 연결을 오래 점유하지 않게 한다.

---

## 4. 실행 기록 조회 API

```python
# Service
def get_run(*, run_id: str) -> dict:
    with session_scope() as session:
        run = session.get(Run, run_id)
        if run is None:
            raise NotFound(f"실행 기록을 찾을 수 없습니다: {run_id}")
        return {"run_id": run_id, "question": run.question, "status": run.status}


# Router
@router.get("/runs/{run_id}")
def read_run(run_id: str) -> dict:
    return chat_service.get_run(run_id=run_id)
```

---

## 5. 핵심 정리

* DB 구조 변경은 직접 수정하지 않고 리비전으로 남긴다.
* 자동 생성된 리비전은 적용 전에 내용을 확인한다.
* 실행 기록을 먼저 만들어 두면 중간에 실패한 요청도 `진행중` 상태로 흔적이 남는다.
* `run_id` 하나로 질문, 답변, 근거, 소요 시간을 추적할 수 있다.
