# 청담컴퍼니 홈페이지

`index.html`, `data/`, `img/` 폴더와 관리자 페이지(`admin.html`, `admin/`)를 통째로 올리면 그대로 웹사이트가 됩니다. 별도 서버 코드·빌드·외부 라이브러리 없이 이 폴더만으로 동작합니다(제목·본문 글꼴 Pretendard만 CDN에서 불러오며, 막힌 환경에서는 시스템 글꼴로 보입니다).

## 구성

- `data/content.json` — 재석 님이 자주 바꾸는 텍스트·설정(기본정보·연락처·상담 링크, 히어로·섹션 문구, 공간별 비용 기준표, FAQ 6문항, 견적 문자 템플릿). `index.html`은 기존 정적 HTML 텍스트를 그대로 두고, 페이지 로드 시 `fetch('data/content.json', { cache: 'no-store' })`로 이 파일을 읽어 `textContent` 위주로 안전하게 반영합니다(`javascript:` 등 안전하지 않은 링크는 차단). 파일이 없거나 로드에 실패해도 정적 HTML 그대로 보입니다.
- `admin.html` · `admin/index.html` — 홈페이지 관리자 페이지(두 파일 내용 동일). `cheongdamcompany.kr/admin` 또는 `cheongdamcompany.kr/admin.html`로 바로 접속할 수 있습니다.
  - `<meta name="robots" content="noindex, nofollow">` 포함, `sitemap.xml`에는 넣지 않음
  - GitHub Personal Access Token(비밀번호 칸, 브라우저 `localStorage`에만 저장) · 저장소(기본 `jsks0717-create/cheongdam-homepage`) · 브랜치(기본 `main`)를 입력해 연결
  - 탭 5개: ① 기본정보·연락처·링크(사업자등록번호, 카카오톡/네이버 톡톡 링크, 영업시간 포함) ② 메인 히어로·소개 문구 ③ 공간별 단가표(행 추가/삭제/수정) ④ FAQ(추가/삭제/수정) ⑤ 견적 문자 템플릿
  - `[변경사항 홈페이지에 바로 반영하기]`를 누르면 GitHub Contents API로 `data/content.json`의 현재 `sha`를 조회한 뒤 UTF-8 Base64(`TextEncoder` → Base64)로 인코딩해 `Update homepage content via admin` 커밋 메시지로 PUT 저장합니다. 성공하면 “저장 완료! 약 10~30초 뒤 cheongdamcompany.kr에 자동 반영됩니다.”와 홈페이지 확인 링크를 보여주고, 실패하면 토큰 권한 부족·저장소 미연결 등을 쉬운 한국어로 안내합니다.
  - 토큰·비밀번호는 HTML/JS 소스에 하드코딩되어 있지 않습니다.
- `index.html` — 페이지 한 장 (HTML/CSS/JS 포함)
  - `<title>`, `<meta name="description">`, 네이버 서치어드바이저 소유확인(`naver-site-verification`), 구글 서치 콘솔(`google-site-verification`), `canonical`, Open Graph(`og:url`, `og:image` 절대 주소), `twitter:image`, JSON-LD(`HomeAndConstructionBusiness` — `url`·`image`·`openingHoursSpecification` 포함, `FAQPage` — 화면 FAQ 아코디언과 같은 문구) 포함
  - 시공 지역 문구: **서울 · 경기 · 충청 (그 외 지역 별도 문의)** — 히어로, FAQ, 푸터, 타이틀·메타·JSON-LD에 동일하게 반영
  - 컬러 팔레트: 화이트 `#FFFFFF`, 섹션/카드 연한 블루그레이 `#F3F7FB`, 다크 차콜 `#1A222C`, 로고 그레이 `#787878`, 로고 블루 `#0077C5`
  - 섹션: 상단 내비게이션(핵심 원칙 · 전후 비교 · 시공 사례 · 소재 비교 · 비용 기준 · FAQ · 문자 견적 양식) → 히어로(좌측 카피 + CTA 3개 / 우측 타일 단면 그래픽 카드 / 하단 원칙 3항목 띠) → 3대 원칙 → 전후 비교(Before/After 드래그·터치 슬라이더) → 시공 사례(지역 필터 + 23개 현장 카드 + 개별 네이버 블로그 후기 링크 + 사진 갤러리·라이트박스) → 소재 비교(마페이 케라폭시 vs 폴리우레아 vs 백시멘트 표 + 아덱스 실리콘 카드) → 비용 기준(비용 요인 5가지 + 공간별 견적 기준표, 확정 단가 전까지 ‘확정 단가 준비 중’ 표시) → 시공 절차 4단계 → FAQ 아코디언 6개 → 문자 견적 양식(아파트명·시공구역·희망일 입력/선택, 기본 양식·만든 문구 원클릭 복사, `sms:010-6835-7997` 연결) → 푸터(로고·대표자·연락처·사업자등록번호 자리·영업시간·A/S 보증 기준 자리·카카오톡/네이버 톡톡 버튼 자리)
  - 투명 배경 로고 `img/logo.png`를 상단 헤더와 하단 푸터에 사용
  - 시공 사례: 현장 카드 23곳(지역 필터 **전체 23 / 서울 5 / 경기·인천 10 / 충청 6 / 강원 2** — 인천 검단은 경기·인천에 포함), 카드마다 해당 현장의 블로그 후기 글 URL 연결
  - 현장별 사진 수: PC 3열 그리드에 빈 공백이 생기지 않도록 23곳 모두 3의 배수 — **힐스테이트 동작 12장, 나머지 22곳 각 15장 (합계 342장)**
