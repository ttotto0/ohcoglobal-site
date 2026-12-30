# data/ — 시장별 자료실 (Market Data Warehouse)

`https://ohcoglobal.com/data/{cat}/` 로 서비스되는 5개 시장 자료실입니다.
홈페이지 「시장 현황」 섹션의 6개 탭 중 5개 탭(채권 시장 · 주식 시장 · 환율 · 부동산 · 가상 자산)이 각 자료실의 `items.json`을 불러와 최신 자료를 자동으로 보여줍니다.

| 탭 | 디렉터리 | 페이지 | 내용 |
|---|---|---|---|
| 채권 시장 | `data/bonds/` | `/data/bonds/` | 미 국채·국고채 금리, 듀레이션, 금리 사이클 |
| 주식 시장 | `data/stocks/` | `/data/stocks/` | 미국·한국 증시 마감 브리핑, 지수·업종 분석 |
| 환율 | `data/fx/` | `/data/fx/` | 원·달러 환율, 주요 통화, 달러 인덱스 |
| 부동산 | `data/realestate/` | `/data/realestate/` | 아파트·상가·오피스 동향, 부동산 세제·정책 |
| 가상 자산 | `data/crypto/` | `/data/crypto/` | 비트코인·이더리움 등 시장 동향, 규제·제도 |

## 디렉터리 구조

```
data/
  README.md                이 문서
  {cat}/                   bonds · stocks · fx · realestate · crypto
    index.html             자료실 페이지 (items.json을 읽어 카드 자동 렌더, 실패 시 정적 HTML 유지)
    items.json             자료 목록 매니페스트 (items[0] = 최신, 날짜 내림차순)
    files/                 원문 파일 보관 폴더 (.gitkeep으로 빈 폴더 유지)
```

## items.json 스키마

```json
{
  "schema": "ohcoglobal-data-warehouse/1",
  "category": "bonds",
  "category_ko": "채권 시장",
  "title_ko": "채권 시장 자료실",
  "archive_url": "/data/bonds/",
  "sort": "date desc (newest first)",
  "updated": "YYYY-MM-DD",
  "items": [
    {
      "date": "YYYY-MM-DD",
      "weekday_ko": "화",
      "title": "자료 제목",
      "summary": "한두 줄 요약",
      "page": "/data/bonds/files/YYYY-MM-DD-report.pdf",
      "files": [
        { "label": "PDF 보기", "href": "/data/bonds/files/YYYY-MM-DD-report.pdf" },
        { "label": "요약 워드 ↓", "href": "/data/bonds/files/YYYY-MM-DD-summary.docx" }
      ],
      "tags": ["국고채", "금리"]
    }
  ]
}
```

- `date`, `title` 은 필수에 가깝게 적습니다. `summary`, `page`, `files`, `tags`, `weekday_ko` 는 선택입니다.
- `page` 가 있으면 카드의 「리포트 보기 →」 버튼이 그 주소로 연결됩니다.
- `files[].href` 가 `.docx`/`.pdf` 등이면 자동으로 `download` 링크로, `.png`/`.jpg`면 새 탭으로 열립니다.
- **없는 자료를 지어내지 않습니다.** 실제 분석 산출물이 생겼을 때만 항목을 추가합니다.

## 새 자료 추가 절차 (결정적 순서)

1. **파일 복사** — 원문 파일을 `data/{cat}/files/`에 `YYYY-MM-DD-<짧은이름>.<확장자>` 규칙으로 넣고 git에 커밋합니다.
2. **매니페스트** — `data/{cat}/items.json`의 `items` 배열 맨 앞(`[0]`)에 새 항목을 추가하고 `updated` 날짜를 오늘로 바꿉니다. (날짜 내림차순 유지)
3. **자동 반영** — `data/{cat}/index.html`은 수정하지 않아도 `items.json`을 읽어 카드를 자동으로 그립니다. 홈페이지 「시장 현황」 탭도 같은 파일을 읽어 자동 갱신됩니다.
   - 단, JS가 실행되지 않는 환경(검색 크롤러 일부)을 위해 `data/{cat}/index.html`의 `#whList` 안 정적 HTML도 새 목록으로 맞춰 두는 것을 권장합니다.
   - 홈페이지 `index.html`의 `data-wh="{cat}"` 블록은 JS 로딩 실패 시 정적 폴백만 보여줍니다(주식 시장 탭은 2026-12-29·2026-12-28 두 건이 정적 폴백으로 들어 있음). 필요 시 같은 요령으로 맞춥니다.
4. **주식 시장 특례** — 미국시장 마감 리포트(한글·영문 Word, 미리보기 PNG, 나스닥 4종 차트)는 `markets/` 보고관에 본체가 있고, `data/stocks/items.json`은 그 파일들을 링크하는 항목으로 유지합니다. 새 날짜 리포트는 `markets/README.md` 절차로 만든 뒤 `data/stocks/items.json` `items[0]`에도 같은 날짜 항목(path는 `/markets/...`)을 추가합니다.
5. **사이트맵** — 자료실 카테고리 페이지(`/data/{cat}/`)는 이미 `sitemap.xml`에 등록되어 있으므로 개별 파일 추가 시에는 사이트맵 수정이 필요 없습니다.
6. **푸시** — `git add -A && git commit -m "Add <cat> material YYYY-MM-DD" && git push origin main` → Netlify 자동 배포.
