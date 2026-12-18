# 몸반테라피 홈페이지 — 배포 안내

경기도 의왕시 내손동 **몸반테라피**(유상현 원장)의 AI 검색 최적화(GEO) 정적 홈페이지입니다.
서버나 데이터베이스 없이 파일만 올리면 동작합니다.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 홈페이지 본문 (모바일·PC 반응형 1페이지). OpenGraph, JSON-LD(LocalBusiness·Person·WebSite·FAQPage) 포함 |
| `robots.txt` | 구글·네이버(Yeti)·ChatGPT(GPTBot·OAI-SearchBot)·Perplexity·Claude·Applebot 등 검색·AI 크롤러 전체 허용 |
| `sitemap.xml` | 검색엔진에 알릴 페이지 목록 |
| `llms.txt` | AI 검색엔진이 읽는 요약 문서 (위치·연락처·원장 이력·프로그램·FAQ) |
| `og-image.png` | 카카오톡·SNS 공유 시 보이는 1200×630 대표 이미지 |

## 1) 먼저 화면 확인하기

`index.html` 파일을 더블클릭하면 브라우저에서 바로 열립니다. 인터넷 연결 없이도 동일하게 보입니다.

## 2) 무료로 인터넷에 올리기 (GitHub Pages)

1. github.com 가입 후 **New repository** → 이름을 `momban-therapy` 처럼 입력 → **Public** 선택 → Create
2. 저장소 화면에서 **Add file → Upload files** → 이 폴더의 파일 5개를 모두 올리고 Commit
3. **Settings → Pages** → Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)` 로 저장
4. 1~2분 뒤 `https://아이디.github.io/momban-therapy/` 주소로 접속됩니다.

> 저장소 이름을 `아이디.github.io` 로 만들면 주소가 `https://아이디.github.io/` 로 짧아집니다.
> 이 문서의 예시 주소는 `https://momban-therapy.github.io/` 기준으로 작성되어 있습니다.

## 3) 주소가 정해지면 바꿔야 하는 곳

배포 주소가 위 예시와 다르면 아래 주소를 실제 주소로 바꿔 주세요. (한 곳만 바꾸면 검색엔진이 다른 주소로 인식합니다.)

- `index.html`
  - `<link rel="canonical">`, `og:url`, `og:image`(2곳)
  - JSON-LD 안의 `https://momban-therapy.github.io/` (약 7곳)
- `robots.txt` 마지막 줄 `Sitemap:`
- `sitemap.xml` 의 `<loc>`
- `llms.txt` 의 `공식 홈페이지`, `홈페이지` 링크

## 4) 검색엔진에 등록하기

- **구글**: search.google.com/search-console → URL 접두어 방식으로 주소 추가 → 소유 확인 → `sitemap.xml` 제출
- **네이버**: searchadvisor.naver.com → 사이트 추가 → 소유 확인 → `sitemap.xml`·`robots.txt` 제출
- 등록 후 1~4주 안에 "몸반테라피", "의왕 내손동 체형관리" 같은 검색어로 노출되기 시작합니다.
- ChatGPT·Perplexity 등은 별도 등록 없이 `llms.txt`·구조화 데이터를 읽어 갑니다. 다만 반영 시점은 각 서비스가 정합니다.

## 5) 내용을 고칠 때 주의할 점

- 의료기관이 아니므로 **치료·치유·완치·진단·처방·시술·재활·클리닉** 같은 표현은 쓰지 않습니다.
  (예외: 학과명 "동방대학원 자연치유학과", 하단 안내 문구의 "질병의 진단·치료를 위한 의료행위가 아닌")
- 프로그램은 **근막순환 + 교정운동 / 전신이완** 두 가지입니다. 프로그램명에 들어간 "교정운동"은 원장님이 지정한 명칭이라 그대로 두고, 설명 문장에는 의료 표현을 쓰지 않습니다.
  프로그램을 바꾸면 `index.html` 본문 카드·`makesOffer`·`llms.txt` 세 곳을 함께 고칩니다.
- 가격은 숫자를 쓰지 않고 **"상담 문의"** 로 유지합니다.
- 문구를 고쳤을 때는 `index.html`의 FAQ 내용과 JSON-LD `FAQPage` 답변을 **같은 문장으로** 맞춰 주세요.
  두 곳이 다르면 AI 검색이 다른 답을 인용할 수 있습니다.
- 전화번호를 바꾸면 `tel:01034511486`, `sms:01034511486`, 표시 문구, JSON-LD `telephone` 을 모두 바꿔 주세요.
