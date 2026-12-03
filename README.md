# 오르빗 대시 (Orbit Dash)

`오르빗 대시` 미니앱을 안드로이드 앱(WebView)으로 감싼 프로젝트입니다.

- 게임 본체: `app/src/main/assets/index.html` (단일 HTML, 외부 CDN·이미지·폰트 요청 없음)
- 앱: 전체 화면 WebView, 가로·세로 모두 지원(`android:screenOrientation="sensor"`)
- 회전해도 WebView가 다시 로드되지 않습니다(`configChanges`에 `orientation|screenSize|screenLayout|keyboardHidden|smallestScreenSize|uiMode|navigation`).
- 패키지 `com.jaeyeong.orbitdash`, 앱 이름 `오르빗 대시`, WebView 배경 `#0A0E27`
- 빌드: GitHub Actions `Build APK` 워크플로우가 `app-debug.apk`를 아티팩트로 올리고, 같은 APK를 `release/orbit-dash.apk`로 저장소에 커밋합니다.

## 설치 파일

`release/orbit-dash.apk` (versionCode 2 / versionName 2.0)

## 플레이

- 첫 화면은 브롤스타즈풍 **로비**입니다. 가운데 발판 위에 장착한 코어가 떠 있고, 왼쪽 버튼으로 바꿀 수 있습니다.
- **코어(캐릭터)** 5종: 코스믹 코멧(무료) · 네온 블레이드(80) · 골든 피닉스(180) · 캔디 슬라임(300) · 보이드 드래곤(500). 구매하면 인게임 코어 모양·색·트레일이 바뀝니다.
- **모드**: 🚀 클래식(무한 상승) / ⚡ 타임어택(60초, 추락하면 바로 부활)
- **퀘스트**: 프리즘 15개 파괴 · 한 판에 500점 · 피버 1회 · STAGE 5 도달 → 보상을 받아 코인을 모읍니다. 한 판에 대략 30~100코인이 쌓입니다.
- 판이 끝나면 점수·트로피·코인·퀘스트 결과가 뜨고 `로비로` / `다시 하기`로 이어집니다.
- 게임: 화면을 꾹 누르면 가까운 행성에 붙어 느리게 대기하고, 손가락을 당기면 반대로 조준합니다. 프리즘 근처에서는 조준선이 자석처럼 붙습니다.
- 톡 떼면 위로 자동 발사되어 프리즘을 부수며 점수를 쌓습니다. 콤보 5에서 FEVER.
- HUD의 🔊 로 소리를 끄고 켜고, 🎨 로 테마를 바꿉니다. 고른 테마·코인·트로피·해금한 코어는 기기에 저장됩니다.
- 세로·가로 모두 지원하며, 가로에서는 로비와 플레이 화면이 넓은 화면에 맞춰 다시 배치됩니다.
