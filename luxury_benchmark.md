# ZÉMIRA 럭셔리 벤치마크
## 명품 하이 주얼리 10곳 공식 홈페이지 디자인 조사 (실사이트 폰트·CSS·레이아웃 확인)

- **조사일**: 2026-12-26 (토) 20:08–20:18 KST
- **조사 방법**: 브라우저(Chrome, 뷰포트 1920×945)로 각 브랜드 공식 홈페이지에 직접 접속 → 로딩된 웹폰트(`document.fonts`)·CSS `font-family` 선언·주요 엘리먼트의 `getComputedStyle()` 값(폰트·크기·굵기·자간·행간·컬러·보더·라디우스·헤더 높이)을 그대로 읽어 기록. 전체 페이지 텍스트는 `web_fetch`로 교차 확인.
- **접속 로케일**: 한국(exit KR) 기준. 가능한 곳은 `ko-kr` 페이지에서, 그 외는 EN/US 페이지에서 측정. (Tiffany는 `tiffany.co.kr` 접속 불가로 US 사이트 측정, Tasaki는 글로벌+한국 사이트 모두 측정)
- **스크린샷 원본(경량 JPG 1280×630)**: `work/zemira-web/bench/{cartier_en,vca_en,boucheron_kr,chaumet_kr,chanel_kr,tiffany_us,bulgari_kr,messika_kr,graff_kr,tasaki_global}.jpg`
- **주의**: 측정값은 위 조사 시점의 공개 페이지 기준. 일부 스크린샷에는 쿠키·뉴스레터 모달이 포함되어 있음(VCA·Messika 등), 폰트·수치는 모달과 무관하게 페이지 본문에서 읽은 값.

---

## 0. 한눈에 보는 결론 (ZÉMIRA가 바로 가져갈 10가지)

1. **명품 하우스는 "브랜드 전용 산세리프 1종 + 세리프 1종"의 2폰트 체계다.** 까르띠에 `Brilliant Cut`(산스) + `Fancy Cut`(세리프), 반클리프 `Maison Neue` + `Janson Text`, 불가리 `Bulgari Type`, 샤넬 `abchanel-2022/abchanel-corpo`, 티파니 `Santral` + `Sterling SSM`, 타사키 `Tasaki Sans` + `Tasaki Serif`, 그라프 `OptimaNovaLTPro` + `ChronicleDisplay`. 세리프는 **제품명·에디토리얼 제목에만** 쓰고, 내비게이션·본문·버튼은 전부 얇은 산세리프다.
2. **제목은 생각보다 작다.** 데스크톱 H2가 까르띠에 22px(600, 대문자), 반클리프 16px(대문자, 자간 1.9px), 쇼메 24px(500), 불가리 36px(300), 타사키 26px(300), 그라프 21px(200, 세리프). Zemira 현재 `.h2`의 `clamp(28px, 4.1vw, 50px)`는 10곳 중 가장 큰 축이다. **크기보다 자간·행간·여백으로 고급감을 낸다.**
3. **대문자 자간은 0.04–0.12em이 표준.** 까르띠에 0.5px/12px(≈0.04em), 반클리프 1.9px/16px(≈0.12em), 쇼메 1.44px/24px(0.06em), 샤넬 0.7px/14px(0.05em), 그라프 1.5px/21px(0.07em). Zemira의 `.kicker` 0.34em, `.logo` 0.32em, `.small-caps` 0.24em은 2–5배 과하다.
4. **바탕은 흰색·아이보리다.** 10곳 중 9곳의 기본 캔버스가 `#fff`(또는 `#fafafa`)이고, 잉크는 `#1d1c1c`~`#222`·`#323232`다. 짙은 색은 **한 개의 액센트**(쇼메 로열 블루 `#040051`, 불가리 네이비 `#223a5e`, 그라프 올리브 `#847d59`+딥 그린블랙 `#151b17`, 타사키 민트 `#e3f0ea`)로만 쓴다. Zemira처럼 전 섹션을 버건디+골드 그라데이션으로 채우는 곳은 없다.
5. **골드 그라데이션 버튼·발광 그림자는 없다.** 버튼은 ① 1px 실선 + 투명 배경(까르띠에 `1px solid #fff`, radius 0, padding 9px 22px, 12px 대문자 자간 0.4px) 또는 ② 단색 반전(티파니 흰색 채움, 그라프 올리브 채움) 둘뿐이다. **라디우스는 전부 0px.**
6. **헤더는 "가운데 로고 + 좌우 미니멀 메뉴" 또는 "로고 + 얇은 상단 유틸리티 바"** 가 다수. 쇼메(72px)·타사키(80px)·불가리(64px)는 중앙 로고, 샤넬(140px)·티파니(203px)는 로고 아래 메뉴 한 줄, 그라프는 60px 헤더 위에 올리브 유틸리티 바, 까르띠에는 153px(유틸리티+로고 중앙+메뉴).
7. **히어로는 풀블리드 16:9 영상/화보 1장 + 짧은 카피 한 덩어리.** 여백에 제목을 얹거나(쇼메·까르띠에) 좌하단에 놓는(그라프) 방식. Zemira처럼 좌우 2분할(문구 1.05fr / 세로 사진 0.95fr)로 나누는 하이 주얼리 하우스는 조사한 10곳 중 없었다.
8. **한 섹션 = 한 메시지.** 히어로를 제외한 블록은 "작은 대문자 라벨 1줄 + 제목 1줄 + 설명 1–2문장 + 링크 1개"가 기본 단위다. 설명은 1–2줄(약 15–30 단어)을 넘지 않는다. Zemira의 6카드×3–4줄, 2문단×5줄 같은 밀도는 FAQ·아틀리에로 옮겨야 한다.
9. **한글은 대부분 시스템 폴백에 맡긴다 — 전용 한글 웹폰트를 쓰는 곳은 소수.** 반클리프만 명조(`Janson Text` → **Noto Serif KR** 폴백)와 산세리프(`Maison Neue` → **Noto Sans KR**)를 나눠 쓰고, 쇼메·불가리는 **Noto Sans KR**, 메시카는 **MinSans/SLEIGothic**을 로드한다. 나머지(까르띠에·부슈론·샤넬·그라프·타사키)는 Apple SD Gothic Neo/Malgun Gothic 시스템 폴백. **주의**: Zemira가 쓰는 `Hahmlet`을 쓰는 곳은 0곳.
10. **명품 하우스는 사진을 둥글게 깎지 않는다.** 카드·이미지·칩·버튼 전부 직각(0–2px). Zemira `atelier.html`의 12–14px 라운드, 999px 알약, 원형 썸네일 칩, 골드 그라데이션 CTA·도크는 이 비교에서 가장 크게 어긋나는 부분이다(4.9절).

---

## 1. 10곳 요약 대조표

| # | 브랜드 | 확인한 URL (2026-12-26) | 디스플레이 / 본문 폰트 | 한글 처리 | 헤더 높이·방식 | 히어로 | 대표 컬러 (실측) |
|---|---|---|---|---|---|---|---|
| 1 | **Cartier** | `cartier.com/en-us/home` · `cartier.com/ko-kr/home` | `Fancy Cut` (세리프) / `Brilliant Cut` (산스) + `CartierLogos`, `Sackers`, `Avant Garde` | 전용 한글 웹폰트 없음(시스템 폴백) | 153.6px, relative(유틸리티+로고 중앙+메뉴) | 1920×1080 풀블리드 영상/이미지, 약 93vh(876px) | bg `#ffffff`, ink `#1d1c1c` |
| 2 | **Van Cleef & Arpels** | `vancleefarpels.com/us/en/home.html` · `/kr/ko/home.html` | `Janson Text` (세리프) / `Maison Neue`·`Maison Neue Demi` (산스) + `EnglishEngraving` | **Noto Serif KR**(세리프) + **Noto Sans KR**(산스) 폴백 명시 | 120px, fixed, 투명→스크롤 시 전환 | 풀블리드 영상, 세리프 45/55px 카피 | bg `#ffffff`, ink `#222222`, 보조 `#666` |
| 3 | **Boucheron** | `boucheron.com/ko` (`/ko_kr/` 리다이렉트) | `Sackers Gothic Std Light` (디스플레이, 300, 소문자) / `Moderat Regular` (산스) + `Public Sans` | 전용 한글 웹폰트 없음 | 161px, sticky, 다크 위 흰색 | 풀블리드 다크 화보, h1 60/70 300 | 다크(거의 블랙), 텍스트 `#ffffff` |
| 4 | **Chaumet** | `chaumet.com/ko-kr` | `Carat` (자체 산스) + `Carat Stencil Headline/Text`, `Work Sans`, `Kunstler`(스크립트) | **Noto Sans KR** 로드 | 72px, fixed, 화이트 | 풀블리드 영상 + 중앙 하단 카피 | `#fafafa` / 딥 로열 블루 `#040051` (oklch 0.1995 0.1342 267.14), 블랙 밴드 |
| 5 | **Chanel Fine Jewelry** | `chanel.com/kr/fine-jewelry/` | `abchanel-2022`(헤드라인) / `abchanel-corpo`(본문·메뉴), `abchanel-pb-*` | 전용 한글 웹폰트 없음(Apple SD Gothic Neo, Malgun Gothic 폴백) | 140px, static, 화이트 2단(로고+메뉴) | 풀블리드 영상(사이드 블랙 레터박스), 좌측 카피 | `#ffffff`, `#1d1d1d`, 보조 `#767676` |
| 6 | **Tiffany & Co.** | `tiffany.com` (US; `/kr/`는 US로 리다이렉트, `tiffany.co.kr` 접속 불가) | `Sterling SSM` (세리프, 325 라이트) / `Santral` (Book·Light·Medium·Semibold·Bold) | US 사이트라 한글 페이지 미확인 | 203px, fixed (프로모 바 + 로고 + 메뉴) | 풀블리드 영상 + 중앙 세리프 타이틀 + 흰색 사각 버튼 | `#ffffff`, 블랙, 티파니 블루(상단 프로모 바) |
| 7 | **Bulgari** | `bulgari.com/ko-kr/` | `Bulgari Type` (300), `Bulgari_Capitalis`, `Bulgari_Hotstamping` | **Noto Sans KR** 폴백 명시 | 64px, sticky, 화이트 | 풀블리드 영상, h1/h2 36px 300 | `#ffffff`, `#f3f2f3`, 네이비 `#223a5e` |
| 8 | **Messika** | `messika.com/kr_kr/` | `Futura PT`(헤드라인·본문) + `Sackers Gothic Std`, `Kunstler`(스크립트) | **MinSans / SLEIGothic** 로드(한글) | 132px, static, 블랙 | 풀블리드 블랙 + H2 32px 500 대문자 | `#000000`, `#ffffff` |
| 9 | **Graff** | `graff.com/kr-ko/home/` | `ChronicleDisplay` (세리프, 200) / `OptimaNovaLTPro` (산스) + `MonotypeCorsiva`(스크립트) | 전용 한글 웹폰트 없음 | 60px, relative + 올리브 유틸리티 바 | 반반: 좌측 화이트 여백 카피 / 우측 모델 컷, H2 21px 200 자간 1.5px | 다크 `#151b17`, 올리브 `#847d59`, `#ffffff` |
| 10 | **Tasaki** | `tasaki-global.com` · `tasaki.co.kr` | `Tasaki Serif` / `Tasaki Sans` (300) + `Gill Sans`, `carrinady`(스크립트) | 전용 한글 웹폰트 없음(Apple SD Gothic Neo / Malgun Gothic / Gulim) | 80px, fixed, 화이트, 중앙 로고 | 풀블리드 영상(카피 오버레이 없음) | `#ffffff`, ink `#323232`, 민트 `#e3f0ea`, `#f7f7f7` |

