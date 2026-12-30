# LangGraph 기초

상태(State), 노드(Node), 엣지(Edge)로 AI 워크플로우를 구성하는 LangGraph의 기본 사용법과 조건 분기 정리.

---

## 1. LangGraph란

LangChain 생태계에서 제공하는 **상태 기반 워크플로우 및 에이전트 오케스트레이션 프레임워크**이다. 조건 분기, 반복, 중단과 재개가 필요한 흐름을 그래프로 표현한다.

```bash
python -m pip install langgraph
```

| 구성 요소 | 역할 |
| :--- | :--- |
| **State** | 실행하는 동안 모든 노드가 공유하는 데이터 |
| **Node** | LLM 호출, 도구 실행 등의 작업을 하는 함수 |
| **Edge** | 다음에 실행할 노드 결정 |

---

## 2. 기본 사용법

```python
from typing import TypedDict

from langgraph.graph import END, START, StateGraph


# 1. 공유할 상태 정의
class AgentState(TypedDict):
    question: str
    answer: str
    is_valid: bool


# 2. 노드: 변경할 값만 딕셔너리로 반환
def generate_answer(state: AgentState) -> dict:
    return {"answer": f"{state['question']}에 대한 답변"}


def validate_answer(state: AgentState) -> dict:
    return {"is_valid": len(state["answer"]) >= 10}


def fallback(state: AgentState) -> dict:
    return {"answer": "답변을 확인하지 못했습니다."}


# 3. 조건 분기 함수
def route_answer(state: AgentState) -> str:
    return "success" if state["is_valid"] else "failure"


# 4. 그래프 구성
builder = StateGraph(AgentState)
builder.add_node("generate", generate_answer)
builder.add_node("validate", validate_answer)
builder.add_node("fallback", fallback)

builder.add_edge(START, "generate")
builder.add_edge("generate", "validate")
builder.add_conditional_edges(
    "validate",
    route_answer,
    {"success": END, "failure": "fallback"},
)
builder.add_edge("fallback", END)

# 5. 컴파일 및 실행
graph = builder.compile()
result = graph.invoke({"question": "출장비 지급 기준은?"})
```

```text
START → generate → validate ──( success )──> END
                       │
                       └──( failure )──> fallback → END
```

---

## 3. 상태 병합 방식

노드가 반환한 값은 기본적으로 기존 값을 덮어쓴다. 값을 누적하려면 `Annotated`로 병합 함수를 지정한다.

```python
import operator
from typing import Annotated, TypedDict


class WorkflowState(TypedDict, total=False):
    question: str
    sources: list[dict]                             # 덮어쓰기
    passed: bool
    trace: Annotated[list[str], operator.add]       # 뒤에 이어 붙이기
```

`total=False`로 설정하면 모든 키를 처음부터 전달하지 않아도 된다.

---

## 4. 검색 결과에 따른 분기

```text
START → search → pick(state) ──( found )─────────> found ────────> END
                     │
                     └──( insufficient )──> insufficient ──> END
```

```python
def build_graph(search, routes: dict, pick):
    g = StateGraph(WorkflowState)
    g.add_node("search", search)
    for name, step in routes.items():
        g.add_node(name, step)
        g.add_edge(name, END)
    g.add_edge(START, "search")
    g.add_conditional_edges("search", pick, {name: name for name in routes})
    return g.compile()
```

그래프의 구조와 실제 작업 함수를 분리하면 테스트할 때 가짜 함수를 쉽게 전달할 수 있다.

| 갈래 | 조건 | 처리 |
| :--- | :--- | :--- |
| `found` | 근거가 임계값을 통과 | 문서별 버전 정보 조회 |
| `insufficient` | 근거 부족 | 안내 문구 저장 |

---

## 5. 핵심 정리

* 노드는 전체 상태가 아니라 **변경할 값만** 반환한다.
* 단순한 순차 실행은 LCEL로 충분하고, 분기나 반복, 중단이 필요하면 LangGraph를 사용한다.
* 이전 노드로 되돌아가는 반복 구조에는 최대 횟수를 둔다.
