# 오하우 대시보드

김강민 대표(오하우 · 리버민)의 인테리어 운영 대시보드. **정적 웹앱(PWA)** 이라 폴더째 열거나 웹에 올리면 그대로 동작합니다.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 화면 전체. 데이터와 도면이 안에 들어 있어 인터넷·서버 없이도 열립니다. |
| `data.json` | 매일 갱신하는 데이터. `index.html`이 열릴 때 이 파일을 먼저 읽습니다. |
| `manifest.json`, `sw.js` | 홈 화면 앱(PWA) 설정과 오프라인 캐시 |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | 홈 화면 아이콘 (아치 엠블럼) |
| `room.svg` | 아이소메트릭 도면 원본 |
| `_src/` | 페이지·도면 생성 스크립트 (수정할 때만 사용) |

## 매일 아침 데이터 갱신

`data.json`만 고치면 됩니다. 주요 키:

- `routines[]` — `time`, `title`, `desc`, `tag` (예: `"02:00"`)
- `tomorrowExtra` — 내일만 있는 일정(18:30 캐러셀 등)
- `channels[]` — `name`, `handle`, `url`, `mark`, `tone`
- `pipeline[]` — `label`, `title`, `meta`, `status`, `state`(`today`/`next`/`hold`)
- `life.pay` — `balance`, `today`, `expiring`, `note`
- `life.quizzes[]`, `life.kakao[]`
- `room[]` — 도면에서 탭했을 때 나오는 공정·자재·연관 콘텐츠

`index.html`의 내장 기본값까지 같이 갱신하려면:

```bash
python3 _src/build.py
```

도면을 고칠 때는 `_src/room_build.py`를 수정한 뒤 같은 명령을 실행합니다.

> 웹에 올려 홈 화면 앱으로 쓰는 경우, `index.html`을 고친 뒤에는 `sw.js`의 `CACHE` 값을 `v2`, `v3`처럼 올려 주세요. 그래야 폰에 저장된 이전 화면이 새 화면으로 바뀝니다. (`data.json`은 열 때마다 새로 읽습니다.)

## 여는 방법

- **파일로 열기** — `dashboard/index.html`을 더블클릭. `file://`에서도 그대로 동작합니다.
- **웹에 올리기** — 이 폴더를 그대로 올리면 휴대폰에서 주소로 열 수 있습니다.

### 현재 라이브

| 주소 | 상태 |
| --- | --- |
| **https://hhauz-dashboard.vercel.app/** | 운영 (Vercel `hhauz-dashboard`, main 자동 배포) |
| https://hauz-dashboard.netlify.app/ | 이전 배포. Netlify 크레딧 소진으로 프로덕션 배포 정지 — 사이트는 살아 있지만 옛 버전 |

## 카톡·문자 공유 카드 (OG)

`og-card.png`(1200×630)는 `_src/make-og-card.py`로 만듭니다.

```bash
python3 _src/make-og-card.py hhauz-dashboard.vercel.app
```

카드 문구·주소를 바꾸려면 스크립트의 텍스트와 인자만 고치면 됩니다. `index.html`의 `og:*`·`twitter:*` 메타는 라이브 주소(`hhauz-dashboard.vercel.app`)를 가리키며, 미리보기 봇만 `robots.txt`에서 허용하고 검색엔진은 계속 차단합니다.

## 홈 화면에 추가 (앱처럼)

- **iPhone** — Safari에서 열고 **공유 → 홈 화면에 추가**
- **Android** — Chrome 우상단 **⋮ → 앱 설치** (또는 홈 화면에 추가)

추가하면 주소창 없이 전체 화면으로 열리고, 아이콘은 아치 엠블럼으로 표시됩니다.

## 도면 상호작용

주방 아일랜드, 우물천장·실링팬, 월넛 아트월, 소파, 통유리 중문, 욕실, 홈바 — **7곳을 탭**하면 공정 순서·자재 스펙·연관 콘텐츠가 아래에 표시됩니다. 아래 칩으로도 고를 수 있고, 가구가 작게 보이면 **확대** 버튼으로 크게 볼 수 있습니다.