---

## 2. 브랜드별 상세 (실측값)

> 모든 수치는 1920×945 데스크톱 뷰포트에서 `getComputedStyle()`로 읽은 값. "로드된 폰트"는 `document.fonts` 기준.

### 2.1 Cartier (까르띠에) — `cartier.com/en-us/home` / `cartier.com/ko-kr/home`

- 스크린샷: `bench/cartier_en.jpg`
- **폰트**: 로드 `Brilliant Cut`(300/400/600/700), `Fancy Cut`(300/400), `Brilliant Cut Pro`, `Fancy Cut Pro`, `CartierLogos`, `Sackers`, `Avant Garde`, `Script-412`, `Celeste`, `Amiri`
  - 본문: `"Brilliant Cut", Almarai, Helvetica, Arial, sans-serif`
  - 세리프: `"Fancy Cut", Almarai, Times, serif`
  - 로고는 워드마크 전용 폰트/이미지(`CartierLogos`)
- **타입 스케일(실측)**

| 요소 | 폰트 | 크기/행간 | 굵기 | 자간 | 변형 |
|---|---|---|---|---|---|
| 본문 | Brilliant Cut | 16 / 24px | 400 | 0.5px | none |
| 유틸리티·메뉴 | Brilliant Cut | 12 / 18px | 400 | 0.5px(≈0.04em) | uppercase |
| 히어로 H2 | Brilliant Cut | 22 / 33px | 600 | 0.4px | uppercase |
| h1(화면 밖) | Brilliant Cut | 32 / 48px | 700 | 0.5px | — |
| 버튼 | Brilliant Cut | 12px | — | 0.4px | uppercase |
| 서술형 카피 | Fancy Cut | 16 / 24px | 400 | 0.5px | none |

- **버튼**: `border: 1px solid #fff`, **border-radius 0px**, `padding: 9px 22.2px`, 12px 대문자. 그림자·그라데이션 없음.
- **헤더**: `position: relative`, 총 153.6px — 맨 위 유틸리티(국가/컨택센터/서비스, 12px 대문자) → 가운데 로고 → 메뉴. 좌우 여백 넓음.
- **히어로/섹션**: 풀블리드 1920×1080 이미지·영상(컨테이너 876px ≈ 93vh) 5슬라이드 → 111px 스트립 → 2단 에디토리얼(909×1069px 타일 2장) → 서비스/부티크 예약 카드.
- **컬러**: 순백 `#ffffff` 캔버스 + `#1d1c1c` 잉크. 컬러는 사진이 담당.
- **시사점**: 대문자 자간 0.04em의 담백함, 정사각 1px 화이트 보더 버튼, 유틸리티-로고-메뉴의 3층 헤더.

### 2.2 Van Cleef & Arpels (반클리프 아펠) — `vancleefarpels.com/us/en/home.html` / `/kr/ko/home.html`

- 스크린샷: `bench/vca_en.jpg`
- **폰트**: `Maison Neue`(Book/Demi), `Janson Text`(세리프), `EnglishEngraving`, `JansonEngraving`
  - 본문/메뉴: `"Maison Neue", "Helvetica Neue", Helvetica, Arial, sans-serif`
  - 제품명·에디토리얼: `"Janson Text", Times, "Times New Roman", serif`
  - **KR 페이지 폴백(실측)**: `"Maison Neue", "Noto Sans", "Noto Sans KR", "Apple SD Gothic Neo", "Malgun Gothic", sans-serif` / `"Janson Text", "Noto Serif", "Noto Serif KR", "Apple Myungjo", serif`
- **타입 스케일(실측)**

| 요소 | 폰트 | 크기/행간 | 굵기 | 자간 |
|---|---|---|---|---|
| 본문 | Maison Neue | 16px | 400 | normal |
| 카테고리 H2 | Maison Neue | 16 / 24px | 400 | **1.9px(≈0.12em)**, uppercase |
| 패널 메뉴 | Maison Neue | 18 / 27.7px | 400 | 2px, uppercase |
| 보조 링크 | Maison Neue | 13 / 19.5px | 400 | 1.43px, uppercase, `#666` |
| 제품명 H3 | Janson Text | 18 / 25px | 400 | normal |
| 히어로 카피(KR) | Janson Text→Noto Serif KR | 45 / 55px | 400 | normal |
| 안내 문구(KR) | Maison Neue→Noto Sans KR | 13 / 15px | 400 | 1.5px, uppercase |

- **버튼**: `1px solid #222`, radius **0px**, padding 10px, 13px 대문자.
- **헤더**: fixed, **120px**, 투명하다 스크롤 시 솔리드. 메뉴는 풀스크린 패널(큰 대문자 18px).
- **히어로/섹션**: 풀블리드 영상 → "A symphony of precious stones" → 제품 캐러셀(세리프 제품명+가격) → 스토리 블록 → "Paris, Tokyo, New York…" → 카테고리 목록(necklaces/bracelets/earrings/rings/watches/clips) → Newsroom(날짜+한 줄 제목) → 무료배송/어드바이저 3열.
- **컬러**: `#ffffff`, `#222222`, `#666666`, 이미지 위 흰색 `#e6e6e6`~`#fff`.
- **시사점**: 10곳 중 **한글 폰트 페어링이 가장 명확**(명조=Noto Serif KR, 산스=Noto Sans KR). 제품명만 세리프, 나머지 전부 가는 산세리프.

### 2.3 Boucheron (부쉐론) — `boucheron.com/ko`

- 스크린샷: `bench/boucheron_kr.jpg`
- **폰트**: `Sackers Gothic Std Light`, `Moderat Regular`, `Public Sans`
  - 디스플레이: `"Sackers Gothic Std Light", "Helvetica Neue", Helvetica, Arial, sans-serif` — **소문자(lowercase), 300**
  - 본문: `"Moderat Regular", "Helvetica Neue", Helvetica, Arial, sans-serif`
- **타입 스케일(실측)**: h1 **60/70px 300 lowercase**, h2 28/25px 300, h3 20px 300, 본문 15/25px 400, 헤더 메뉴 16/24px.
- **버튼/링크**: 텍스트 링크 "자세히 보기" 15px, 밑줄 없음(호버 시), 보더 0. 헤더 우측 아이콘(검색·계정·위시·장바구니) 16px.
- **헤더**: sticky, **161px**, 다크 배경 위 흰 텍스트(상단 한 줄 + 로고 + 메뉴).
- **히어로/섹션**: 다크(거의 블랙) 풀블리드 화보, 영문 제목 소문자 타이포("Winter in Paris"), 하단 슬라이드 도트. "콰트로 홀리데이를 위한 컬렉션" 등 1문장+1링크 블록 반복.
- **컬러**: 블랙 캔버스 + `#ffffff` 텍스트. 한글 전용 웹폰트 없음(시스템 폴백).
- **시사점**: **소문자 디스플레이**와 300 굵기, 이름을 소문자로 쓰는 자신감. 다크 캔버스는 Zemira와 가깝지만, 부쉐론은 색을 쓰지 않고 사진·타이포만으로 승부한다.

### 2.4 Chaumet (쇼메) — `chaumet.com/ko-kr`

- 스크린샷: `bench/chaumet_kr.jpg`
- **폰트**: `Carat`(자체 산스), `Carat Stencil Headline`, `Carat Stencil Text`, `Work Sans`, `Noto Sans KR`(+JP/SC/TC), `Readex Pro`, `Kunstler`(스크립트)
  - 본문: `Carat, "Noto Sans KR", serif` (실측, 16/24)
- **타입 스케일(실측)**

