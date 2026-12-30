# Today I Learned

매일 학습한 기술적 개념과 트러블슈팅 내역을 정리하는 저장소입니다.

## Directory Index

### Git & Version Control
- [Git 기본 아키텍처 및 핵심 워크플로우](git/git-basic.md)
## 🐙 Git & GitHub

| 번호 | 주제 | 상세 내용 | 링크 |
| :--- | :--- | :--- | :--- |
| 01 | Git 워크플로우 | 3영역 구조, 기본 CLI, 원격 저장소 연동, `.gitignore` | [바로가기](git/01-git-workflow.md) |
---
## 🌐 Network & HTTP

| 번호 | 주제 | 상세 내용 | 링크 |
| :--- | :--- | :--- | :--- |
| 01 | 네트워크 및 HTTP 기초 | IP/Port, TCP 3-way handshake, UDP, DNS, URI 구조 | [바로가기](network/01-network-and-http-basics.md) |
| 02 | HTTP 메시지와 웹 API 통신 | HTTP 메시지 구조, Method, 상태 코드, Header | [바로가기](network/02-http-messages-and-methods.md) |
---
## ⚡ FastAPI

| 번호 | 주제 | 상세 내용 | 링크 |
| :--- | :--- | :--- | :--- |
| 01 | FastAPI 기초 및 요청 파라미터 | Uvicorn, Endpoint, Path/Query Parameter, Query 검증 | [바로가기](fastapi/01-fastapi-basics.md) |
| 02 | 파일 업로드와 목록 필터링 | multipart/form-data, UploadFile, 확장자 검사, 검색 조건 | [바로가기](fastapi/02-file-upload-and-filtering.md) |
| 03 | TestClient와 pytest 활용 | TestClient, fixture, conftest, parametrize | [바로가기](fastapi/03-testclient.md) |
| 04 | 백그라운드 작업 | BackgroundTasks, job_id, 진행 상태 조회, 재임베딩 | [바로가기](fastapi/04-background-tasks.md) |
---
## 🗄️ Database

| 번호 | 주제 | 상세 내용 | 링크 |
| :--- | :--- | :--- | :--- |
| 01 | SQLAlchemy CRUD | Session, flush/commit, select 조건, JOIN | [바로가기](database/01-sqlalchemy-crud.md) |
| 02 | 초기 데이터 적재 | Seed, 멱등성, 비밀번호 해시, AuthFailed | [바로가기](database/02-seed-data.md) |
| 03 | Docker와 PostgreSQL | 이미지/컨테이너, Docker Compose, 볼륨, 접속 URL | [바로가기](database/03-docker-postgresql.md) |
| 04 | Alembic과 실행 기록 | 리비전, autogenerate, runs 테이블, run_id | [바로가기](database/04-alembic-and-run-history.md) |
---
## 💬 LLM

| 번호 | 주제 | 상세 내용 | 링크 |
| :--- | :--- | :--- | :--- |
| 01 | LLM 구조화 응답 | 근거 전달, 응답 스키마, JSON 추출 및 검증 | [바로가기](llm/01-structured-output.md) |
| 02 | 골든셋 테스트 | 문항 설계, Stub 어댑터, 판정 함수, monkeypatch | [바로가기](llm/02-golden-set-testing.md) |
| 03 | LCEL과 Runnable | Passthrough, Parallel, with_retry, with_fallbacks | [바로가기](llm/03-lcel-runnable.md) |
---
## 🔍 RAG

| 번호 | 주제 | 상세 내용 | 링크 |
| :--- | :--- | :--- | :--- |
| 01 | 문서 파싱 | PDF/DOCX/HWPX/XLSX/PPTX, 표 마크다운 변환 | [바로가기](rag/01-document-parsing.md) |
| 02 | 규정 문서 청킹 | 조항 단위 분할, 정규식, 표 유지, locator | [바로가기](rag/02-chunking.md) |
| 03 | Upstage 문서 파싱 | OCR, API 어댑터, 로컬 파서와 비교 | [바로가기](rag/03-upstage-document-parse.md) |
| 04 | 벡터 검색 | pgvector, 거리 연산자, HNSW 인덱스 | [바로가기](rag/04-vector-search.md) |
| 05 | 하이브리드 검색 | BM25, RRF, Multi-Query | [바로가기](rag/05-hybrid-search.md) |
| 06 | 정책 필터와 리랭킹 | 보안 등급, 크로스 인코더, 임계값 판정 | [바로가기](rag/06-reranking-and-policy.md) |
| 07 | RAG 검색 평가 | 골든셋 작성, 채점 규칙, 오답 분석, 운영 | [바로가기](rag/07-rag-evaluation.md) |
---
## 🤖 AI Agent

