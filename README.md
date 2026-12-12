# 충남 통합생활정보

충남·세종 14개 생활권의 생활정보 사이트를 한눈에 고르는 통합 허브입니다.
https://seosan-info.github.io/

지역명만 크게 보이는 버튼 14개가 들어갑니다(모바일 2열·PC 5열, 홀수로 끝나는 마지막 한 장은 가운데 한 칸 폭으로 배치).

| 지역 | 주소 |
| --- | --- |
| 서산시 | https://seosan-info.github.io/seosancity/ |
| 성연면 | https://seosan-info.github.io/sungyeon/ |
| 당진시 | https://seosan-info.github.io/dangjincity/ |
| 내포·홍성 | https://seosan-info.github.io/naepo/ |
| 예산군 | https://seosan-info.github.io/yesan/ |
| 보령시 | https://seosan-info.github.io/boryeong/ |
| 아산시 | https://seosan-info.github.io/asan/ |
| 천안시 | https://seosan-info.github.io/cheonan/ |
| 논산·부여 | https://seosan-info.github.io/nonsan-buyeo/ |
| 공주시 | https://seosan-info.github.io/gongju/ |
| 세종시 | https://seosan-info.github.io/sejong/ |
| 태안군 | https://seosan-info.github.io/taean/ |
| 금산군 | https://seosan-info.github.io/geumsan/ |
| 서천군 | https://seosan-info.github.io/seocheon/ |

- 상단 리틀리 띠(`https://litt.ly/coupanghalin`)는 각 지역 사이트와 같은 크기·같은 반짝임(2.8s/2.2s)입니다.
- 허브 주소에 `?me=1` 또는 `?notrack=1`을 붙여 열면 지역 사이트로 넘어갈 때도 그대로 이어져, 그 브라우저는 조회수 집계에서 빠집니다. 해제는 `?track=1`.
- 허브 조회수는 Firebase RTDB `site_stats/hub`에 쌓입니다.
