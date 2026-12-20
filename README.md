# 파크레스트 해남 (PARKREST HAENAM) — 단독 분양 홈페이지

일레븐건설 `파크레스트 해남` 단독 분양 홍보 홈페이지입니다. 정적 사이트(GitHub Pages)로 배포됩니다.

- 라이브 도메인: https://parkresthaenam.co.kr/ (GitHub Pages custom domain, `CNAME`)
- 저장소: https://github.com/manwoo0731-dot/parkrest-haenam
- 구성: `index.html` · `style.css` · `images/` · `guide/` (질문형 분양 가이드 5편 + 목록) · `robots.txt` · `sitemap.xml` · `llms.txt` · `CNAME` · `favicon.svg`
- 모든 내부 자산 경로는 상대경로(`./images/...`, `./style.css`, 가이드 페이지는 `../../images/...`)입니다.

## 분양 가이드 (`/guide/`)

실제 검색어(해남 파크레스트 분양가격·가격·입주일·모델하우스·3차 등) 기반 질문형 하위 페이지입니다.

- 목록: `https://parkresthaenam.co.kr/guide/` (`guide/index.html`)
- `guide/price/` — 해남 파크레스트 해남 분양가격·층별 공급금액
- `guide/plan/` — 63·84A·84B 평면 비교
- `guide/payment/` — 계약금·중도금·잔금 납부 조건
- `guide/model-house/` — 모델하우스 위치·방문 예약
- `guide/parkrest-3rd/` — 해남 파크레스트 3차·입주일·입지·교통 총정리
- 공통: `guide/guide.css`, 상단 헤더·푸터, 하단 관심고객 폼(유입경로 자동 추적 `가이드 · {제목} | 유입: ...`), `Article` + `FAQPage` + `BreadcrumbList` JSON-LD

## 문의·상담 폼 (전용 Google Apps Script)

- 시트: `파크레스트 해남 관심고객` — https://docs.google.com/spreadsheets/d/1O0FVYIWTEZVkvkRx8y_nqTOqrJdYwf6oBgb2bblt4mo/edit
  - 헤더: `접수일시 | 성함 | 연락처 | 유입경로 | 확인상태` (확인상태 드롭다운: 미확인/확인/상담완료/계약)
- Apps Script 프로젝트: `파크레스트 해남 관심고객 웹앱` (시트에 바인딩, 배포 버전 1)
  - 웹 앱 URL: https://script.google.com/macros/s/AKfycbwpIqQYeTp5A4U2qoyJhvcPTjcel1_aszDUyrj6fPkePdU4KBp297iOFt18SNPmEIF5/exec
  - `doPost`: 접수일시·성함·연락처·유입경로·확인상태 기록 + `manwoo05@naver.com`으로 `[파크레스트 해남] 새 관심고객 접수` 알림 메일 즉시 발송
  - `doGet`: 상태 확인용 JSON
  - `setupSheet()`: 헤더·서식·드롭다운 초기 세팅
- 폼 유입경로: `sessionStorage` 기반 최초 외부 `document.referrer` 호스트 + `utm_source / utm_medium / utm_campaign` → `source` 필드
  (`파크레스트 해남 홈페이지 | 유입: {도메인 또는 직접방문} (utm: ...)`)
- 소스 백업: 워크스페이스 `parkrest-haenam-apps-script/Code.gs`

## 폰트

- KoPubWorld Dotum 웹폰트 CDN: `https://cdn.jsdelivr.net/npm/font-kopubworld@1.0.3/css/dotum.min.css` (weight 300 / 400 / 700)
- 글자 선명도: `-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; text-rendering: optimizeLegibility`