| 요소 | 크기/행간 | 굵기 | 자간 | 변형 |
|---|---|---|---|---|
| 본문 | 16 / 24px | 400 | normal | none |
| H2 (히어로/컬렉션) | 24 / 28.8px | 500 | **1.44px(0.06em)** | uppercase |
| H3 (작은 제목) | 14 / 17px | 400 | 0.84px | uppercase |
| 메뉴/링크 | 14–16px | 400 | normal | — |
| 헤더 버튼 | 16 / 24px | 400 | normal | — |

- **헤더**: fixed, **72px**, 화이트, **중앙 로고 + 좌측 메뉴 + 우측 검색/계정**(가장 미니멀).
- **히어로/섹션**: 풀블리드 영상, **중앙 하단**에 제목·짧은 카피·버튼. 다음 블록은 밝은 사진 타일 + 딥 블루 타이틀 반복.
- **컬러(실측)**: `#fafafa`(헤더), **딥 로열 블루 `#040051`**(oklch(0.1995 0.1342 267.14) — 메뉴/타이틀 잉크), 블랙 밴드, 화이트 텍스트.
- **시사점**: **화이트 헤더 72px + 중앙 로고 + 단일 딥 블루 액센트** — "18세기 황실" 무드에 가장 가까운 절제. 제목 자간 0.06em.

### 2.5 Chanel Fine Jewelry (샤넬 화인 주얼리) — `chanel.com/kr/fine-jewelry/`

- 스크린샷: `bench/chanel_kr.jpg`
- **폰트**: `abchanel-2022`(헤드라인), `abchanel-corpo`(본문·메뉴), `abchanel-pb-l/s/m`, `futura-pt`, `open-sans`
  - KR 폴백(실측): `abchanel-2022, arial-adjusted-abchanel-2022, "Apple SD Gothic Neo", "Malgun Gothic", sans-serif`
- **타입 스케일(실측)**: H2 **30/42px 700 자간 0.5px uppercase**(섹션 타이틀), 25/32px 700 자간 1.5px, H3 16/20px 700 자간 1px uppercase, 메뉴 14/21px 700 자간 0.7px uppercase, 제품 메타 12/18px 400 `#767676`, 본문 16/24.
- **헤더**: static, **140px** 화이트 — 맨 위 로고(중앙) + 그 아래 메뉴 한 줄(전부 대문자 14px 700) + 아이콘.
- **히어로/섹션**: 풀블리드 영상(좌우 블랙 레터박스), 좌측 1/3에 타이틀·짧은 카피. "하이라이트" 2-up 캠페인 타일, 제품 4열(밝은 배경 위 제품컷+제품명+가격).
- **컬러**: `#ffffff`, `#000000`/`#1d1d1d`, 라이트 그레이 `#f9f9f9`, 보조 `#767676`.
- **시사점**: 10곳 중 유일하게 **700 굵기**를 쓰지만, 그건 샤넬 로고체(abchanel)의 정체성. Zemira가 굳이 따라할 필요는 없는 예외. 대신 **"로고 아래 메뉴 한 줄"** 구조와 제품 4열 배치는 참고할 만하다.

### 2.6 Tiffany & Co. (티파니앤코) — `tiffany.com` (US)

- 스크린샷: `bench/tiffany_us.jpg`
- **폰트**: `Santral`(Book, Light, Medium, Semibold, Bold), `Sterling SSM`(세리프: Italic, Light Italic, Bold 포함), `Santral Book/Light/Medium/Semibold/Bold`
- **타입 스케일(실측)**: 본문 `Santral Book` **16/24px 자간 −0.32px**(타이트), 메뉴 `Santral Medium` 12/16px 자간 −0.26px uppercase, H3 `Sterling SSM` **20/28px, weight 325, 자간 −0.4px**, 상단 안내문 H1 11/16px 자간 0.88px uppercase.
- **버튼**: 사각 흰색 채움 "SHOP NOW"(radius 0, 그림자 없음).
- **헤더**: fixed, **203px** — 최상단 티파니 블루 프로모 바 + 중앙 세리프 로고 + 얇은 영문 메뉴 행.
- **히어로/섹션**: 풀블리드 영상, 중앙에 세리프 타이틀, 하단 흰색 사각 버튼. 캠페인 → 카테고리 타일 → 에디토리얼 → 뉴스레터.
- **컬러**: 화이트 + 블랙 + **티파니 블루**(프로모 바).
- **시사점**: **세리프 325 라이트**(Sterling SSM)라는 "얇음"의 기준, 그리고 유일하게 자간을 음수(−0.3px)로 조이는 현대적 감각. 상단 컬러 바(프로모)로 브랜드 컬러를 1줄만 노출하는 방식.

### 2.7 Bulgari (불가리) — `bulgari.com/ko-kr/`

- 스크린샷: `bench/bulgari_kr.jpg`
- **폰트**: `Bulgari Type`(300), `Bulgari_Capitalis`, `Bulgari_Hotstamping`, `Noto Sans KR`
  - 본문: `"Bulgari Type", "Noto Sans JP", "Noto Sans KR", "Noto Sans SC", system-ui, sans-serif`
- **타입 스케일(실측)**: 본문 **16/20px weight 300**, H1 **36/43.9px 300**, H2 36px 300, H3 24/31.9px 300, 메뉴 16/18px 400, 제품명 H2 16/19.5px 400.
- **헤더**: sticky, **64px**, 화이트, 중앙 로고(BVLGARI) + 좌측 메뉴 아이콘 + 우측 검색/계정. 상단 프로모 바 네이비.
- **히어로/섹션**: 풀블리드 영상에 36px 300 타이틀, 밝은 회색 `#f3f2f3` 타일과 딥 네이비 `#223a5e` 배너 교차. 제품 캐러셀, 카테고리 타일.
- **컬러(실측)**: `rgb(243,242,243)` `#f3f2f3`, `rgb(34,58,94)` `#223a5e`, `#ffffff`.
- **시사점**: **전부 300 굵기**로 통일한 "가장 얇은" 하우스. 헤더 64px로 최소. 한글은 Noto Sans KR 폴백.

### 2.8 Messika (메시카) — `messika.com/kr_kr/`

- 스크린샷: `bench/messika_kr.jpg`
- **폰트**: `Futura PT`(헤드라인 500·본문 400), `Sackers Gothic Std`, `Kunstler`(스크립트), `NotoSerifJP/NotoSansJP/NotoSerifSC/NotoSansSC`(다국어), **`MinSans`, `SLEIGothic`**(한글)
  - CSS 변수(실측): `--font-heading: "Futura PT"`, `--font-english: "Kunstler"`, `--font-sackers-gothic-std: "Sackers Gothic Std"`
- **타입 스케일(실측)**: H2 **32/32px 500 uppercase**, 카테고리 타일 링크 padding `40px 24px`(4열: 브레이슬릿/네크리스/링/이어링), 본문 16/24px Futura PT, 가격 `₩8,390,000`.
- **헤더**: static, **132px**, 블랙 배경 + 흰 텍스트, 상단 공지 1줄 + 로고 + 아이콘.
- **히어로/섹션**: 블랙 풀블리드 → 4열 카테고리 → "홀리데이 셀렉션" 제품 캐러셀(컬러 스와치 링크: 화이트/옐로우/핑크 골드) → 기프트 가이드 → 기프트 아이디어 → 캠페인 푸시 → 푸터(7개 SNS 아이콘 + 국가/언어 셀렉트).
- **컬러(실측)**: `#000000`, `#ffffff`, 오버레이 `rgba(0,0,0,.6)`.
- **시사점**: **Futura PT + Sackers Gothic**의 조합(지오메트릭 산스+고딕 디스플레이)과 **4열 카테고리 타일**(padding 40 24)은 캐러셀 대신 쓸 수 있는 패턴. 한글 전용 폰트(MinSans)를 로드한 유일한 케이스.

### 2.9 Graff (그라프) — `graff.com/kr-ko/home/`

- 스크린샷: `bench/graff_kr.jpg`
- **폰트**: `ChronicleDisplay`(세리프), `OptimaNovaLTPro`(산스), `MonotypeCorsiva`(스크립트)
  - 본문: `OptimaNovaLTPro, sans-serif` 15/24px 400
  - 헤드라인: `ChronicleDisplay, sans-serif` 21/26px **weight 200**, 자간 1.5px
- **타입 스케일(실측)**: H2 21/26px 200 자간 1.5px(≈0.07em), 본문 15/24px, 유틸리티·네비 12px, 링크 "이야기를 만나보세요" 12px 자간 1.5px uppercase + `+`.
- **버튼**: 단색 **올리브/브론즈 채움 사각 버튼** `#847d59` 계열, radius 0, 흰 글씨("자세히 보기"). 보조는 밑줄 링크("이야기를 만나보세요 +").
- **헤더**: **60px** 화이트 + 맨 위 올리브 유틸리티 바(매장 찾기/고객 서비스/방문 예약/전화). 로고는 좌측, 메뉴 7개가 균등 배치, 우측 아이콘 4개.
- **히어로/섹션**: **좌측 화이트 여백 + 우측 모델 컷** 반반 구도. 타이틀 "소원이 이루어지는 가장 찬란한 순간"(2줄), 1문장, 버튼, 밑줄 링크. 아래로 캠페인 슬라이드 → 제품 캐러셀(8개) → 하이주얼리/다이아몬드/인게이지먼트 3타일 → 하우스/부티크 예약/전시 → 뉴스레터 폼이 있는 푸터.
- **컬러(실측)**: `rgb(21,27,23)` `#151b17`(딥 그린블랙), `rgb(132,125,89)` `#847d59`(올리브), `#ffffff`, `rgba(255,255,255,.8)`.
- **시사점**: **200 굵기 세리프 + 올리브 단색 버튼 + 좌우 반반 화이트 히어로.** "미니멀한 사치"의 교과서. 한글 폰트는 시스템 폴백.

