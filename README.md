# 오르빗 대시 (Orbit Dash)

`오르빗 대시` 미니앱을 안드로이드 앱(WebView)으로 감싼 프로젝트입니다.

- 게임 본체: `app/src/main/assets/index.html` (단일 HTML, 외부 CDN·이미지·폰트 요청 없음)
- 앱: 전체 화면 WebView, 가로·세로 모두 지원(`android:screenOrientation="sensor"`)
- 회전해도 WebView가 다시 로드되지 않습니다(`configChanges`에 `orientation|screenSize|screenLayout|keyboardHidden|smallestScreenSize|uiMode|navigation`).
- 패키지 `com.jaeyeong.orbitdash`, 앱 이름 `오르빗 대시`, WebView 배경 `#0A0E27`
- 빌드: GitHub Actions `Build APK` 워크플로우가 `app-debug.apk`를 아티팩트로 올리고, 같은 APK를 `release/orbit-dash.apk`로 저장소에 커밋합니다.

## 설치 파일

`release/orbit-dash.apk`

## 플레이

- 화면을 꾹 누르면 가까운 행성에 붙어 느리게 대기하고, 손가락을 당기면 반대로 조준합니다. 프리즘 근처에서는 조준선이 자석처럼 붙습니다.
- 톡 떼면 위로 자동 발사되어 프리즘을 부수며 점수를 쌓습니다. 콤보 5에서 FEVER.
- HUD의 🔊 로 소리를 끄고 켜고, 🎨 로 테마를 바꿉니다. 고른 테마는 기기에 저장됩니다.
- 세로·가로 모두 지원하며, 가로에서는 넓은 화면에 맞춰 조준선과 궤도가 다시 계산됩니다.
