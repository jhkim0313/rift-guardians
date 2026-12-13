# 균열 방어대 (Rift Guardians)

Android 전용 2D 타워 디펜스 첫 번째 플레이 가능 프로토타입.

## 포함된 기능
- 가로 화면 기반 터치 플레이
- 궁수/마법/대포 타워 설치 및 강화
- 몬스터 웨이브, 보스 출현, 골드/성벽 체력, 승패 판정
- HTML5 Canvas 기반 렌더링

## Android 빌드 준비
필요: Node.js LTS, Android Studio, Android SDK.

```bash
npm install
npm install @capacitor/android
npx cap add android
npm run build
npx cap sync android
npx cap open android
```

Android Studio에서 기기를 선택해 실행하거나, Build > Generate Signed Bundle / APK에서 AAB를 생성해.

## 다음 출시 전 필수 작업
1. 실제 기기별 화면비/성능 테스트 및 UI 보정
2. 설정/일시정지/사운드/저장/스테이지 선택 구현
3. 게임 밸런스와 접근성 테스트
4. AdMob 및 Play Billing 공식 SDK 연동
5. 개인정보처리방침, 데이터 보안 양식, 광고/결제 고지 준비
6. Google Play 개발자 계정의 테스트 요건과 심사 정책 충족

현재 버전에는 광고 SDK, 결제, 클라우드 저장, 정식 스토어 등록 기능이 포함되지 않아. 이 ZIP은 첫 번째 게임 프로토타입이며, 매출이나 스토어 승인 자체를 보장하지 않아.
