# Harue Korean

**상태:** iOS·Android 오프라인 학습 앱 소스와 검증 자료 보유. 스토어 출시 및 iOS 실기기 검증은 확인되지 않음.

## 문제와 접근

여행 한국어를 연결이 불안정한 환경에서도 학습할 수 있도록 단어·문장 카드, 발음, 복습, 퀴즈를 기기 안에서 처리하도록 구성했습니다.

## 확인된 구현

- iOS SwiftUI와 Android Kotlin/Jetpack Compose 소스가 있습니다. 각 앱은 4개 범주의 단어 80개와 문장 80개, 총 160개 카드를 포함합니다.
- iOS는 `UserDefaults`, Android는 `SharedPreferences`에 학습 진행 상태를 저장합니다. 학습 콘텐츠는 번들 JSON과 이미지로 제공합니다.
- 한국어 음성은 기기의 텍스트 음성 변환 기능을 사용하며, 실제 오프라인 음성 재생은 기기에 설치된 한국어 음성에 따라 달라집니다.
- iOS 소스·프로젝트 파일·콘텐츠 검사 결과가 있습니다. Android README에는 디버그 APK 및 릴리스 AAB 빌드 방법이 기록되어 있습니다.

## 경계

이 앱은 **런타임 LLM 앱이 아닙니다.** AI 콘텐츠 생성·개인화 효과를 구현 성과로 주장하지 않습니다. iOS 원본 README는 초기 전달 당시 전체 Xcode 및 실기기 실행을 검증하지 못했다고 명시합니다. Android 스토어 등록, 서명된 배포 파일, 공개 출시도 확인되지 않았습니다.

**근거 산출물:** `HarueKorean-beta-source.zip`, `HarueKorean/README.md`, `HarueKoreanAndroid/README.md`.
