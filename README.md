# tngus842655.github.io

GitHub 사용자 사이트(루트 도메인 `https://tngus842655.github.io/`). 엔에스에이치가 만든 웹사이트 모음과
앱 소개 페이지, 검색 등록·광고 인증 파일을 둔다.

## 구조

| 경로 | 용도 |
| --- | --- |
| `index.html` | 홈 — 위는 웹사이트(`#sites`), 아래는 앱 목록(`#apps`). 검색 등록 인증 메타 태그(주석)도 여기 |
| `apps/<slug>/index.html` | 앱별 소개 페이지 (`apps/moneygame/` 등) |
| `apps/ended/` | 서비스 중단된 앱 모음. 홈의 앱 목록 맨 아래 텍스트 링크로 들어간다 |
| `apps/_template/` | 새 앱 소개 페이지 틀 (noindex, 링크 안 걸림) |
| `assets/site.css` | 공용 스타일. 색·간격은 여기서만 바꾼다 |
| `assets/site.js` | 공용 스크립트. PC에서 앱인토스(`intoss://`) 링크를 누르면 여는 대신 "휴대폰의 토스 앱에서 열려요" 안내 토스트를 띄운다. 휴대폰에서는 관여하지 않는다 |
| `assets/<slug>/` | 앱별 자산: `icon-192.png`, `feature-graphic.png`(1024×500), `screen-*.jpg`(540 너비) |
| `assets/brand/` | 사이트 공용 브랜드 자산. `logo-96/192/512.png`(NSH 로고, 투명 배경: 헤더 마크·파비콘·조직 로고), `apple-touch-icon-180.png`(흰 배경, iOS 홈 화면용), `og.jpg`(홈 공유 그림 1200×630. 찍는 화면은 저장소에 안 올라가는 `originals/og.html`). 원본 PNG는 `C:/Workspace/brand/site/` |
| `assets/icons/` | 플랫폼 공식 아이콘: `google-play.svg`(Google Play 삼각형), `toss.png`(토스 심볼, static.toss.im 원본), `youtube.svg`(유튜브 아이콘, 헤더의 채널 버튼). 버튼 안에서 `<img class="ic">`로 쓴다 |
| `app-ads.txt` | AdMob 판매자 인증. Play 콘솔 스토어 등록정보의 **개발자 웹사이트**가 루트 주소여야 AdMob이 읽는다. 앱이 늘어도 파일은 하나 |
| `robots.txt` / `sitemap.xml` | 검색 엔진용. 페이지를 추가하면 sitemap에 URL을 넣는다 |
| `404.html` | 없는 주소 안내 |
| `.nojekyll` | GitHub Pages의 Jekyll 처리 끔 (`_template` 같은 밑줄 폴더도 그대로 서빙) |

앱 폴더는 `apps/` 아래에 두는 이유: 사용자 사이트 루트에 `moneygame/` 같은 폴더를 두면
같은 이름의 프로젝트 저장소 Pages(`/MoneyGame/`)와 경로가 겹칠 수 있어서다.

## 새 앱 추가하기 (파이어패스·미니게임30·원정몬스터즈 …)

1. `apps/_template/`를 `apps/<slug>/`로 복사한다. slug는 영문 소문자 (`firepath`, `minigame30`, `newworld`).
2. `assets/<slug>/`를 만들고 아이콘(192px PNG), 대표 이미지(1024×500), 스크린샷(540 너비 JPG, 상태바 잘라서)을 넣는다.
3. 복사한 `index.html`에서 `【 】`로 표시된 자리를 전부 채우고, `<meta name="robots" content="noindex">` 줄을 지운다.
   게임이 아니면 등급분류 블록도 지운다.
4. `index.html`(홈) 앱 목록의 주석 예시 카드를 풀어 채운다. 대표 앱을 바꾸고 싶으면 `.featured` 블록을 바꾼다.
5. `sitemap.xml`에 `https://tngus842655.github.io/apps/<slug>/`를 추가한다.
6. push. GitHub Pages가 1~2분 안에 반영한다.

각 앱 저장소의 정책 페이지(개인정보처리방침·환불 안내)는 그 앱의 프로젝트 Pages에 그대로 두고
여기서는 링크만 건다 — 스토어 등록정보에 적어 둔 주소가 바뀌지 않게.

## 앱 서비스를 중단할 때

1. 홈 앱 목록의 카드를 `apps/ended/index.html` 맨 위로 옮기고 경로를 고친다. 홈 바닥글의 앱 링크도 지운다.
2. 표시는 `<span class="tag ended">· 서비스 중단</span>`으로, 설치 버튼은 `<a>` 대신 `<span class="btn … off" role="link" aria-disabled="true">`로 바꾼다.
3. 소개 페이지(`apps/<slug>/`)는 남겨 두고 설치 버튼과 설치를 권하는 문구만 고친다. "다른 앱" 메뉴는 `../ended/`로 잇는다. 애널리틱스 태그와 바닥글 안내 문구는 뺀다. `apps/newworld/`가 예시다.

## 웹사이트 추가하기

저장소가 따로 있는 웹사이트(`/subway/`, `/furniture/`, `/salary/`, `/lotto/`)는 소개 페이지를 만들지 않고 홈의 `#sites` 칸에서 바로 연결한다.

1. `assets/<slug>/icon-192.png`를 넣는다.
2. `index.html`의 `#sites` 안에서 `.app-card` 하나를 복사해 맨 위에 두고 이름, 설명, 주소를 바꾼다.
3. 새 사이트의 애널리틱스 코드에 `gtag("config", "G-2X3Y22TGQM");`와 `ga-disable-G-2X3Y22TGQM` 줄을 넣는다. 그래야 홈페이지 통계에도 나온다. `/lunch/`의 `index.html`이 예시다.

## 방문자 통계

구글 애널리틱스의 엔에스에이치 계정, "엔에스에이치 홈페이지" 속성에서 본다. 측정 ID는 `G-2X3Y22TGQM`.
"페이지 및 화면" 보고서에 홈과 지금 운영 중인 웹사이트가 제목별로 나온다. 서비스 중단된 앱 페이지는 세지 않는다.
홈의 `</head>` 바로 위에 태그가, 바닥글에 안내 문구가 있다. `apps/_template/`에도 들어 있어 새 앱 페이지는 따로 넣지 않아도 된다.
내 PC에서 연 화면(localhost, 파일)은 세지 않는다. `/subway/` 같은 다른 저장소의 사이트는 자기 속성과 이 속성 두 곳에 함께 센다.

## 검색 등록

- 구글 서치콘솔: 속성 추가 → URL 접두어 `https://tngus842655.github.io/` → HTML 태그 방식 → 값을 `index.html`의
  `google-site-verification` 메타에 넣고 주석 해제 → 확인 → 사이트맵 `sitemap.xml` 제출
- 네이버 서치어드바이저: 사이트 등록 `https://tngus842655.github.io/` → HTML 태그 방식 → `naver-site-verification` 메타 → 확인 →
  요청 → 사이트맵 제출 (`https://tngus842655.github.io/sitemap.xml`)
