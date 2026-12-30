# Human-in-the-loop 승인 워크플로우

되돌릴 수 없는 작업을 실행하기 전에 그래프를 멈추고, 사람의 승인 결과에 따라 재개하는 구조 정리.

---

## 1. 승인이 필요한 이유

Slack 메시지 전송처럼 외부로 나가는 작업은 실행 후 되돌리기 어렵다. AI가 내용을 준비하고 **실행 여부는 사람이 결정**한다.

```text
START → draft → gate ── interrupt() 로 멈춤
                  │
                  │  Command(resume=...) 로 재개
                  │
                  ├── 승인 → send → END
                  └── 반려 → END
```

---

## 2. 승인 그래프

| 기능 | 역할 |
| :--- | :--- |
| `interrupt(값)` | 그래프를 멈추고 사람에게 보여줄 값을 전달 |
| `Command(resume=값)` | 멈춘 지점에 사람의 결정을 전달하며 재개 |
| `checkpointer` | 멈춘 시점의 상태 저장 |
| `thread_id` | 어떤 실행을 재개할지 구분하는 식별자 |

```python
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import interrupt


class ApprovalState(TypedDict, total=False):
    text: str
    decision: dict
    result: dict


def _gate(state: ApprovalState) -> dict:
    return {"decision": interrupt({"text": state["text"]})}


def build_approval_graph(draft, send, *, checkpointer):
    if checkpointer is None:
        raise ValueError("승인 그래프에는 checkpointer가 필요합니다.")

    g = StateGraph(ApprovalState)
    g.add_node("draft", draft)
    g.add_node("gate", _gate)
    g.add_node("send", send)
    g.add_edge(START, "draft")
    g.add_edge("draft", "gate")
    g.add_conditional_edges(
        "gate",
        lambda s: "send" if s["decision"].get("approved") else "end",
        {"send": "send", "end": END},
    )
    g.add_edge("send", END)
    return g.compile(checkpointer=checkpointer)
```

### 멈춤과 재개

```python
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command

graph = build_approval_graph(
    lambda s: {"text": s["text"]},
    lambda s: {"result": {"ok": True}},
    checkpointer=InMemorySaver(),
)
config = {"configurable": {"thread_id": "demo-1"}}

out = graph.invoke({"text": "부산 출장 승인 요청"}, config)
print("__interrupt__" in out)       # True (승인 대기)

out = graph.invoke(Command(resume={"approved": True}), config)
print(out["result"])                # {'ok': True}
```

> **주의**: 재개하면 `interrupt()`가 있는 노드는 처음부터 다시 실행된다. 같은 노드에서 `interrupt()` 앞에 전송이나 저장 코드를 두면 중복 실행될 수 있다.

---

## 3. 상태 저장소

| 저장소 | 특징 |
| :--- | :--- |
| `InMemorySaver` | 서버를 재시작하면 사라짐 (테스트용) |
| `PostgresSaver` | DB에 저장되어 재시작 후에도 재개 가능 |

승인은 몇 시간 뒤에 이루어질 수도 있으므로 실제 서비스에서는 DB 저장소를 사용한다.

---

## 4. 승인 요청과 감사 로그

```text
approval_requests     요청 내용, 요청자, 승인자, 상태, thread_id
audit_log             누가 언제 무엇을 했는지 순서대로 기록
slack_message_log     실제로 전송된 채널, 시각, 내용
```

| 상태 | 의미 |
| :--- | :--- |
| `대기중` | 승인 또는 반려를 기다림 |
| `승인` | 승인되었고 실행 전 |
| `승인·실행` | 전송까지 완료 |
| `반려됨` | 사유와 함께 반려 |
| `실패 · ...` | 승인되었으나 재개 또는 전송 실패 |

승인과 실행 성공을 구분해야 승인 후 전송에 실패한 요청을 찾을 수 있다.

---

## 5. 승인 처리 검증

```python
def _decide(req_id: str, approver_id: int, status: str) -> None:
    with session_scope() as s:
        row = s.get(ApprovalRequest, req_id)
        user = s.get(User, approver_id)

        if row is None:
            raise NotFound(f"없는 승인 요청: {req_id}")
        if row.status != "대기중":
            raise PermissionDenied(f"이미 처리된 요청: {row.status}")
        if user is None or not user.can_approve:
            raise PermissionDenied("승인 권한이 없습니다")

        row.status, row.approver_id, row.decided_at = status, approver_id, datetime.now()
```

화면에서 승인 버튼을 비활성화하더라도 API를 직접 호출할 수 있으므로 **서버에서 권한을 다시 확인**한다.

---

## 6. 승인함 화면

* 승인 대기, 오늘 승인, 오늘 반려, 평균 처리 시간을 지표로 표시한다.
* 실제로 전송될 메시지와 되돌릴 수 없는 작업임을 승인 전에 보여준다.
* 팀장과 관리자만 승인 버튼을 누를 수 있고, 반려할 때는 사유를 입력해야 한다.
* 처리 과정은 감사 로그로 함께 표시한다.

---

## 7. 핵심 정리

* 사람의 결정을 기다리는 그래프에는 상태 저장소와 `thread_id`가 필요하다.
* 이미 처리된 요청은 다시 승인할 수 없게 한다.
* 승인 여부, 실행 결과, 전송 내용을 각각 기록한다.
