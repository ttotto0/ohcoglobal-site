# markets/ — 미국 증시 마감 리포트 보관함

`https://ohcoglobal.com/markets/` 로 서비스되는 날짜별 리포트 아카이브입니다.
매일 08:30 KST 미국시장 마감 리포트(한글·영문 Word + 나스닥 4종 차트)를 발송한 뒤, 아래 순서대로 새 날짜를 추가하면 됩니다.

## 파일 구조

```
markets/
  index.html               날짜별 카드 목록 (최신순)
  reports.json             기계용 매니페스트 (reports[0] = 최신)
  YYYY-MM-DD.html          개별 리포트 상세 페이지 (한글·English 탭, 미리보기, 다운로드)
  assets/
    archive.css
    us_market_YYYY-MM-DD_ko_preview.png / _en_preview.png
    us_market_YYYY-MM-DD_ko.docx         / _en.docx
    nasdaq_4charts_YYYY-MM-DD_ko.png     / _en.png
```

## 새 날짜(YYYY-MM-DD) 추가 절차 (결정적 순서)

1. **자산 복사** — 리포트 생성 산출물을 `markets/assets/`로 복사하며 위 파일명 규칙으로 이름을 맞춥니다.
   - `downloads/us_market_<date>_ko.docx` → `assets/us_market_<date>_ko.docx`
   - `downloads/us_market_<date>_en.docx` → `assets/us_market_<date>_en.docx`
   - `downloads/us_market_<date>_ko_preview.png` → `assets/us_market_<date>_ko_preview.png`
   - `downloads/us_market_<date>_en_preview.png` → `assets/us_market_<date>_en_preview.png`
   - `downloads/nasdaq_4charts_<date>_ko.png` → `assets/nasdaq_4charts_<date>_ko.png`
   - `downloads/nasdaq_4charts_<date>_en.png` → `assets/nasdaq_4charts_<date>_en.png`
2. **상세 페이지** — 기존 `YYYY-MM-DD.html`(예: `2026-12-29.html`)을 본떠 날짜·지수 수치·요약·파일명·이전/다음 링크만 바꿔 새로 만듭니다.
   - 수치는 반드시 해당 날짜 확정 종가 리포트(`work/us-market-template/build_<YYYYMMDD>_final.py`의 `FINAL_KO`/`FINAL_EN`)에서만 가져옵니다.
   - 이전 날짜 페이지의 `다음 리포트` 링크를 새 페이지로 바꿉니다.
3. **목록 카드** — `index.html`의 `<!-- REPORT-CARD:START <date> -->` 마커 **바로 위**에 새 카드 블록을 통째로 복사해 넣고(최신순 유지), 카드 안 날짜·제목·요약·지수 5칸·링크를 새 값으로 교체합니다. `총 N건` 숫자와 `reports.json`의 `updated` 날짜도 갱신합니다.
4. **매니페스트** — `reports.json`의 `reports` 배열 맨 앞(`[0]`)에 새 항목을 추가합니다.
5. **사이트맵** — `../sitemap.xml`에 `https://ohcoglobal.com/markets/<date>.html` `<url>`을 추가합니다.
6. **푸시** — `git add -A && git commit -m "Add U.S. market report <date>" && git push origin main` → Netlify 자동 배포.