### 2.10 Tasaki (타사키) — `tasaki-global.com` / `tasaki.co.kr`

- 스크린샷: `bench/tasaki_global.jpg`
- **폰트**: `Tasaki Sans`(300), `Tasaki Serif`, `Gill Sans`(`gillsans`), `carrinady`(스크립트), `Open Sans`
  - 본문·헤드라인 모두 `"Tasaki Sans", sans-serif` — H1 40/44px 300, H2 26/28.6px 300, 본문 14/20px 400
  - KR 폴백(실측): `"Tasaki Sans", "Apple SD Gothic Neo", "Malgun Gothic", Gulim, sans-serif` — 한글 H2 26/28.6px 300 유지
- **헤더**: fixed, **80px**, 화이트, **중앙 TASAKI 세리프 워드마크** + 좌측 3아이콘(메뉴·검색·스토어) + 우측 3아이콘.
- **히어로/섹션**: 풀블리드 영상(오버레이 카피 없음, 도트 인디케이터만) → "balance / TASAKI BRIDAL / chants" 3개 에디토리얼(제목 1단어+1문장+Discover) → 제품 탭 캐러셀(1·2·3 탭) → Featured Pieces 8개 → Brand Story → Pearl Necklaces → 시그니처 컬렉션 4타일 → READY TO OPEN → M/G TASAKI → GIFTS → 카테고리 5타일 → News 3건 → 푸터.
- **컬러(실측)**: `#ffffff`, ink `rgb(50,50,50)` `#323232`, 민트 `rgb(227,240,234)` `#e3f0ea`, `#f7f7f7`.
- **시사점**: **300 굵기 산세리프 하나로 전체를 통일**(세리프는 로고만). 민트빛 파스텔을 유일한 컬러 액센트로. 섹션마다 "한 단어 컬렉션명 + 한 문장"의 반복.

---

## 3. 가로 비교

### 3.1 타이포그래피

**A. 폰트 역할 분담 (실측)**

| 브랜드 | 디스플레이/헤드라인 | UI·메뉴·본문 | 스크립트·장식 | 한글 |
|---|---|---|---|---|
| Cartier | Fancy Cut (세리프) | Brilliant Cut | Script-412, Sackers, Celeste | 시스템 폴백 |
| Van Cleef | Janson Text (세리프) | Maison Neue | JansonEngraving | **Noto Serif KR / Noto Sans KR** |
| Boucheron | Sackers Gothic Std Light | Moderat | — | 시스템 폴백 |
| Chaumet | Carat (산스) + Carat Stencil Headline | Carat / Work Sans | Kunstler | **Noto Sans KR** |
| Chanel | abchanel-2022 | abchanel-corpo | — | 시스템 폴백 |
| Tiffany | Sterling SSM (세리프) | Santral | — | (US 사이트) |
| Bulgari | Bulgari Type | Bulgari Type | Bulgari_Capitalis | **Noto Sans KR** |
| Messika | Futura PT / Sackers Gothic Std | Futura PT | Kunstler | **MinSans, SLEIGothic** |
| Graff | ChronicleDisplay (세리프, 200) | OptimaNovaLTPro | MonotypeCorsiva | 시스템 폴백 |
| Tasaki | Tasaki Serif(로고) / Tasaki Sans(제목) | Tasaki Sans | carrinady | 시스템 폴백 |

→ **ZÉMIRA 권장 역할 분담**: 영문 세리프 헤드라인 = `Bodoni Moda`(Fancy Cut·Sterling SSM·ChronicleDisplay·Tasaki Serif 계열), 한글 헤드라인 = `Noto Serif KR` 300–400(Janson Text→Noto Serif KR과 동일), UI·본문·메뉴 = `Pretendard Variable` 300–500(Maison Neue·Brilliant Cut·Santral·Tasaki Sans 계열), 이탤릭 포인트 = `Cormorant Garamond` italic(현행 유지). 현재 `--kr: "Hahmlet"`은 10곳 중 사용처 0곳 → 헤드라인에서 빼고, 인용구(`.her-quote`) 같은 1곳의 장식으로만 남기거나 폐기.

**B. 크기·굵기·자간 (실측 범위)**

| 항목 | 10곳 실측 | Zemira 현재 | 제안 |
|---|---|---|---|
| 본문 크기/행간 | 14–16px / 1.25–1.67 (대개 16/24=1.5) | 15–17px / 1.9 | 15.5–16px / 1.65–1.75 |
| 히어로 H1 | 40–60px, 300–400 (Boucheron 60, VCA 45, Tasaki 40, Bulgari 36) | clamp(31px, 3.55vw, 52px) 300 | 데스크톱 40–48px, 300–400 |
| 섹션 H2 | 16–36px, 200–500 (최빈 24–32px) | clamp(28px, 4.1vw, 50px) 400 | clamp(26px, 2.8vw, 40px) 300–400 |
| 대문자 라벨 자간 | 0.04–0.12em | kicker .34em / small-caps .24em / logo .32em | 라벨 .10–.14em, 로고 .18–.22em |
| 대문자 라벨 크기/굵기 | 11–14px, 400–600 (산스) | 11.5px Bodoni 400 | 11–12px Pretendard 500 |
| 메뉴 | 12–16px, 대문자(EN) 또는 그대로(KR) | 14px Cormorant .18em 대문자 | 12.5–13px Pretendard .08em 대문자(EN) |
| 세리프 제품명 | 18–20px, 325–400 | 17–22px Hahmlet 400–500 | 17–19px Noto Serif KR 400 / Bodoni 400 |
| 굵기 분포 | 200–400 기본, 500–600 라벨, 700 예외(Chanel) | 400 기본, 650–700 다수(b, btn) | 본문 bold는 500–600으로 낮춤 |

**C. 한글 처리 (실측)**

| 방식 | 브랜드 | 내용 |
|---|---|---|
| 명조+산스 이원 폴백 | Van Cleef & Arpels | 세리프 계열 → `Noto Serif KR`, 산스 계열 → `Noto Sans KR` |
| 산스 폴백 명시 | Chaumet, Bulgari | `Noto Sans KR` |
| 한글 전용 웹폰트 로드 | Messika | `MinSans`, `SLEIGothic` |
| 시스템 폴백 | Cartier, Boucheron, Chanel, Graff, Tasaki | `Apple SD Gothic Neo` / `Malgun Gothic` |

→ 한글을 **명조(Noto Serif KR)로 제목, 산스(Pretendard)로 UI** 두는 반클리프 방식이 "18세기 황실 + 주얼리 하우스"에 가장 맞고, 국내 사용자(안드로이드·iOS 혼재)에게도 안정적이다. 한글 제목에 자간 −0.02em은 반클리프·불가리는 쓰지 않지만(0에 가깝게), 한국어 가독에는 −0.01em 정도까지 무해.

### 3.2 컬러 & 여백

| 브랜드 | 기본 캔버스 | 잉크 | 액센트 | 다크 사용 |
|---|---|---|---|---|
| Cartier | `#ffffff` | `#1d1c1c` | 사진 | 없음(영상 위 흰 글씨만) |
| Van Cleef | `#ffffff` | `#222222` | 사진 | 없음 |
| Boucheron | 블랙 | `#ffffff` | 사진 | 홈 전체 |
| Chaumet | `#fafafa` | `#040051` 딥 로열 블루 | 블랙 밴드 | 부분 |
| Chanel | `#ffffff` | `#1d1d1d` | — | 영상 레터박스 |
| Tiffany | `#ffffff` | `#000000` | 티파니 블루(프로모 바) | — |
| Bulgari | `#ffffff` / `#f3f2f3` | `#000000` | `#223a5e` 네이비 | 네이비 배너 1줄 |
| Messika | `#000000`/`#ffffff` | 반전 | — | 히어로 |
| Graff | `#ffffff` | `#000000` | `#847d59` 올리브 | `#151b17` 딥 그린블랙 블록 |
| Tasaki | `#ffffff` | `#323232` | `#e3f0ea` 민트 / `#f7f7f7` | 영상만 |

**공통 원칙**
1. **바탕 80% 이상이 흰색·아이보리.** 컬러는 사진과 1개의 딥 액센트(네이비·로열블루·올리브·민트)에만.
2. 잉크는 순흑이 아니라 `#1d1c1c`~`#323232`의 소프트 블랙.
3. **골드 그라데이션·발광 효과 0곳.** 금색 계열은 그라프의 올리브(`#847d59`)처럼 **무광 단색**으로만.
4. 여백: 콘텐츠 최대폭은 대략 1200–1440px, 좌우 패딩 큼. 섹션 간 리듬은 풀블리드 이미지 ↔ 흰 여백 블록 교차.

**ZÉMIRA 현재와의 차이**
- 현재: `--espresso #12080a`·`--wine #2a0a12`·`--burgundy #5a1424` 위에 `--gold #c9a66b → #e6cfa2 → #f7e9cd` 그라데이션과 radial-gradient 5~6겹, `body::before` 노이즈 오버레이(5%), 금색 글로우 box-shadow. `.paper` 섹션만 아이보리.
- 제안: **캔버스는 아이보리/화이트(`#fbfaf7`·`#f5f1e8`)로 뒤집고**, 짙은 와인(`#2a0a12`~`#3a0d1a`)은 **히어로 + 에디토리얼 1개 블록 + 푸터 + 아틀리에 스테이지**에만. 골드는 `--gold:#9a7b46` 하나로 줄여 **1px 헤어라인·작은 대문자·번호**에만 사용. 그라데이션·글로우·노이즈 제거.

### 3.3 레이아웃 & 컴포넌트

