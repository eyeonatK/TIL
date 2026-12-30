# MCP (Model Context Protocol)

AI 애플리케이션과 외부 도구, 데이터를 연결하는 표준 규약인 MCP의 구조와 최소 서버 구현 정리.

---

## 1. MCP란

MCP는 제품이나 라이브러리가 아니라 **통신 규약(프로토콜)**이다. 도구를 MCP 규약에 맞추어 제공하면 이를 지원하는 여러 AI 애플리케이션에서 같은 도구를 사용할 수 있다.

---

## 2. 구성 요소

```text
┌──────── Host (AI 애플리케이션) ────────┐
│                                       │
│   LLM <──> Client A ──────────────────┼──> MCP Server A (문서 검색)
│            Client B ──────────────────┼──> MCP Server B (Slack)
└───────────────────────────────────────┘
```

| 구성 요소 | 역할 |
| :--- | :--- |
| **Host** | 사용자가 사용하는 AI 애플리케이션 |
| **Client** | Host 안에서 MCP 서버 하나와의 연결 담당 |
| **Server** | 도구와 데이터를 MCP 규약으로 제공 |

### 서버가 제공하는 기능

| 기능 | 사용 주체 | 내용 |
| :--- | :--- | :--- |
| **Tools** | 모델 | 실행할 함수 (이름, 설명, 입력 스키마) |
| **Resources** | 애플리케이션 | 읽기 전용 데이터 (문서, 설정) |
| **Prompts** | 사용자 | 미리 만들어 둔 프롬프트 템플릿 |

---

## 3. 통신 방식

메시지 형식은 **JSON-RPC 2.0**을 사용한다.

| 전송 방식 | 설명 | 용도 |
| :--- | :--- | :--- |
| **stdio** | 표준 입력과 출력으로 통신 | 로컬 실행 |
| **Streamable HTTP** | HTTP로 통신 | 원격 서버 배포 |

```text
요청  {"jsonrpc": "2.0", "id": 1, "method": "ping"}
응답  {"jsonrpc": "2.0", "id": 1, "result": {}}
```

---

## 4. 동작 순서

1. 클라이언트가 서버에 연결하고 도구 목록을 조회한다.
2. 클라이언트가 도구 목록을 모델에 전달한다.
3. 모델이 필요한 도구와 인자를 결정한다.
4. 클라이언트가 서버에 도구 실행을 요청하고 결과를 받는다.
5. 결과를 모델에 전달하면 모델이 최종 답변을 생성한다.

---

## 5. 최소 stdio 서버

라이브러리 없이 `initialize`와 `ping`만 처리하는 서버를 작성해 규약의 동작을 확인한다.

```python
import json
import sys

# 표준 출력은 프로토콜 전용으로 보관하고, print()는 표준 오류로 보낸다
_PROTOCOL_OUT = sys.stdout
sys.stdout = sys.stderr

PROTOCOL_VERSION = "2024-11-05"


def respond(msg_id, result=None, error=None) -> None:
    payload = {"jsonrpc": "2.0", "id": msg_id}
    if error is not None:
        payload["error"] = error
    else:
        payload["result"] = result
    _PROTOCOL_OUT.write(json.dumps(payload, ensure_ascii=False) + "\n")
    _PROTOCOL_OUT.flush()


def on_initialize(msg_id, params: dict) -> None:
    respond(msg_id, {
        "protocolVersion": PROTOCOL_VERSION,
        "capabilities": {},
        "serverInfo": {"name": "hanwha-agent", "version": "1.0.0"},
    })


def on_ping(msg_id, params: dict) -> None:
    respond(msg_id, {})


METHODS = {"initialize": on_initialize, "ping": on_ping}


def handle(message: dict) -> None:
    msg_id = message.get("id")
    if msg_id is None:          # id가 없는 알림에는 응답하지 않는다
        return
    fn = METHODS.get(message.get("method"))
    if fn is None:
        respond(msg_id, error={"code": -32601, "message": "지원하지 않는 메서드"})
        return
    fn(msg_id, message.get("params") or {})


if __name__ == "__main__":
    for line in sys.stdin:
        try:
            handle(json.loads(line))
        except json.JSONDecodeError:
            continue
```

```bash
echo '{"jsonrpc":"2.0", "id":1, "method":"ping"}' | python mcp_server/server.py
```

---

## 6. 핵심 정리

* stdio 방식에서는 `stdout`에 프로토콜 메시지만 출력해야 한다. 로그가 섞이면 클라이언트가 메시지를 해석하지 못하므로 로그는 `stderr`로 보낸다.
* `id`가 있으면 응답이 필요한 요청, 없으면 응답이 필요 없는 알림이다.
* 도구를 실제로 제공하려면 `tools/list`, `tools/call` 메서드를 추가로 구현해야 한다.

---

## 7. 참고 레퍼런스

- [Model Context Protocol Specification](https://modelcontextprotocol.info/specification/)
