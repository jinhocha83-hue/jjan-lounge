# 🍻 짠! 라운지 (JJAN Lounge)

30~40대 직장인 회식·모임용 **비공개 실시간 술자리 게임 12종**.
`index.html` 파일 하나로 동작합니다. 빌드·서버·npm 설치가 필요 없습니다.

**라이브:** https://jinhocha83-hue.github.io/jjan-lounge/ (GitHub Pages, `main` / root)

## 바로 쓰기

1. `index.html`을 폰 브라우저로 엽니다(또는 아래처럼 배포한 주소로 접속).
2. 첫 화면에서 **방 코드(JJAN-XXXX)** 와 **PIN 4자리**가 자동 발급됩니다.
3. 친구는 상단 **QR** 버튼으로 스캔하거나, **QR·참가자** 탭에서 방 코드+PIN을 입력해 입장합니다.
4. 게임을 고르고, 끝나면 **📺 실시간 게임 전광판**에서 **시상식 & 종합 점수 반영**을 누릅니다.

### 3가지 플레이 모드
| 모드 | 설명 |
|---|---|
| ☁️ 실시간(Firebase) | **기본값.** 내장 DB(`jjan-lounge-default-rtdb`)에 자동 연결되어 각자 폰에서 진짜 대결. 2초 폴링 동기화. |
| 🎮 체험(시뮬레이션) | AI 동료가 자동으로 참여해 혼자서도 순위가 만들어집니다. |
| 📱 한 폰 | 기기 하나를 돌려쓰며 사람마다 차례대로 기록. |

## 배포

`index.html` 한 파일만 올리면 됩니다.

- **Netlify Drop** — https://app.netlify.com/drop 에 파일을 끌어다 놓으면 끝.
- **GitHub Pages** — 저장소에 `index.html`을 올리고 Settings → Pages → Branch `main` / root 선택. (이 저장소는 이미 그렇게 배포되어 있습니다.)
- **Vercel / Cloudflare Pages** — 정적 사이트로 배포.
- **Google Sites** — 코드 삽입(embed)으로 HTML 붙여넣기.

> 파일(`file://`)로 열면 QR·링크가 친구 폰에서 열리지 않습니다. 배포 후 사용하세요.

## Firebase 실시간 연동

앱에는 기본 Firebase Realtime Database가 이미 연결되어 있어 **처음 여는 사람도 별도 설정 없이 실시간 모드로 시작**합니다.

- 프로젝트: `jjan-lounge` (Spark 무료)
- DB URL: `https://jjan-lounge-default-rtdb.asia-southeast1.firebasedatabase.app` (싱가포르 `asia-southeast1`)
- 보안 규칙: `jjan_rooms` 경로만 읽기/쓰기 허용 (만료 없음)

```json
{
  "rules": {
    "jjan_rooms": {
      ".read": true,
      ".write": true
    }
  }
}
```

다른 DB를 쓰고 싶으면 **☁️ 실시간 연동** 모달에서 URL을 바꿔 연결하면 됩니다. '해제'를 누르면 기본 DB로 되돌아가지 않고 체험 모드로 남습니다.

직접 새로 만들려면: https://console.firebase.google.com → **프로젝트 추가** (무료 Spark) → **빌드 → Realtime Database → 데이터베이스 만들기** → 위치 선택 → **테스트 모드** → 상단 **DB URL**을 앱에 붙여넣기.

- 저장 경로: `/jjan_rooms/{방코드}_{PIN}.json`
- SDK 없이 표준 `fetch()`의 `GET` / `PUT` / `DELETE`만 사용합니다.
- 연결 전에는 절대 덮어쓰지 않습니다(첫 GET 이후에만 PUT).
- ⚠️ 새로 만든 DB를 테스트 모드로 두면 규칙이 30일 후 만료됩니다. 공개 DB에 민감 정보를 두지 마세요.

## 게임 12종

**📱 각자 폰 게임 (9)**
1. 눈치 타이머 5.00초 — 2.50초부터 숫자가 사라짐, 오차 최소 승부
2. 황금비율 소맥 제조기 — 소주 30% → 맥주 92%, 100% 초과 거품 감점
3. 3·6·9 스피드 박수 — 20초, 콤보 보너스, 오답 −5점
4. 3040 추억의 초성 퀴즈 — 16문제 중 5문제, 8초, 스피드 보너스
5. 건배! 순발력 잔 들기 — 3라운드, 부정출발 600ms 페널티
6. 병뚜껑 날리기 샷 — Canvas 물리, 92m 골드존, 100m 초과 0점, 2회
7. 네온 포차 룰렛 다트 — 회전판, 3발 합산
8. 스피드 OX 직장인 상식 — 10문제 중 6문제, 10초, 해설
9. MZ 신조어 능력고사 — 16개 중 5문제, 10초, 등급 판정

**🍻 다같이 공통 게임 (3)**
10. 시한폭탄 돌리기 — 숨겨진 심지, 1~3회 누르고 넘기기
11. 직장인 밸런스 눈치게임 — 5라운드 비밀 투표, 다수결 +20점(무승부 +10점)
12. 회식 룰렛 지목왕 — 생존자 룰렛, 최후 1인

## 점수

시상식에서 확정: **1등 +100 · 2등 +70 · 3등 +50 · 참가 +20**.
같은 게임은 방에서 한 번만 반영됩니다(다시 하면 기록만 갱신).

## 검증

- JS 구문: esprima 파싱 오류 0건 (약 135KB 인라인 스크립트)
- `alert` / `confirm` / `prompt` 사용 0건 — 모든 확인·안내는 인페이지 모달/토스트
- 게임 종료·나가기 시 `setInterval` / `setTimeout` / `requestAnimationFrame` / 이벤트 리스너 잔여 0건 (`cleanupActiveGame`)
- 320px 폭에서 가로 스크롤 0 (전 화면)
- Firebase CDN 없이도 자체 SVG QR 생성·스캔 확인(OpenCV 디코드)
- canvas-confetti CDN 실패 시 DOM 컨페티 폴백 동작

## 참고

- 외부 CDN: Tailwind Play CDN 3.4.17, canvas-confetti 1.9.3, qrcode-generator 1.4.4.
- 모두 실패해도 자체 CSS·자체 QR·자체 컨페티로 동작합니다.
- 효과음은 Web Audio API 합성이며 상단 🔊/🔇로 끌 수 있습니다.