| 패턴 | 실측 사례 | Zemira 현재 | 제안 |
|---|---|---|---|
| **헤더** | 중앙 로고 + 좌우 아이콘(Chaumet 72, Bulgari 64, Tasaki 80) / 로고 아래 메뉴 한 줄(Chanel 140, Tiffany 203) / 유틸리티 바 + 로고 + 메뉴(Graff, Cartier 153) | 70px, 로고 좌측 + 메뉴 우측 + CTA 버튼 + 그라데이션 배경 | 중앙 로고(좌: Heritage·Craft·Lookbook / 우: Signature·Atelier·검색), 높이 88px, 히어로 위 투명(흰 글씨) → 스크롤 시 아이보리 배경 + 잉크 글씨 + 1px 하단 헤어라인. CTA 버튼은 헤더에서 빼고 텍스트 링크로 |
| **히어로** | 풀블리드 16:9 영상/화보 + 카피 1덩어리(Chaumet 중앙 하단, Cartier/VCA 좌하단, Graff 좌측 흰 여백) | 좌우 2분할 그리드(1.05fr/0.95fr), 세로 사진(864×1152) 우측, 카피 좌측 | 풀블리드 16:9 (모바일 4:5) 1장. 하단 중앙 또는 좌하단에 kicker 1줄 + H1 2줄 + 1문장 + 버튼 1개. 하단 얇은 스트립에 메타(소재·제작·가격) |
| **버튼** | 1px 실선 + 투명(까르띠에) / 단색 채움(티파니 화이트, 그라프 올리브). radius 0. 12–14px 대문자. padding 9px 22px | `.btn-gold` 3색 금 그라데이션 + box-shadow + radius 2px + 700 + min-height 54px | 2종만: `.btn-line`(1px 실선, 투명, 46px, 12.5px, 500, 자간 .1em) / `.btn-solid`(잉크 채움). radius 0, 그림자 0 |
| **링크** | 밑줄 텍스트 링크 + 화살표/플러스("이야기를 만나보세요 +", "Discover →", "자세히 보기") | 없음(버튼만) | 섹션마다 "자세히 보기 →" 밑줄 링크 1개 |
| **제품/카드** | 그림자·둥근 모서리 없음. 흰 배경 위 제품컷, 제품명 세리프 18–20px, 가격 작게. 4열 그리드/캐러셀 | `.base-card` 그라데이션 배경+radius 2px, `.craft-card` 보더 그리드(양호) | 카드 배경 단색(아이보리) + 1px 헤어라인, radius 0, 사진 4:5, 이름 세리프, 가격 Bodoni tabular |
| **에디토리얼** | 2단 비대칭(이미지 60/문구 40), 또는 풀블리드+중앙 카피 | `.her-grid` 1.06/.94, `.lb-grid` 12열 모자이크 | 유지하되 문구량 절반으로. 이미지 비율 16:10~4:5 |
| **카테고리 타일** | 4열(메시카 padding 40 24), 5열(타사키), 3열(그라프) | 3열 `.arch-grid` | 4열 타일(이미지 위 중앙 대문자 라벨) |
| **뉴스/저널** | 날짜 + 한 줄 제목 + "See more →"(VCA Newsroom, Tasaki News) | 없음 | "Maison Journal" 3건 선택 추가 |
| **푸터** | 뉴스레터 인풋(밑줄형) + 3–4열 링크(10.5–12px 대문자 헤딩) + 법적 고지 11–12px + SNS 아이콘 | 3열(브랜드/2열 링크) + legal, 다크 | 유지하되 링크 헤딩 자간 .12em, 뉴스레터 인풋 밑줄형 추가 |

### 3.4 섹션당 텍스트 양 (실측 관찰)

- **히어로**: 제목 2–6 단어 + 1문장(≤15단어) + CTA 1개 (+선택 eyebrow 1줄). 10곳 모두 이 틀을 넘지 않음.
- **에디토리얼 블록**(Tasaki "balance", Graff "탁월함으로 이어온 유산", VCA "A symphony of precious stones"): 제목 1줄 + 1문장 + 링크 1개.
- **컬렉션/제품 캐러셀**: 제품명 + 가격(또는 컬러 스와치)만. 설명 문단 없음.
- **서비스/뉴스**: 항목당 1줄 제목 + 1줄 부제.
- **한 섹션 = 화면 1개 높이**에 담기는 텍스트 총량이 국문 기준 대략 3–6줄(제목 포함) 수준. Zemira 현재(예: Heritage 2문단 약 340자 + 인용 2줄 + 사실 3개 각 2–3줄 / Craft 6카드 각 3–4줄 / Signature 11항목 + 탄생석 12개)은 2–4배 밀도가 높음.

---

## 4. ZÉMIRA 적용 제안 (`work/zemira-web/index.html`, `atelier.html`)

### 4.1 현재 구현 진단 — 한 장 요약

| 항목 | 현재 (파일·라인) | 벤치마크 기준 | 개편 방향 |
|---|---|---|---|
| 폰트 | `index.html:46–49` — `--serif: Bodoni Moda, Cormorant Garamond, Hahmlet` / `--kr: Hahmlet` / `--sans: Pretendard Variable` | 2폰트 체계(세리프+산스), 한글은 Noto Serif KR / Noto Sans KR / 전용(소수) | `--display: "Bodoni Moda"` / `--kr-display: "Noto Serif KR"` (Hahmlet 제거, 인용 1곳만) / `--sans: "Pretendard Variable"` |
| 자간 | kicker `.34em`(136), logo `.32em`(82), small-caps `.24em`(142), nav `.18em`(85) | 라벨 .04–.12em, 로고 .18–.22em | kicker `.12em`, logo `.2em`, nav `.08em`, small-caps `.14em` |
| 제목 크기 | `.h2` clamp(28, 4.1vw, 50px) 400 (139), `.hero h1` clamp(31, 3.55vw, 52px) 300 (175) | H2 16–36px(최빈 24–32), H1 36–60px | `.h2` clamp(26, 2.8vw, 40px) 300–400, `.hero h1` clamp(30, 3.2vw, 46px) 300, 행간 1.4 |
| 컬러 | `index.html:26–45` — 다크 에스프레소/와인 + 골드 3단 그라데이션 + radial 5~6겹 + 노이즈(57) | 흰/아이보리 캔버스 + 소프트 블랙 잉크 + 딥 액센트 1개 | 아이보리 캔버스로 반전, 와인은 히어로·1개 블록·푸터·아틀리에만, 골드 `#9a7b46` 헤어라인 전용, 그라데이션·글로우·노이즈 제거 |
| 버튼 | `.btn` 54px·700·radius 2px(118), `.btn-gold` 금 그라데이션+box-shadow(122) | 1px 실선 또는 단색 반전, radius 0, 46–48px, 12–14px, 400–500 | `.btn-solid` / `.btn-line` 2종, 라디우스 0, 그림자 0 |
| 헤더 | 70px, 로고 좌측·메뉴 우측·CTA 버튼·그라데이션(78–94) | 중앙 로고 + 좌우 메뉴(72–120px), 얇은 유틸리티 바로 대체 | 중앙 로고 3분할 헤더 88px, CTA 버튼 제거 |
| 히어로 | 좌우 2분할 + 세로 사진(156–170) | 풀블리드 16:9 1장 + 카피 1덩어리 | 풀블리드 + 하단 중앙/좌하단 카피, 메타는 하단 스트립 |
| 텍스트 밀도 | Heritage 2문단~340자, Craft 6카드 각 3–4줄 등 | 섹션당 3–6줄 | 문단 절반, 상세는 FAQ/아틀리에로 이동 |
| 아틀리에 | radius 12–14px 다수, 999px 알약, 금 그라데이션 CTA(304–307), 도크(256) | 전부 직각(0–2px) | 라디우스 0, 단색 잉크 CTA |

### 4.2 폰트 시스템

**로딩(교체)** — `index.html:17`·`atelier.html:12`의 Google Fonts 링크에서 `Hahmlet`을 빼고 `Noto Serif KR`을 넣는다.

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,opsz,wght@0,6..96,400..600;1,6..96,400..600&family=Cormorant+Garamond:ital,wght@0,400..500;1,400..500&family=Noto+Serif+KR:wght@300;400;500&display=swap">
<!-- Pretendard Variable 링크는 유지 -->
```

**토큰**

```css
:root{
  --display: "Bodoni Moda", "Noto Serif KR", serif;      /* 영문 세리프 헤드라인 */
  --kr-display: "Noto Serif KR", serif;                   /* 한글 명조 헤드라인 */
  --display-it: "Cormorant Garamond", "Noto Serif KR", serif; /* 이탤릭 포인트 */
  --sans: "Pretendard Variable", "Pretendard", "Noto Sans KR", -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", sans-serif;
  /* Hahmlet은 .her-quote 인용구 1곳에만 남기거나 제거 */
}
```

**역할별 지정 (셀렉터별 교체안)**

| 셀렉터(현재 줄) | 현재 | 교체 |
|---|---|---|
| `body` (55) | Pretendard 16/1.7 `letter-spacing:-.005em` | Pretendard 16/1.68, `letter-spacing:0`, `font-weight:400` |
| `.logo` (82) | Bodoni Moda 24px 600 `.32em` | Bodoni Moda 22px 500 `.2em` |
| `.nav a` (85) | Cormorant Garamond 14px `.18em` | Pretendard 12.5px 500 `.08em` uppercase (KR 메뉴는 uppercase 무시) |
| `.kicker` (136) | Bodoni Moda 11.5px `.34em` | Pretendard 11px 500 `.14em` uppercase |
| `.small-caps` (142) | Cormorant 13px `.24em` | Pretendard 11.5px 500 `.14em` |
| `.h2` (139) | Hahmlet 400 clamp(28,4.1vw,50) lh1.32 ls−.02em | `var(--kr-display)` 300, clamp(26px,2.8vw,40px), lh 1.42, ls −.01em; `.h2 em`는 `var(--display-it)` italic 400 |
| `.h2` 영문 전용(선택) | — | `.h2.en{font-family:var(--display);letter-spacing:.01em;font-weight:400}` |
| `.hero h1` (175) | Hahmlet 300 clamp(31,3.55vw,52) lh1.28 | `var(--kr-display)` 300 clamp(30px,3.2vw,46px) lh1.42 ls−.01em; `.hero h1 .em`는 `var(--display-it)` italic |
| `.lead` (141) | clamp(15,1.35vw,17) lh1.9 | 15.5–16px lh1.7, `max-width:46ch`, color `var(--ink-2)`(밝은 섹션)/`#ded5c8`(다크 섹션) |
| `.her-copy p` (199) | clamp(15,1.3vw,16.5) lh1.95 | 15.5px lh1.75, 문단 1개로 축약 |
| `.her-fact h3` / `.craft-card h3` / `.base-card h3` | Hahmlet 500 17–27px | `var(--kr-display)` 400 17–22px (또는 영문명만 Bodoni) |
| `.craft-card .en` | Cormorant italic 15px | `var(--display-it)` italic 15px (유지) |
| `.her-quote p` | Hahmlet 300 18–24px | `var(--kr-display)` 300 18–22px (Hahmlet을 남긴다면 여기만) |
| `.btn` (118) | 14.5px 700 radius 2 min-height 54 | 12.5px 500 `.1em` uppercase min-height 46, radius 0 |
| `.foot-col h4` | Bodoni 10.5px `.3em` | Pretendard 11px 500 `.14em` |
| `.lb-cap h3` / `.faq summary` | Hahmlet 400–500 | `var(--kr-display)` 400 |

