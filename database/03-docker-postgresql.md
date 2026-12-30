# Docker로 PostgreSQL 실행하기

컨테이너와 이미지의 개념, Docker Compose를 이용한 PostgreSQL(pgvector) 실행 및 파이썬 접속 방법 정리.

---

## 1. Docker 핵심 개념

* **Docker**: 컨테이너 기술을 제공하는 소프트웨어.
* **컨테이너 (Container)**: 프로그램과 실행에 필요한 환경을 한 벌로 묶어 격리해서 실행하는 방식.
* **이미지 (Image)**: 컨테이너를 만들기 위한 틀. 같은 이미지로 여러 컨테이너를 만들 수 있다.

```text
이미지 (붕어빵 틀)  ──( 실행 )──>  컨테이너 (붕어빵)
pgvector/pgvector:pg16             agent-postgres
```

이미지는 Docker Hub에서 받거나 직접 만들 수 있다. `pgvector/pgvector:pg16`은 PostgreSQL 16에 벡터 검색 확장인 pgvector가 포함된 이미지이다.

---

## 2. `docker-compose.yml`

컨테이너 설정을 파일로 작성해 한 번에 생성하고 관리한다.

```yaml
services:
  postgres:
    image: pgvector/pgvector:pg16
    container_name: agent-postgres
    environment:
      POSTGRES_USER: agent
      POSTGRES_PASSWORD: agent      # 로컬 실습용
      POSTGRES_DB: agent
      TZ: Asia/Seoul
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U agent -d agent"]
      interval: 5s
      timeout: 3s
      retries: 20

volumes:
  pgdata:
```

| 항목 | 의미 |
| :--- | :--- |
| `ports` | `내 컴퓨터 포트:컨테이너 포트` 연결 |
| `volumes` | 컨테이너를 삭제해도 데이터를 유지하는 저장소 |
| `healthcheck` | DB가 실제로 접속 가능한 상태인지 주기적으로 확인 |

---

## 3. 주요 명령어

| 명령어 | 역할 |
| :--- | :--- |
| `docker compose up -d` | 컨테이너 생성 및 백그라운드 실행 |
| `docker compose ps` | 상태 확인 (`healthy` 여부) |
| `docker compose stop` | 컨테이너 멈추기 |
| `docker compose start` | 멈춘 컨테이너 다시 시작 |
| `docker compose down` | 컨테이너 삭제 (**데이터 유지**) |
| `docker compose down -v` | 컨테이너와 볼륨 삭제 (**데이터까지 삭제**) |

---

## 4. 파이썬에서 접속

```bash
# PostgreSQL 드라이버, 마이그레이션 도구
python -m pip install "psycopg[binary]" alembic
```

### 접속 URL 구조

```text
postgresql+psycopg://agent:agent@localhost:5432/agent
└───┬────┘ └──┬──┘   └─┬─┘ └─┬─┘ └───┬───┘ └┬─┘ └─┬─┘
   방언      드라이버   계정   비밀번호  호스트   포트  DB 이름

sqlite:///./app.db    <- SQLite는 파일 경로만 지정
```

### 접속 테스트

```python
from sqlalchemy import create_engine, text
from sqlalchemy.exc import OperationalError

PG_URL = "postgresql+psycopg://agent:agent@localhost:5432/agent"

try:
    engine = create_engine(PG_URL, connect_args={"connect_timeout": 5})
    with engine.connect() as conn:
        print(conn.execute(text("SELECT version()")).scalar())
except OperationalError as exc:
    print("접속하지 못했습니다:", exc.orig)
```

---

## 5. 핵심 정리

* 이미지는 틀, 컨테이너는 그 틀로 만든 실행 단위이다.
* 데이터는 컨테이너가 아니라 볼륨에 보관한다.
* `down -v`는 데이터까지 삭제하므로 주의해서 사용한다.
* 접속에 실패하면 `docker compose ps`에서 `healthy` 상태인지 먼저 확인한다.
* 테이블과 데이터를 눈으로 확인할 때는 DBeaver 같은 DB 관리 도구를 사용한다.
