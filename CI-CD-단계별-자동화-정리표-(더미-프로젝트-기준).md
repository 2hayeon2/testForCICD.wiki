| 단계 | 분류 (CI/CD) | 설정 위치 | 사용 툴 | 자동화 방법 | 수동 시 번거로움 | 더미 프로젝트로 가능 여부 |
|------|--------------|-----------|---------|--------------|-------------------|----------------------------|
| 1. Git 변경 감지 및 트리거 | CI | Jenkins | Jenkins | Git webhook or Poll SCM | 매번 수동 실행 | ✅ 가능 |
| 2. 의존성 설치 (`bundle install`, `pod install`) | CI | Jenkins / Fastlane | Shell or Fastlane (`sh`) | `sh "bundle install && pod install"` | 터미널에서 수동 실행 | ✅ 가능 |
| 3. Build Number 증가 | CI | Fastlane | Fastlane (`increment_build_number`) | `increment_build_number(xcodeproj: "...")` | Xcode 수동 수정 | ✅ 가능 |
| 4. Lint 검사 | CI | Fastlane | Fastlane (`sh`) | `sh("swiftlint")` | 터미널 수동 실행 | ✅ 가능 |
| 5. 유닛 테스트 실행 | CI | Fastlane | Fastlane (`run_tests`) | `run_tests(scheme: "...")` | Xcode에서 수동 실행 | ✅ 가능 |
| 6. 빌드 (.ipa 생성) | CI / CD | Fastlane | Fastlane (`build_app`) | `build_app(scheme: "...")` | Xcode 아카이브/Export 수동 반복 | ✅ 가능 |
| 7. 인증서 관리 | CD | Fastlane | Fastlane (`match`) | `match(type: "development")` | Apple Dev Center에서 다운로드 + Xcode 등록 | ❌ 불가능 |
| 8. TestFlight 업로드 | CD | Fastlane | Fastlane (`pilot`) | `pilot(...)` | Xcode Organizer → 수동 업로드 | ❌ 불가능 |
| 9. App Store 배포 | CD | Fastlane | Fastlane (`deliver`) | `deliver(...)` | Xcode or Transporter 수동 업로드 | ❌ 불가능 |
| 10. Slack 알림 | CI / CD | Fastlane | Fastlane (`slack`) | `slack(message: "...")` | 수동 커뮤니케이션 | ✅ 가능 |
| 11. Jenkins에서 주기적 실행 | CI / CD | Jenkins | Jenkins Schedule | "Build periodically" (`H 4 * * *`) | 매번 수동 실행 | ✅ 가능 |