**영문/국문 페어링 규칙**
- 영문 대문자 라벨·메뉴·버튼: Pretendard 500, 11–13px, 자간 .08–.14em, uppercase.
- 영문 세리프 헤드라인/숫자/가격: Bodoni Moda 400–500, 자간 0~.02em, `font-variant-numeric: tabular-nums`(가격·번호).
- 국문 헤드라인: Noto Serif KR 300(대형) / 400(중형), 자간 −.01em, `word-break:keep-all`.
- 국문 본문: Pretendard 400(15.5–16px), lh 1.7.
- 이탤릭 포인트: Cormorant Garamond italic — **섹션당 1단어 이하**("제미라.", "The Imperial Lookbook.").

### 4.3 컬러·여백 토큰

```css
:root{
  /* 캔버스 */
  --white:#fcfbf8; --ivory:#f5f1e8; --stone:#eae4d8;
  /* 잉크 */
  --ink:#1d1c1c; --ink-2:#4d4843; --ink-3:#857e76;
  /* 황실 액센트 (히어로·1개 블록·푸터·아틀리에 스테이지 전용) */
  --wine-deep:#170609; --wine:#2c0b14; --wine-2:#3f1120;
  /* 골드: 헤어라인·작은 라벨 전용 (채움 금지) */
  --gold:#9a7b46; --gold-soft:#c8ad80;
  /* 라인 */
  --line:rgba(29,28,28,.16); --line-soft:rgba(29,28,28,.09);
  --line-on-dark:rgba(200,173,128,.24);
}
```

- **캔버스 반전**: `body{background:var(--ivory);color:var(--ink)}`. `.paper` 섹션은 `var(--white)` 단색으로 바꾸고 radial-gradient 제거. 짙은 블록은 `.hero`, `.heritage`(또는 `.lookbook` 하나), `.atelier`, `.site-foot`, `atelier.html` 스테이지에만 남긴다.
- **그라데이션 제거**: `.paper`(146–149), `.heritage`(194–196), `.lookbook`(240–242), `.signature::before`(276), `.architecture`(300–302), `.atelier`(333–335), `.site-foot`(371), `.ticker`(186), `.site-head`·`.btn-gold`·`.at-fig .frame`·`.lb-item.lb-text-card`(266–271) 등의 radial/linear 그라데이션 → 단색.
- **노이즈 제거**: `body::before`(57) 삭제 또는 opacity `.012`로.
- **골드 사용처**: 1px 규칙선, `.kicker`, 번호(`.rn`, `.no`, `::before` 카운터), 대문자 소제목. **면 채움·텍스트 대형(제목)·버튼 배경 금지.**
- **그림자 제거**: `.btn-gold` box-shadow, `.lb img` box-shadow, `.bio .stone` box-shadow(입체 보석은 유지하되 `0 0 0 5px` 링 제거), `.qbtn`/`.chip` glow.
- **여백**: `.sec` padding `clamp(96px, 10vw, 168px) 0`(현재 78–140), `.wrap` max-width 1280px(현재 1240), `--pad: clamp(20px, 4.5vw, 64px)`. 섹션 머리말과 본문 사이 28–40px, 카드 그리드 간격 0(1px 라인이 구분) 또는 24–32px.

### 4.4 헤더 개편 (3분할 + 중앙 로고)

**마크업 목표** (`index.html:463–475`)

```html
<header class="site-head" id="siteHead">
  <div class="head-in">
    <nav class="nav nav-l" aria-label="좌측 메뉴">
      <a href="#heritage">Heritage</a><a href="#craft">Craft</a><a href="#lookbook">Lookbook</a>
    </nav>
    <a class="logo" href="#top" aria-label="ZÉMIRA 홈">ZÉMIRA</a>
    <nav class="nav nav-r" aria-label="우측 메뉴">
      <a href="#signature">Signature</a><a href="#architecture">Architecture</a><a href="atelier.html">Atelier</a>
      <button class="menu-btn" id="menuBtn" aria-label="메뉴 열기" aria-expanded="false" aria-controls="mnav"><span></span><span></span></button>
    </nav>
  </div>
</header>
```

**CSS**

```css
.site-head{position:fixed;inset:0 0 auto;z-index:50;background:transparent;border-bottom:1px solid transparent;transition:background .3s,border-color .3s}
.site-head.scrolled{background:rgba(252,251,248,.94);border-bottom-color:var(--line);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px)}
.head-in{max-width:1320px;margin:0 auto;height:88px;padding:0 var(--pad);display:grid;grid-template-columns:1fr auto 1fr;align-items:center;gap:16px}
.logo{font-family:var(--display);font-weight:500;font-size:22px;letter-spacing:.2em;padding-left:.2em;color:#fbf6ec;text-decoration:none;line-height:1;white-space:nowrap}
.site-head.scrolled .logo{color:var(--ink)}
.nav{display:flex;align-items:center;gap:clamp(16px,2vw,32px)}
.nav-l{justify-content:flex-start}.nav-r{justify-content:flex-end}
.nav a{font-family:var(--sans);font-size:12.5px;font-weight:500;letter-spacing:.08em;text-transform:uppercase;text-decoration:none;color:rgba(251,246,236,.86);padding:6px 0}
.site-head.scrolled .nav a{color:var(--ink-2)}
.nav a:hover{color:var(--gold-soft)}   /* 스크롤 후엔 var(--gold) */
/* .head-btn(94) 헤더에서 삭제 — 아틀리에 CTA는 우측 메뉴 텍스트 링크로 */
```

- 모바일(≤1024px): 좌측 `.menu-btn`(1px 선 2줄, 44px), 중앙 로고, 우측 검색 아이콘 — 타사키(80px)·쇼메(72px)와 동일 구도.
- 선택: 상단 32px 유틸리티 바("아젠티움 935 실버 · 1:1 주문제작 · 1847년 이후의 장인 정신")를 얇게 두면 까르띠에/그라프/티파니류 3층 헤더가 된다. 단, 텍스트 1줄만.

### 4.5 히어로 개편 (풀블리드 + 하단 카피)

**현재**: `.hero` 2열 그리드, `.hero-visual` 세로 사진(864×1152), `.hero-copy` 좌측 카피, `.hero-meta` 3항목(`index.html:495–518`).

**목표**(쇼메·까르띠에·VCA 방식)

```css
.hero{position:relative;display:block;min-height:clamp(560px,84svh,880px);isolation:isolate;background:var(--wine-deep);overflow:hidden}
.hero-visual{position:absolute;inset:0;margin:0}
.hero-visual img{width:100%;height:100%;object-fit:cover;object-position:50% 35%}
.hero-visual::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(16,6,9,.35) 0%,rgba(16,6,9,0) 26%,rgba(16,6,9,0) 52%,rgba(16,6,9,.82) 100%)}
.hero-copy{position:relative;z-index:2;min-height:clamp(560px,84svh,880px);max-width:820px;margin:0 auto;padding:0 24px clamp(56px,7vw,96px);display:flex;flex-direction:column;justify-content:flex-end;align-items:center;text-align:center}
.hero h1{font-family:var(--kr-display);font-weight:300;font-size:clamp(30px,3.2vw,46px);line-height:1.42;letter-spacing:-.01em;color:#fbf6ec}
.hero-kicker{font-family:var(--sans);font-weight:500;font-size:11px;letter-spacing:.14em;text-transform:uppercase;color:var(--gold-soft)}
.hero-sub{max-width:42ch;margin:22px auto 0;font-size:15.5px;line-height:1.7;color:#e8dfd2}
.hero-actions{justify-content:center;gap:10px;margin-top:30px}
.hero-meta{position:absolute;left:0;right:0;bottom:0;z-index:3;justify-content:center;gap:0;padding:14px var(--pad);border-top:1px solid var(--line-on-dark);font-family:var(--sans);font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:rgba(240,230,215,.8)}
```

