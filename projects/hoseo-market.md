# 호서마켓

**상태:** 브라우저 시제품 및 요구사항 문서 구현, Android 앱·백엔드는 설계 단계.

## 문제와 접근

학교 중고거래 서비스의 핵심 화면을 사용자가 검토할 수 있도록 단일 HTML 시제품으로 만들고, 강의 요구사항과 실제 동작을 별도 문서로 추적했습니다.

## 확인된 구현

- `public/index.html`에 CSS·JavaScript·SVG를 포함한 단독 실행 시제품이 있습니다.
- 사진 업로드·상품 정보 표시·지도 탭 등 브라우저 흐름의 사용법과 제한을 `docs/요구사항과_검증.md`에 기록했습니다.
- PRD·SRS·백로그·화면 기준·테스트 매트릭스가 있으며 `npm run test:docs`와 `npm run check:docs`는 문서 무결성을 검사합니다.

## 구현과 계획의 경계

Android·Cloudflare 백엔드, DI·경량 헥사고날 구조, 서버 기능 테스트는 설계와 계획입니다. 문서 검사 통과를 앱이나 서버 기능 테스트 통과로 표현하지 않습니다. Git 저장소의 원격 URL은 지정되지 않았습니다.

**근거 산출물:** `hoseo-market` 로컬 Git 저장소의 `README.md`, `public/index.html`, `docs/요구사항과_검증.md`, `docs/design/`.
