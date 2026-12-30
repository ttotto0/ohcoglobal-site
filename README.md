# ohcoglobal-site

컨설팅법인 주식회사 오코글로벌(OHCO GLOBAL) 공식 홈페이지 **https://ohcoglobal.com** 의 소스 저장소입니다.
Netlify(`vocal-klepon-8a60d5.netlify.app`)에 연결되어 `main` 브랜치에 푸시하면 자동 배포됩니다.

## 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 공식 홈페이지 본문 (Netlify Forms `contact` 상담 폼, 네이버 사이트 확인 메타 포함) |
| `portrait.jpg` | 대표 프로필 사진 |
| `nasdaq_4charts.png` | 홈페이지 「시장 현황」 탭의 최신 나스닥 4종 차트 |
| `google2bed8865640a97b7.html` | Google Search Console 소유 확인 파일 |
| `robots.txt`, `sitemap.xml` | 검색엔진 수집 설정 및 사이트맵 |
| `markets/` | 「지난 리포트 보관함」 — 미국 증시 마감 리포트 날짜별 아카이브 |
| `markets/reports.json` | 아카이브 목록 매니페스트 (매일 리포트 추가용) |
| `markets/assets/` | 날짜별 리포트 PNG·DOCX 및 차트 이미지 |
| `data/` | 「시장 현황」 5개 자료실 — `data/bonds/`, `data/stocks/`, `data/fx/`, `data/realestate/`, `data/crypto/` (각 `index.html` · `items.json` · `files/`) |
| `data/README.md` | 자료실 `items.json` 스키마 및 새 자료 등록 절차 |

## 새 날짜 리포트 추가

`markets/README.md`의 절차를 따릅니다.

## 시장별 자료실에 새 자료 추가

`data/README.md`의 절차를 따릅니다. (파일은 `data/{cat}/files/`, 목록은 `data/{cat}/items.json`의 `items[0]`에 추가 → 홈페이지 「시장 현황」 탭과 자료실 페이지에 자동 반영)