- **카피 자르기**: 현재 H1 3줄(약 30자) + hero-sub 3줄(약 88자) + meta 3개. → H1 2줄(예: "가장 완벽한 결속,\n변하지 않는 빛으로"), sub 1문장(≤40자, "예카테리나 대제가 제미라에게 바친 맹세를, 아젠티움 935 실버로 다시 세공합니다."), 버튼 1개(실선) + 아래 밑줄 링크 "시그니처 참 11종 보기 →".
- 사진: 세로 `dog-imperial-salon.jpg`는 16:9/3:2 크롭으로 풀블리드(모바일 4:5 크롭). 가능하면 16:9 영상 루프(무음) 1편으로 교체 — 조사 중 까르띠에·반클리프·쇼메·샤넬·그라프·타사키·불가리는 히어로에 영상(또는 무음 루프)을 사용했다.
- 하단 도트 인디케이터(작은 원 6px, 활성만 채움) — 쇼메·타사키와 동일.

### 4.6 버튼·링크

```css
.btn{display:inline-flex;align-items:center;justify-content:center;gap:10px;min-height:46px;padding:0 26px;border-radius:0;
  font-family:var(--sans);font-size:12.5px;font-weight:500;letter-spacing:.1em;text-transform:uppercase;text-decoration:none;cursor:pointer;
  border:1px solid transparent;transition:background .25s,color .25s,border-color .25s}
.btn-solid{background:var(--ink);color:#fcfbf8;border-color:var(--ink)}
.btn-solid:hover{background:var(--wine);border-color:var(--wine)}
.btn-line{background:transparent;color:#fbf6ec;border-color:rgba(251,246,236,.7)}
.btn-line:hover{background:#fbf6ec;color:var(--ink);border-color:#fbf6ec}
.btn-line-ink{background:transparent;color:var(--ink);border-color:rgba(29,28,28,.55)}
.btn-line-ink:hover{background:var(--ink);color:#fcfbf8;border-color:var(--ink)}
.btn .arr{transition:transform .25s}.btn:hover .arr{transform:translateX(4px)}
/* .btn-gold, .btn-ghost, .btn-ink, .btn-outline-ink 는 위 2종으로 흡수·삭제 */
```

- **섹션 링크**: `.more{display:inline-flex;align-items:center;gap:10px;font-family:var(--sans);font-size:12px;font-weight:500;letter-spacing:.12em;text-transform:uppercase;border-bottom:1px solid currentColor;padding-bottom:5px;text-decoration:none}` — 그라프 "이야기를 만나보세요 +", 타사키 "Discover →".
- **라디우스**: `index.html`의 `border-radius:2px` 전부 0으로. `atelier.html`은 12–14px·999px 전부 0으로(4.9절).
- 헤더의 `.head-btn`(94–95)은 삭제하고, 헤더 우측 마지막 메뉴 "Atelier" 텍스트 링크로.

### 4.7 섹션 리듬·문안 절제

**권장 순서 (10곳의 공통 리듬: 캠페인 → 컬렉션 → 헤리티지 → 크래프트 → 아틀리에 → FAQ)**

| # | 섹션 | 캔버스 | 현재 텍스트 | 절제안 |
|---|---|---|---|---|
| 0 | Hero | 딥 와인 | H1 3줄+sub 3줄+meta 3 | H1 2줄+sub 1문장+버튼1+링크1+하단 스트립 |
| 1 | **Signature / Collection** (신규 배치: 컬렉션을 먼저) | 화이트 | (현 04) 11참 리스트 + 12개월 탄생석 표 | 4열 제품 타일(참 대표 4종: 이미지+이름+가격) → "참 11종 전체 보기 →" 링크. 탄생석 12그리드는 하단 한 줄(12칸) 그대로 |
| 2 | Heritage | 딥 와인(또는 `#151b17`풍 딥톤) | H2 2줄 + 문단 2개(≈340자) + 인용문 + 사실 3개(각 2–3줄) | H2 1줄 + 리드 1문단(≤70자) + 인용 1줄 + 사실 3개 각 **1문장**(≤45자). 두 번째 문단은 삭제(아틀리에 소개 문구로 이동) |
| 3 | Craft & Safety | 아이보리 | 6카드 각 제목+영문+3–4줄 | 6카드 유지, 각 **제목+영문 1줄+본문 1–2문장**. `SAFETY FIRST` 노트 1줄 유지. 상세(아젠티움 합금 설명 등)는 FAQ로 |
| 4 | Lookbook | 화이트 (현재 다크) | 12열 모자이크 8타일 + 텍스트 카드 | 유지하되 다크→화이트로 반전(사진이 주인공), 텍스트 카드 1개만 유지. 캡션: 번호+제목 1줄+1문장 |
| 5 | Architecture | 아이보리 | 3카드+레이어 표(3행)+가격 3칸 | 유지. 카드 설명 1문장씩. 표는 그대로(정보형은 OK) |
| 6 | Atelier CTA | 딥 와인 (풀블리드 밴드) | 2열(스텝 3줄 + 이미지) | 유지, 스텝 3줄 각 1줄. 버튼 `.btn-line` 1개 + "아틀리에 열기 →" |
| 7 | FAQ | 화이트 | 5문항 | 유지(밀도를 흡수하는 곳) |
| 8 | Footer | 딥 와인/블랙 | 3열+legal | 4열(브랜드/Collection/Maison/Service) + 뉴스레터 인풋(밑줄형) + legal 11px |

- **새 블록 1개 추천: Maison Journal / News** (VCA Newsroom·Tasaki News 방식) — 날짜 + 한 줄 제목 3건 + "See more →". 브랜드 신뢰(장인·인증)를 짧게 보여주는 자리.
- **문장 규칙**: 헤드라인 20자 내외, 리드 1–2문장, 카드 본문 1–2문장. `b` 강조는 섹션당 1개 이하(현재 650 굵기 강조 다수 → 500–600).
- **티커 스트립**: 4항목 한 줄 → 얇은 공지 1줄(예: "전 제품 1:1 주문제작 · 아젠티움 935 실버 · 5–7일 제작")로 축약, 높이 40px, 배경 `--wine-deep`, 텍스트 11px `.12em`.

### 4.8 카드·그리드·푸터

- **`.craft-grid`(226–233)**: 1px 헤어라인(`rgba(29,28,28,.14)`)만 남기고 `background` 그라데이션 제거, 카드 배경 `var(--white)`. 번호 `.no`는 Bodoni 12px `--gold`. h3 Noto Serif KR 400 20px.
- **`.base-card`(304–315)**: 그라데이션·radius 2px 제거 → 배경 `var(--white)`, `border:1px solid var(--line)`, h3 Noto Serif KR 400 22px, 가격 Bodoni 16px `tabular-nums`. 상단에 4:5 제품 이미지(흰 배경) 추가.
- **`.lb-shot`(252)**: `border-radius:0`, 보더 `var(--line)` 유지. 호버 확대(scale 1.045)는 유지하되 1.03으로.
- **`.her-fig .frame`(206–210)**: 코너 장식(`::before/::after` 22px L자)과 패딩 12px 프레임은 제거 → 이미지 단독, 캡션 아래 1줄(번호+제목). 까르띠에/VCA/타사키 모두 이미지에 프레임을 두지 않는다.
- **`.lb-item.lb-text-card`(266–271)**: 그라데이션 → `var(--ivory)` 단색 + 상하 1px 헤어라인.
- **푸터(371–390)**: `background:var(--wine-deep)`, 상단 1px `var(--line-on-dark)`. `.fl` 로고 Bodoni 500 `.2em`. `h4` Pretendard 11px `.14em`. 뉴스레터: `input{border:0;border-bottom:1px solid var(--line-on-dark);background:transparent;color:#fbf6ec;font-size:13px;padding:10px 0;width:min(320px,100%)}` + 오른쪽 "구독 →" 텍스트 버튼. 법적 고지 11px `rgba(244,236,223,.55)`.
- **`.bio .stone`(293–295)**: 실물 탄생석 표현은 유지(제품 자산)하되 `0 0 0 5px rgba(255,255,255,.35)` 링과 `0 10px 18px -10px` 그림자 제거.

### 4.9 `atelier.html` 개편 — "명품 하우스의 체험 페이지"로

현재 아틀리에의 UI는 소비자용 커머스 앱 톤(둥근 카드·알약·글로우)이 강해 index와 톤이 어긋난다. 아래를 P0로 처리.

