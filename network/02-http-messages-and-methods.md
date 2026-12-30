# HTTP 메시지와 웹 API 통신

HTTP 메시지의 구조와 Method, 상태 코드, Header의 역할 정리.

---

## 1. HTTP 개요

HTTP는 HTML과 텍스트뿐 아니라 이미지, 음성, 영상, 파일, JSON, XML 등 거의 모든 형태의 데이터를 **HTTP 메시지**에 담아 전송한다.

| 전송 계층 | HTTP 버전 |
| :--- | :--- |
| **TCP** | HTTP/1.1, HTTP/2 |
| **UDP** | HTTP/3 |

---

## 2. HTTP 메시지 구조

요청과 응답은 모두 시작 라인, 헤더, 빈 줄, 바디 순서로 구성된다.

```text
[ 요청 메시지 ]                          [ 응답 메시지 ]
POST /members HTTP/1.1                 HTTP/1.1 201 Created            <- 시작 라인
Host: api.agent.com                    Content-Type: application/json  <- 헤더
Content-Type: application/json
                                                                       <- 빈 줄 (헤더의 끝)
{"name": "tester"}                     {"id": 3, "name": "tester"}     <- 메시지 바디
```

---

## 3. HTTP Method

URI는 **자원**을 나타내고, Method는 그 자원에 대한 **행위**를 나타낸다.

| Method | 기능 | 회원 API 예시 | 데이터 전달 |
| :--- | :--- | :--- | :--- |
| **GET** | 데이터 조회 | `GET /members/{id}` | 쿼리 스트링 |
| **POST** | 요청 데이터 처리, 등록 | `POST /members` | 메시지 바디 |
| **PUT** | 데이터 전체 대체 (없으면 생성) | `PUT /members/{id}` | 메시지 바디 |
| **PATCH** | 데이터 부분 변경 | `PATCH /members/{id}` | 메시지 바디 |
| **DELETE** | 데이터 삭제 | `DELETE /members/{id}` | - |
| **HEAD** | GET과 같지만 바디를 제외하고 헤더만 반환 | - | - |
| **OPTIONS** | 통신 가능한 옵션 확인 (CORS) | - | - |

---

## 4. HTTP 상태 코드

| 구분 | 이름 | 예시 | 의미 |
| :--- | :--- | :--- | :--- |
| **1xx** | Informational | 100 | 요청이 수신되어 처리 중 |
| **2xx** | Successful | 200, 201 | 요청 정상 처리 |
| **3xx** | Redirection | 301, 308 | 요청 완료를 위해 추가 행동 필요 |
| **4xx** | Client Error | 400, 401, 403, 404 | 잘못된 요청으로 서버가 처리할 수 없음 |
| **5xx** | Server Error | 500, 503 | 서버가 정상 요청을 처리하지 못함 |

> **401과 403의 차이**: `401`은 누구인지 확인되지 않은 상태(인증 실패), `403`은 누구인지는 알지만 권한이 없는 상태(인가 실패)이다.

---

## 5. HTTP 헤더

HTTP 전송에 필요한 부가 정보를 작성하는 위치이다.

| 헤더 | 설명 | 예시 |
| :--- | :--- | :--- |
| `Content-Type` | 데이터의 형식과 문자 인코딩 | `application/json`, `text/html;charset=utf-8`, `image/png` |
| `Content-Encoding` | 데이터의 압축 방식 | `gzip` |
| `Content-Language` | 데이터의 언어 | `ko`, `en` |
| `Accept` | 클라이언트가 선호하는 미디어 타입 | `application/json`, `text/*` |
| `User-Agent` | 클라이언트 애플리케이션 정보 | `Mozilla/5.0 ...` |
| `Authorization` | 클라이언트 인증 정보 | `Bearer xxxxxxxx` |
| `Cookie` | 서버에서 받아 저장한 쿠키를 다시 전달 | `session_id=abc` |

---

## 6. 핵심 정리

* URI에는 자원만 표현하고, 행위는 Method로 구분한다.
* 전체를 바꾸면 `PUT`, 일부만 바꾸면 `PATCH`를 사용한다.
* 문자 인코딩(`charset`)은 `Content-Type`에, 압축 방식은 `Content-Encoding`에 작성한다.
* 4xx는 클라이언트, 5xx는 서버 쪽에서 원인을 찾는다.
