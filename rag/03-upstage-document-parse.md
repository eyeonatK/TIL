# Upstage Document Parse와 OCR

스캔 문서를 처리하기 위한 상용 문서 파싱 API 연동과 로컬 파서와의 비교 정리.

---

## 1. 상용 파서가 필요한 경우

스캔 PDF는 글자가 아닌 이미지로 구성되어 있어 `pypdf`와 `pdfplumber`로는 내용을 추출할 수 없다. 이때 OCR을 지원하는 파서를 사용한다.

| 비교 항목 | 로컬 파서 | 상용 API 파서 |
| :--- | :--- | :--- |
| **스캔본 PDF** | 불가 | OCR로 처리 |
| **PDF 표** | `pdfplumber` 사용 시 가능 | 가능 |
| **비용** | 없음 | 페이지 단위 과금 |
| **사용 한도** | 없음 | 계정 등급에 따라 다름 |
| **네트워크** | 오프라인 가능 | 필수 |
| **문서 외부 전송** | 없음 | 발생 |

---

## 2. 응답 구조

문서를 요소(Element) 목록으로 나누어 반환한다.

| 필드 | 설명 |
| :--- | :--- |
| `elements[i].category` | 요소의 종류 (`table`, `paragraph`, `heading1`, `figure` 등) |
| `elements[i].page` | 요소가 있는 페이지 |
| `elements[i].content` | `text`, `html`, `markdown` 형식의 내용 |

`ocr` 옵션을 `force`로 지정하면 문서 전체에 OCR을 적용하고, `auto`는 필요한 경우에만 적용한다.

---

## 3. 설정 추가

```python
class Settings(BaseSettings):
    # ...
    upstage_api_key: SecretStr | None = None
    upstage_base_url: str = "https://api.upstage.ai/v1"
    upstage_parse_model: str = "document-parse"
    upstage_parse_ocr: str = "auto"
```

---

## 4. 어댑터 구현

```python
def _post(p: Path) -> dict:
    settings = get_settings()
    url = f"{settings.upstage_base_url.rstrip('/')}/document-digitization"
    try:
        with httpx.Client(timeout=180.0) as client, p.open("rb") as fh:
            response = client.post(
                url,
                headers=_headers(),
                files={"document": (p.name, fh)},
                data={
                    "model": settings.upstage_parse_model,
                    "ocr": settings.upstage_parse_ocr,
                    "output_formats": "['markdown']",
                },
            )
            response.raise_for_status()
    except httpx.HTTPError as e:
        status = getattr(getattr(e, "response", None), "status_code", None)
        raise ExternalServiceError(
            f"Upstage 문서 파싱 실패: {e}", detail=_HINTS.get(status, "")
        ) from e
    return response.json()
```

응답의 `elements`는 로컬 파서와 같은 `ParsedDoc`으로 변환한다. 이후 청킹 단계는 어떤 파서를 사용했는지 알 필요가 없다.

```text
로컬 파서 ────┐
              ├──> ParsedDoc ──> 청킹 ──> 임베딩
Upstage API ─┘
```

| `category` | 변환 결과 |
| :--- | :--- |
| `table`, `chart` | 표 블록 |
| `paragraph`, `heading1`, `list` 등 | 조항 블록 |
| `header`, `footer`, `figure` | 제외 |

---

## 5. 상태 코드별 안내

| 코드 | 원인 |
| :--- | :--- |
| `401` | API 키가 잘못되었거나 차단됨 |
| `403` | 크레딧 부족 |
| `413` | 파일 용량 또는 페이지 수 초과 |
| `415` | 지원하지 않는 파일 형식 |
| `422` | 파일이 손상되어 열 수 없음 |
| `429` | 요청이 너무 많음 |

---

## 6. 핵심 정리

* 로컬 파서를 기본으로 사용하고 스캔본처럼 필요한 경우에만 API를 호출한다.
* 페이지 단위로 과금되므로 문서 전체를 처리하기 전에 비용을 계산한다.
* OCR 결과는 금액처럼 중요한 값을 정답 목록과 비교해 확인한다.
* 사내 문서를 외부 API로 전송해도 되는지 먼저 확인한다.

---

## 7. 참고 레퍼런스

- [Upstage - Document Parsing 문서](https://console.upstage.ai/ko/docs/capabilities/parse/document-parsing)
