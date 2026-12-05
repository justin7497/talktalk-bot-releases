# talktalk-bot-releases

하트링크 톡톡봇(`com.heartlink.talktalkbot`)의 **설치 파일·자동 업데이트 배포용** 공개 저장소입니다.

- `version.json` — 앱이 실행할 때 읽는 최신 버전 정보 (`versionCode`, `versionName`, `apkUrl`, `releaseNotes`)
- Releases — 버전별 APK (`talktalk-bot.apk`)

소스코드와 민감정보는 올리지 않습니다. 앱은 인증 없이 HTTPS로 이 두 가지만 내려받습니다.

## 업데이트 배포 절차

1. `app/build.gradle.kts`의 versionCode + 1, versionName 갱신 후 `./gradlew testDebugUnitTest assembleDebug`
2. GitHub Release 생성 — 태그 `v<versionName>`, 에셋 이름 `talktalk-bot.apk`
3. `version.json` 갱신 후 main에 커밋 (마지막에 올려야 앱이 깨진 주소를 보지 않습니다)

앱은 `versionCode`만 비교합니다. versionName은 표시용입니다.

- 최신 버전 정보: https://raw.githubusercontent.com/justin7497/talktalk-bot-releases/main/version.json
- 서명: 디버그 키(`~/.android/debug.keystore`)로 서명된 APK입니다. 덮어 설치하면 매장 목록·멘트·설정이 유지됩니다.
