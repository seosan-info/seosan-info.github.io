# 전국 통합생활정보

전국 9개 권역의 지역 생활정보 사이트를 한눈에 고르는 통합 허브입니다.
https://seosan-info.github.io/

2026-12-14에 대문을 전국 허브로 개편했습니다. 권역 카드 9곳(충남·세종·대전 · 서울 · 경기·인천 · 강원 · 충북 · 전북 · 전남·광주 · 경북 · 경남)을 3열 컴팩트 카드 + 미니 남한 지도로 두고, 그 아래에 충남·세종·대전 지역 16곳 바로가기를 함께 둡니다. 권역 허브가 아직 없는 부산·대구·울산·제주·서귀포는 권역 카드 아래 '권역 허브 없이 바로 가는 곳' 칩으로 바로 연결합니다.

## 권역 허브

| 권역 | 주소 | 지역 |
| --- | --- | --- |
| 충남·세종·대전 | https://seosan-info.github.io/chungnam/ | 16곳 |
| 서울 | https://seosan-info.github.io/seoul/ | 자치구 25곳 |
| 경기·인천 | https://seosan-info.github.io/gyeonggi/ | 32곳 |
| 강원 | https://seosan-info.github.io/gangwon/ | 8곳 |
| 충북 | https://seosan-info.github.io/chungbuk/ | 6곳 |
| 전북 | https://seosan-info.github.io/jeonbuk/ | 9곳 |
| 전남·광주 | https://seosan-info.github.io/jeonnam/ | 12곳 |
| 경북 | https://seosan-info.github.io/gyeongbuk/ | 13곳 |
| 경남 | https://seosan-info.github.io/gyeongnam/ | 12곳 |

- `/chungnam/` 은 이 저장소 안에 있습니다(2026-12-14 신설). 충남 지역 사이트들의 허브 복귀 버튼과 경기 외 권역 허브의 '충남' 링크가 404가 되지 않도록 만든 충남·세종·대전 허브입니다.
- `/gyeonggi/` 도 이 저장소 안에 있습니다.
- 나머지 권역 허브는 각자의 저장소(`seosan-info/{권역}`)에 있습니다.

## 구성

- 상단 노란 띠배너(`.dealdock`) → `https://seosan-info.github.io/hotdeal/`, 앱 모드에서는 `hotdeal/?app=1`
- 권역 카드 9곳: 3열 컴팩트 + 미니 남한 지도 SVG(`.hubs` / `.hubcard`)
- 충남·세종·대전 지역 16곳: `.regions` / `.card` (모바일 2열 · PC 4열)
- 핫딜 바로가기 칩, 푸터의 전체 목록(`/guide/`), 쿠팡 파트너스 대가성 문구
- `guide/` 는 `python3 tools/gen_guide.py --nation` 으로 다시 만듭니다(권역 목록은 `tools/guide_hubs.json`).
- 충남 허브 가이드는 `chungnam/guide/` 이며 `cd chungnam && python3 tools/gen_guide.py --hub` 로 다시 만듭니다.
- `sitemap.xml`(인덱스) · `sitemap-root.xml`(이 저장소의 / · /guide/ · /chungnam/ · /chungnam/guide/)
