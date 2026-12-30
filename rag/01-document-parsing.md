# RAG 문서 파싱 (Document Parsing)

PDF, Word, 한글, Excel, PowerPoint 문서에서 본문과 표를 추출해 공통 형식으로 변환하는 방법 정리.

---

## 1. 파싱의 역할

```text
원본 문서 → [ 파싱 ] → 청킹 → 임베딩 → 벡터 DB 저장 → 검색
```

문서 형식이 달라도 이후 단계에서 같은 방식으로 처리할 수 있도록 하나의 구조로 변환한다.

```text
ParsedDoc
├── blocks: list[ParsedBlock]
│     ├── kind      조항 | 표
│     ├── locator   문서 안 위치 (p.3, 표1, 슬라이드 2)
│     └── text      본문 (표는 마크다운)
├── page_count
└── table_count
```

---

## 2. 형식별 라이브러리

| 확장자 | 라이브러리 | 처리 방법 |
| :--- | :--- | :--- |
| `.pdf` | `pypdf`, `pdfplumber` | 페이지 단위로 글자와 표 추출 |
| `.docx` | `python-docx` | 문단과 표를 본문 순서대로 추출 |
| `.hwpx` | `zipfile`, `xml` (표준 라이브러리) | 압축 안의 `section*.xml` 분석 |
| `.xlsx` | `openpyxl` | 시트 단위로 표 변환 |
| `.pptx` | `python-pptx` | 슬라이드의 글, 표, 차트, 발표자 노트 추출 |

### pypdf와 pdfplumber 비교

| 비교 항목 | pypdf | pdfplumber |
| :--- | :--- | :--- |
| **글자 추출** | 가능 | 가능 |
| **표 인식** | 불가 (표가 세로로 풀림) | 가능 (선을 기준으로 탐색) |
| **설치 크기** | 가벼움 | 상대적으로 무거움 |

기본 글자 추출은 `pypdf`를 사용하고, 표가 필요한 경우에만 `pdfplumber`를 사용한다.

---

## 3. 표를 마크다운으로 변환

```python
import pdfplumber


def _table_to_markdown(headers: list[str], rows: list[list[str]]) -> str:
    head = "| " + " | ".join(headers) + " |"
    sep = "|" + "---|" * len(headers)
    body = ["| " + " | ".join(str(c) for c in r) + " |" for r in rows]
    return "\n".join([head, sep, *body])


def _cell(value) -> str:
    # 셀 안의 줄바꿈을 공백으로 바꾸고 구분 기호를 이스케이프
    if value is None:
        return ""
    return " ".join(str(value).split()).replace("|", "\\|")


with pdfplumber.open("sample.pdf") as pdf:
    for table in pdf.pages[1].extract_tables():
        rows = [[_cell(c) for c in row] for row in table]
        print(_table_to_markdown(rows[0], rows[1:]))
```

셀 안에 줄바꿈이 남아 있으면 마크다운 표가 깨지므로 변환 전에 정리해야 한다.

---

## 4. 확장자별 처리 함수 연결

`if`문을 늘리는 대신 확장자와 함수를 딕셔너리로 연결한다.

```python
HANDLERS = {
    ".docx": parse_docx,
    ".pdf": parse_pdf,
    ".hwpx": parse_hwpx,
    ".xlsx": parse_xlsx,
    ".pptx": parse_pptx,
}


def parse_local(path: str | Path) -> ParsedDoc | None:
    p = Path(path)
    ext = p.suffix.lower()
    handler = HANDLERS.get(ext)

    # 1. 읽을 수 없는 형식은 해결 방법과 함께 안내
    if handler is None:
        raise ValidationFailed(
            f"읽을 수 없는 형식입니다: {ext}",
            detail=_CONVERT_HINT.get(ext, "핸들러를 추가하면 지원할 수 있습니다"),
        )

    # 2. 손상된 파일은 로그를 남기고 None 반환
    try:
        doc = handler(p)
    except Exception as exc:
        log.warning("로컬 파싱 실패 (%s): %s", p.name, exc)
        return None

    # 3. 글자가 없으면 스캔본으로 판단
    if not doc.blocks:
        raise ValidationFailed(f"문서에서 글자를 찾지 못했습니다: {p.name}")

    return doc
```

| 확장자 | 안내 |
| :--- | :--- |
| `.hwp` | 한글에서 HWPX 또는 PDF로 저장 |
| `.doc`, `.ppt`, `.xls` | `.docx`, `.pptx`, `.xlsx`로 저장 |
| `.zip` | 압축을 풀고 문서를 한 건씩 등록 |

---

## 5. 형식별 예외 상황

| 형식 | 문제 | 해결 |
| :--- | :--- | :--- |
| **Excel** | 병합 셀은 왼쪽 위 칸에만 값이 있음 | 병합 범위 전체에 같은 값 채우기 |
| **Excel** | 저장된 계산값이 없는 수식은 `None`으로 읽힘 | 수식을 함께 읽어 `계산값 없음`으로 표시 |
| **Excel** | 한 시트에 표가 여러 개 있음 | 빈 행을 기준으로 영역 분리 |
| **PowerPoint** | 그룹 안의 도형이 누락됨 | 그룹을 재귀적으로 탐색 |
| **Markdown** | 제목 줄이 본문과 섞임 | `#` 제목을 위치 정보(`locator`)로 사용 |
| **TXT** | 한글이 깨짐 | `utf-8-sig`, `cp949` 순서로 디코딩 시도 |
| **스캔 PDF** | 글자 정보가 없음 | OCR 사용 |

---

## 6. 핵심 정리

* 검색 품질은 파싱 결과의 영향을 받으므로 블록 수, 표 수, 페이지 수를 테스트로 고정한다.
* 같은 규정이라도 문서 형식에 따라 파싱 결과가 달라질 수 있다.
* 읽지 못한 파일을 조용히 넘기지 않고 이유와 해결 방법을 함께 알려준다.