- `img/` — 실제 시공 현장 사진 **342장** + 투명 로고 `logo.png` (합계 약 35MB)
  - `hero.jpg` 검단 풍경채 어바니티 현관 바닥 / `sd-*` 서동탄역 더샵 파크시티(15장) / `hs-*` 힐스테이트 동작시그니처(12장) / `gd-*` 검단호수공원역 풍경채 어바니티(15장)
  - 블로그에서 추가한 10곳(각 15장): `dc-*` 대치동 아이파크 / `op-*` 올림픽파크포레온 / `nh-*` 회현동 남산롯데캐슬아이리스 / `pt-*` 화성 동탄역 플라쎄 더 테라스 / `hm-*` 용인 힐스테이트몬테로이 3단지 / `hn-*` 하남 감일푸르지오 마크베르 / `fs-*` 화성 반짝이 줄눈 재시공 / `ss-*` 서산 금호어울림 에듀퍼스트 / `ej-*` 세종 엘리프세종 산울마을 8단지 / `cj-*` 청주 호반써밋 브룩사이드
  - 추가한 10곳(각 15장): `hk-*` 흑석동 리버파크자이 / `gw-*` 과천 래미안슈르 / `ab-*` 안산 브리파크자이 / `sj-*` 성남 산성역 자이푸르지오 / `wl-*` 인천 검단 우미린 리버포레 / `ns-*` 논산 단독주택 / `np-*` 충남 홍성 내포 반도유보라마크에디션 / `dj-*` 대전 리더스시티 / `gn-*` 강원 강릉 자이파인베뉴 / `wj-*` 강원 원주 혁신도시 풍경채
  - 로고 `logo.png`는 원본(`청춘을 담다 COMPANY`)의 흰 배경과 연한 원형 테두리를 제거해 투명 배경으로 만든 것(97×97px)
  - 블로그 사진은 원본 게시글(https://m.blog.naver.com/sunnywp)에서 동·호수 등 개인정보가 없는 컷만 골라 최대 1000px·JPEG 품질 80으로 줄여 썼습니다. 현장 날짜는 블로그 게시일 기준입니다.

## 웹에 올릴 때

- 확인해야 할 것은 `index.html`의 전화번호 `010-6835-7997`(링크는 `tel:+821068357997`), 문자 링크 `sms:010-6835-7997?body=...`, 블로그 주소 `https://m.blog.naver.com/sunnywp` 세 가지입니다.
- 도메인 `https://cheongdamcompany.kr/` 기준으로 `robots.txt`(네이버 Yeti·구글 Googlebot 포함 수집 허용 + 사이트맵 주소)와 `sitemap.xml`(홈페이지 URL·대표 이미지)을 함께 넣어 두었습니다.
- 배포용 압축본은 `downloads/cheongdam-homepage.zip`이며, 이 폴더의 전체 내용(`index.html`, `admin.html`, `admin/index.html`, `data/content.json`, `img/`, `robots.txt`, `sitemap.xml`, `README.md`)이 들어 있습니다.
- 재석 님이 채워 주셔야 할 자리(관리자 페이지에서 입력 가능): 사업자등록번호, A/S 보증 기준, 카카오톡·네이버 톡톡 상담 링크(현재 ‘링크 준비 중’ 표시), 비용 기준표의 확정 단가(현재 ‘확정 단가 준비 중’ 표시). 관리자 페이지에서 저장하면 `data/content.json`에 반영되고, 홈페이지는 다음 방문 시 최신 값을 읽습니다.
- GitHub Pages, Netlify, Vercel 등에 이 폴더를 그대로 올리거나 기존 호스팅 FTP에 올리면 됩니다.