| 항목 (라인) | 현재 | 교체 |
|---|---|---|
| `:root`(19–26) | `--bg:#0c0407; --panel:#140a0e; --gold:#d9b47e; --serif:"Bodoni Moda","Pretendard"` | index와 동일 컬러 토큰으로 통일. `--serif`→`--display`(Bodoni), `--kr`→`--kr-display`(Noto Serif KR), `--sans` Pretendard |
| `body`(29–33) | 다크 radial 그라데이션 배경 | `background:var(--ivory); color:var(--ink)` — 스테이지 영역만 다크(`--wine-deep`) 유지. 또는 다크 유지 시 그라데이션 제거·단색 `#140a0e` |
| `.zbar`(40–45) | 52px, 로고 좌측, `.zbar-back` 999px 알약 | 64–72px, **중앙 로고 ZÉMIRA / ATELIER**, 좌측 "← 브랜드 스토리" 텍스트 링크(12px .08em, 보더 없음), 우측 검색/장바구니 아이콘 |
| `.stage`(55) | `border-radius:14px`, margin 14px | `border-radius:0`, 좌우 0 풀블리드 16:9(최대 높이 76svh), 데스크톱 2열(스테이지 58% / 패널 42%) |
| `.stage-brand`, `.mode-badge`(74–79) | 999px 알약, gold glow 점 | `mode-badge` radius 0, 1px 실선, 10.5px .14em 대문자. glow 제거 |
| `.stage-cap`(83) | Bodoni .26em | Bodoni 10px `.18em` |
| `.photobtn`(90–97) | radius 12px, 48px | radius 0, 46px, 1px 실선, 투명 |
| `.fitbar`, `.fit-actions button`(101–121) | radius 14px/10px, 그라데이션 썸 | radius 0, 슬라이더 썸 사각(또는 8px), 트랙 1px |
| `.panel`, `.kicker`, `.intro h1`(124–127) | kicker Bodoni .3em, h1 Hahmlet clamp(23,2vw,30) | kicker Pretendard 11px .14em; h1 Noto Serif KR 300 clamp(24,2.2vw,34px) |
| `.disc span`(130) | 999px 알약 6개 | radius 0, 1px 실선 헤어라인 태그 11px `.08em` ("아젠티움 935 실버" 등) |
| `.base-card`(149–163) | radius 13px, 선택 시 금색 발광 점 | radius 0, 1px 실선; 선택 시 `border-color:var(--ink)` + 2px 하단 바(또는 우상단 "✓" 12px) |
| `.chip`(171–193) | radius 13px, 56px, 원형 `.chip-ic`(30px), 선택 시 금색 glow 점, `.chip-n` 999px | radius 0, 52px, 1px 실선, 아이콘 사각 28px(헤어라인), 선택 시 배경 반전(`var(--ink)` 위 흰 글씨) 또는 하단 1px 잉크 바. `.chip.charm`(196) radius 12px→0, 폭 104px→116px |
| `.qbtn`(229) | 999px 알약 | radius 0, 1px 실선 |
| `.bill` | 보더 박스 | 1px 상하 헤어라인만(박스 제거), 합계 Bodoni 24–28px tabular |
| `.dock`(256–269) | 반투명 블러 바, `.cta` 금 그라데이션 13px 800, 50px | 상단 1px 헤어라인, 배경 `rgba(252,251,248,.96)`, 가격 Bodoni 26px 500 `var(--ink)`, `.cta` **단색 잉크**(`var(--ink)`) 46px radius 0 13px 500 `.06em` "커스텀 주문서 확인하기" |
| `.zm-btn`(304–308) | radius 14px, `.primary` 금 그라데이션 | radius 0, `.primary` 잉크 단색(또는 `var(--wine)`), `.ghost` 1px 실선 투명 |
| 모달(`.zm` 등) | 라운드 | radius 0, 상단 1px 헤어라인, 제목 Noto Serif KR 300 |

추가:
- 스테이지 위 텍스트(`ZÉMIRA Atelier`, 캡션, 실시간 설명)는 10–11px `.16–.18em` 대문자 Bodoni로 축소해 이미지를 방해하지 않게.
- 단계 번호 "01 / 02 / 03"은 Bodoni 12px `--gold` + 우측 헤어라인(현재 구조 유지, 크기만 조정).
- 가격·수치는 `font-variant-numeric: tabular-nums`.
- 버튼 문구의 `→` 화살표는 유지하되 hover 시 4px 이동만.

### 4.10 적용 우선순위 체크리스트

**P0 — 톤을 바꾸는 것 (먼저)**
- [ ] `Hahmlet` → `Noto Serif KR` (index·atelier 공통), `--kr-display` 토큰 도입
- [ ] 자간: kicker .34em→.12em, logo .32em→.2em, nav .18em→.08em, small-caps .24em→.14em
- [ ] `.h2`/`.hero h1` 크기·굵기 하향(clamp 상한 40px/46px, 300), 행간 1.42
- [ ] 캔버스 반전: body 아이보리 `#f5f1e8`, 잉크 `#1d1c1c`; `.paper`→화이트
- [ ] `.btn-gold` 금 그라데이션·box-shadow 삭제 → `.btn-solid`/`.btn-line`, radius 0, 46px
- [ ] 그라데이션(radial 6곳)·노이즈(`body::before`)·발광 그림자 삭제
- [ ] `atelier.html`: 모든 `border-radius` 0, `.dock .cta`·`.zm-btn.primary` 단색 잉크
- [ ] `atelier.html`: `.zbar` 중앙 로고 64–72px, `.stage` 풀블리드 radius 0

**P1 — 구조**
- [ ] 헤더 3분할(중앙 로고, 좌우 메뉴), `.head-btn` 제거, 스크롤 시 아이보리 배경+잉크
- [ ] 히어로 풀블리드 16:9 + 하단 중앙 카피, `.hero-meta` 하단 스트립
- [ ] 섹션 순서: Hero → Signature(컬렉션) → Heritage → Craft → Lookbook → Architecture → Atelier → FAQ → Footer
- [ ] 문안 절제: Heritage 문단 2→1, 각 카드 1–2문장, `b` 강조 축소
- [ ] `.her-fig .frame` 코너 장식·패딩 제거, `.lb-item.lb-text-card` 단색화
- [ ] 티커 → 얇은 공지 1줄(40px)

**P2 — 디테일**
- [ ] Maison Journal(뉴스 3건) 블록 추가
- [ ] 푸터 뉴스레터 밑줄 인풋 + 4열 링크
- [ ] 카테고리 4열 타일(메시카 방식, 이미지 위 대문자 라벨)
- [ ] `.bio .stone` 그림자·링 제거
- [ ] 히어로 16:9 영상 루프(무음) 교체 검토
- [ ] hover 트랜지션 속도 통일(.25–.3s), `transform` 확대 1.03

---

## 5. 부록

### 5.1 측정 원본 요약 (computed style, 1920×945)

| 브랜드 | body font-size / line-height / weight | 헤더 | 대표 버튼/링크 실측 |
|---|---|---|---|
| Cartier (EN) | 16 / 24 / 400 · ls .5px | relative 153.6px | `1px solid #fff`, radius 0, padding 9px 22.2px, 12px, ls .4px, uppercase |
| Cartier (KR) | 16 / 24 / 400 | 동일 | 동일 · H2 22/33 600 uppercase "환상적인 꿈의 세계" |
| VCA (EN/KR) | 16 / normal / 400 | fixed 120px | `1px solid #222`, radius 0, padding 10px, 13px, uppercase |
| Boucheron (KR) | 15 / 25 / 400 | sticky 161px | 텍스트 링크 15px, 보더 0 |
| Chaumet (KR) | 16 / 24 / 400 | fixed 72px, `#fafafa` | radius 4px, 14px, 보더 0(텍스트 링크) · H2 24/28.8 500 ls 1.44px uppercase |
| Chanel (KR) | 16 / 24 / 400 | static 140px | 메뉴 14/21 700 ls .7px uppercase · H2 30/42 700 ls .5px uppercase |
| Tiffany (US) | 16 / 24 / 400 · ls −0.32px | fixed 203px | 메뉴 12/16 Medium uppercase ls −.26px · H3 serif 20/28 325 ls −.4px |
| Bulgari (KR) | 16 / 20 / 300 | sticky 64px | H1 36/43.92 300 · H3 24/31.92 300 · 메뉴 16/18 400 |
| Messika (KR) | 16 / 24 / 400 | static 132px | H2 32/32 500 uppercase · 타일 padding 40px 24px |
| Graff (KR) | 15 / 24 / 400 | relative 60px (+유틸리티 바) | 올리브 채움 버튼(`#847d59`), radius 0 · 링크 12px ls 1.5px uppercase |
| Tasaki (KR) | 14 / 20 / 400 | fixed 80px | H1 40/44 300 · H2 26/28.6 300 · 메뉴 14/20 400 |

### 5.2 조사 한계·유의

- Tiffany & Co.는 `tiffany.co.kr`(터널 연결 실패)와 `tiffany.com/kr/`(US로 리다이렉트)로 인해 **US 사이트만 측정**했다. 한국어 페이지의 한글 폰트 페어링은 이 문서에서 확인하지 못했다.
- Boucheron은 `/en_us/`가 리다이렉트 오류 페이지로 떠서 **한국 사이트(`/ko`)만 측정**했다(EN 사이트 폰트는 동일 템플릿으로 추정하나 미확인).
- 일부 브랜드(까르띠에·반클리프·불가리·메시카·쇼메)는 쿠키/뉴스레터 모달이 스크린샷에 남아 있다. 수치·폰트는 모달과 무관한 페이지 본문에서 읽었다.
- 브랜드 전용 폰트(Brilliant Cut, Fancy Cut, Carat, abchanel, Santral, Sterling SSM, ChronicleDisplay, OptimaNovaLTPro, Tasaki Sans, Maison Neue, Janson Text, Sackers Gothic, Futura PT)는 라이선스 폰트이므로 Zemira에는 무료 대체재(Bodoni Moda, Cormorant Garamond, Noto Serif KR, Pretendard)로 옮긴다.
- 모바일(390px) 레이아웃은 이번 조사 범위에 포함하지 않았다(데스크톱 측정만).

### 5.3 파일 목록

| 파일 | 내용 |
|---|---|
| `work/zemira-web/luxury_benchmark.md` | 이 문서 |
| `work/zemira-web/bench/cartier_en.jpg` | 까르띠에 EN 홈(히어로) |
| `work/zemira-web/bench/vca_en.jpg` | 반클리프 EN 홈 |
| `work/zemira-web/bench/boucheron_kr.jpg` | 부쉐론 KR 홈 |
| `work/zemira-web/bench/chaumet_kr.jpg` | 쇼메 KR 홈 |
| `work/zemira-web/bench/chanel_kr.jpg` | 샤넬 KR 파인 주얼리 |
| `work/zemira-web/bench/tiffany_us.jpg` | 티파니 US 홈 |
| `work/zemira-web/bench/bulgari_kr.jpg` | 불가리 KR 홈 |
| `work/zemira-web/bench/messika_kr.jpg` | 메시카 KR 홈 |
| `work/zemira-web/bench/graff_kr.jpg` | 그라프 KR 홈 |
| `work/zemira-web/bench/tasaki_global.jpg` | 타사키 글로벌 홈 |
