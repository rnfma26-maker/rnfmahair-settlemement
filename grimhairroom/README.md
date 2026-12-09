# 그림헤어룸 공식 안내 페이지

의정부 용현동 미용실 **그림헤어룸(GRIM HAIR ROOM)** 공식 안내 웹페이지입니다.
챗GPT 검색(GEO/AEO)과 빙·구글 검색에 매장 정보가 정확히 노출되도록 구성했습니다.

- 공개 주소: https://rnfma26-maker.github.io/rnfmahair-settlemement/grimhairroom/
- 예약: https://m.place.naver.com/hairshop/2083588370/booking

## 구성 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 매장 소개·시그니처·가격표·오시는 길·FAQ (JSON-LD: HairSalon, LocalBusiness, FAQPage) |
| `robots.txt` | OAI-SearchBot·GPTBot·ChatGPT-User·Bingbot·Googlebot·Yeti·PerplexityBot 허용 |
| `sitemap.xml` | 홈페이지 사이트맵 |
| `llms.txt` | AI 크롤러용 매장 요약(주소·전화·영업시간·가격·FAQ) |
| `assets/` | 로고, 매장 사진, OG 대표 이미지 |

## 매장 정보 수정 방법

`index.html`의 화면 텍스트와 하단 JSON-LD, 그리고 `llms.txt`의 같은 항목을 함께 고쳐야
AI 검색과 검색엔진에 같은 정보가 전달됩니다. 가격·영업시간이 바뀌면 세 곳을 모두 확인하세요.
