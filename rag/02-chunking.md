# 규정 문서 청킹 (Chunking)

파싱한 문서를 검색 단위로 나누는 청킹의 기준과 조항, 표, 장·절 제목을 처리하는 방법 정리.

---

## 1. 청크 크기의 영향

| 조각이 클 때 | 조각이 작을 때 |
| :--- | :--- |
| 단어가 많아 검색에 잘 걸림 | 검색 위치가 정확함 |
| 답과 관계없는 글자가 함께 전달됨 | 앞뒤 맥락이 잘릴 수 있음 |
| 토큰 비용 증가 | 관리할 조각 수 증가 |

사내 규정은 `제N조` 단위로 내용이 구분되므로 글자 수보다 **문서의 구조**를 우선 기준으로 사용한다.

---

## 2. 청킹 규칙

```text
ParsedDoc
   │
   ├── 표   → 나누지 않고 1개 = 1청크
   │
   └── 본문 → 장·절 제목에서 분리
               → 조 단위로 분리
                   → 1,200자를 넘으면 추가 분할
```

| 대상 | 규칙 |
| :--- | :--- |
| **조** | 줄 맨 앞에 있고 괄호 제목까지 있어야 조 제목으로 인식 |
| **장, 절, 부칙** | 본문에서 제외하고 다음 조의 위치 정보(`locator`) 앞에 추가 |
| **별표, 서식** | `[별표2]`부터는 장에서 분리해 별도 위치로 기록 |
| **목차** | 제목을 뺀 본문이 10자 미만이면 독립된 청크로 만들지 않음 |
| **표** | 길이가 길어도 분할하지 않음 |

---

## 3. 조 제목 정규식 개선

처음에는 본문에 언급된 `제14조의 상한을 초과하여`까지 조 제목으로 인식해 청크가 잘못 나뉘었다.

```python
import re

# 개선 전: 문장 중간의 '제14조'도 인식
_ARTICLE = re.compile(r"(제\s*\d+\s*조(?:의\s*\d+)?\s*(?:\([^)]{1,30}\))?)")

# 개선 후: 줄의 시작 + 괄호 제목 필수
_ARTICLE = re.compile(
    r"^[ \t]*(제\s*\d+\s*조(?:의\s*\d+)?\s*\([^)\n]{1,30}\))",
    re.M,
)
```

```text
제14조(숙박비) 숙박비는 다음과 같다.     → 조 제목 O
제14조의 상한을 초과하여 지급할 수 있다.  → 조 제목 X
```

`re.M`을 사용하면 `^`가 문서 전체가 아닌 각 줄의 시작과 일치한다.

---

## 4. 긴 조항 분할

조 하나가 최대 길이를 넘을 때만 `RecursiveCharacterTextSplitter`를 사용한다.

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

MAX_CHARS = 1200


def _hard_wrap(text: str, limit: int = MAX_CHARS) -> list[str]:
    if len(text) <= limit:
        return [text]
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=limit,
        chunk_overlap=0,
        separators=["\n\n", "\n", "다. ", ". ", " ", ""],
        keep_separator="end",
    )
    return splitter.split_text(text)
```

`separators`는 앞에서부터 차례로 시도하므로 문단, 줄, 문장 순서로 자연스러운 위치에서 나뉜다. 나뉜 조각의 위치에는 `(1/3)`과 같은 순번을 붙인다.

---

## 5. 테스트로 규칙 고정

```python
def test_table_is_never_split() -> None:
    big_table = "| 직급 | 일비 |\n|---|---|\n" + "\n".join(
        f"| {i}급 | {i * 1000}원 |" for i in range(1, 121)
    )
    chunks = chunk(ParsedDoc(blocks=[ParsedBlock("표", "별표1 · p.4", big_table)]))
    assert len(chunks) == 1
    assert chunks[0].text == big_table
```

| 테스트 | 확인 내용 |
| :--- | :--- |
| 표 분할 금지 | 긴 표도 1개의 청크로 유지되는가 |
| 조 단위 유지 | 한 조의 여러 항이 한 청크에 있는가 |
| 장 제목 분리 | 다음 장의 제목이 앞 조의 본문에 섞이지 않는가 |
| 목차 제외 | 목차 줄이 독립된 청크가 되지 않는가 |
| 형식 간 비교 | 같은 문서의 HWPX와 DOCX가 같은 청크 수를 만드는가 |

---

## 6. 핵심 정리

* 문서에 명확한 구조가 있으면 그 구조를 청킹 기준으로 사용한다.
* `locator`는 답변의 출처 표시에 그대로 사용되므로 정확해야 한다.
* 표를 중간에서 자르면 제목 행과 값의 관계가 사라진다.
* 청크 개수만 보지 말고 가장 짧은 청크와 위치 정보를 직접 확인한다.