| 번호 | 주제 | 상세 내용 | 링크 |
| :--- | :--- | :--- | :--- |
| 01 | 도구 호출 | 도구 스키마, tool_use/tool_result, 호출 루프 | [바로가기](agent/01-tool-calling.md) |
| 02 | 여러 도구와 문서 초안 | 부작용 등급, 서버 인자, 출처 유실 트러블슈팅 | [바로가기](agent/02-multi-tool-draft.md) |
| 03 | MCP | Host/Client/Server, JSON-RPC, stdio 서버 | [바로가기](agent/03-mcp.md) |
| 04 | LangGraph 기초 | State, Node, Edge, 조건 분기 | [바로가기](agent/04-langgraph.md) |
| 05 | 승인 워크플로우 | interrupt, Command, checkpointer, 감사 로그 | [바로가기](agent/05-human-in-the-loop.md) |
---
## 🚀 Deploy

| 번호 | 주제 | 상세 내용 | 링크 |
| :--- | :--- | :--- | :--- |
| 01 | AWS Docker 배포 | Ubuntu 설정, Swap, .env 권한, Docker Compose | [바로가기](deploy/01-aws-docker-deploy.md) |
---
## Python

| 번호 | 주제 | 상세 내용 | 링크 |
| :--- | :--- | :--- | :--- |
| 01 | 개발 환경 설정 | Python 3.12 설치, VSCode 가상환경(venv) 연동 | [바로가기](python/01-environment-setup.md) |
| 02 | 변수와 자료형 | 기본형, 시퀀스, 컬렉션(List, Tuple, Dict, Set) | [바로가기](python/02-data-types.md) |
| 03 | 연산자 | 산술, 비교, 논리, 삼항 연산자 | [바로가기](python/03-operators.md) |
| 04 | 제어문 | 조건문(`if`), 반복문(`while`), `break`/`continue` | [바로가기](python/04-control-flow.md) |
| 05 | 타입힌트 | 변수/컬렉션 어노테이션, Union(`\|`), Ellipsis(`...`) | [바로가기](python/05-type-hints.md) |
| 06 | 함수 | def, 매개변수, 가변인자 | [바로가기](python/06-functions.md) |
| 07 | 클래스 | 인스턴스/클래스 변수, 상속, 추상화 | [바로가기](python/07-classes.md) |
| 08 | 모듈과 패키지 | Import 문법, `__init__.py`, 패키지 구조 | [바로가기](python/08-modules-and-packages.md) |
| 09 | 파일 입출력 | 파일 핸들러 모드, `with` 컨텍스트 매니저, `pathlib.Path` | [바로가기](python/09-file-io.md) |
| 10 | 예외 처리 | `try-except-else-finally`, `raise`, 사용자 정의 예외 | [바로가기](python/10-exceptions.md) |
| 11 | Python Pydantic | BaseModel, Field 제약, 직렬화, Validator | [바로가기](python/11-pydantic.md) |
| 12 | 환경 변수 관리 | .env, Pydantic Settings, 싱글톤 패턴 | [바로가기](python/12-environment-variables.md) |
| 13 | 계층형 아키텍처 | Router-Service-Repository | [바로가기](python/13-layered-architecture.md) |
| 14 | 도메인 예외 계층 설계 | AgentError 상속, raise from, 에러 핸들링 | [바로가기](python/14-custom-exceptions.md) |
| 15 | 엔터프라이즈 로깅 | 로그 레벨, 단일 루트 로거, 노이즈 필터링 | [바로가기](python/15-logging.md) |
| 16 | 테스트 자동화 기초 | pytest, 이름 규칙, assert, pytest.raises | [바로가기](python/16-pytest-basics.md) |
