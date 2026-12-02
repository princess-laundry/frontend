# 사이드포커스 — Android 앱

사이드포커스의 Android 클라이언트입니다. 스마트폰 측면 카메라로 자세를 실시간 판정하고, 공부 세션을 기기에 기록한 뒤 서버로 동기화합니다.

> 프로젝트 전체 소개, 팀원, 시연 영상은 [princess-laundry 조직 페이지](https://github.com/princess-laundry)에 있습니다.
> 건국대학교 2026학년도 2학기 졸업프로젝트 I (3177-003) · 3조 · Android 담당 신보연

## 앱 화면

| 세팅 | 공부 | 리포트 |
| :---: | :---: | :---: |
| <img src="docs/demo/01-setup.png" width="220" alt="세팅 화면"> | <img src="docs/demo/02-study.png" width="220" alt="공부 화면"> | <img src="docs/demo/03-report.png" width="220" alt="리포트 화면"> |
| 측면 구도 가이드, 3초 안정 후 자동 시작 | 현재 자세, 안내 문구, 순수 공부 시간 | 공부 시간, 바른 자세 비율, 자세 흐름 |

| 홈 (실기기) | 통계 | 설정 · 서버 연결 |
| :---: | :---: | :---: |
| <img src="docs/demo/00-home-device.png" width="220" alt="홈 화면"> | <img src="docs/demo/04-statistics.png" width="220" alt="통계 화면"> | <img src="docs/demo/06-server-connected.png" width="220" alt="서버 연결 화면"> |
| 오늘 공부 시간과 바른 자세 비율 | 한국 시간 기준 달력, 날짜별 세션 | 서버 연결 상태, 전송 대기 건수 |

공부 화면과 리포트 캡처는 카메라 없이 실행하는 데모 모드입니다. 데모 기록은 실제 통계와 서버 업로드에서 제외됩니다.

## 주요 기능

| 화면 | 기능 |
| --- | --- |
| 홈 | 오늘의 공부 시간, 바른 자세 비율, 최근 세션, 카메라 없이 체험하는 데모 |
| 세팅 | 카메라 권한 안내, 좌우 카메라 전환, 측면 구도 가이드, 흔들림 감지, 3초 구도 안정 + 카운트다운 후 자동 시작 |
| 공부 | 실시간 자세 판정(바른 자세 / 거북목 / 자리비움), 화면 색·문구·소리·진동 알림, 일시정지/재개/종료 |
| 리포트 | 공부 시간, 바른 자세 비율, 알림 횟수, 시간 순 자세 타임라인, 기록 삭제 |
| 통계 | 바른 자세 비율에 따라 색 농도가 달라지는 달력, 날짜별 세션 목록 |
| 설정 | 알림 소리/진동/끄기, 스켈레톤만 보기, 공부 중 화면 어둡게, 시작 음성 안내, 서버 연결, 전체 데이터 삭제 |

## 앱 내부 동작

```
CameraX (기본 5fps, 최신 프레임만 분석)
  → MediaPipe Pose Landmarker Lite (기기 안에서 추론)
  → Kotlin 자세 판정기 (ai 레포의 판정 모듈과 같은 규칙)
  → 2초 안정화 → 화면 · 알림
  → Room에 자세 구간 저장 (5초마다 임시 저장)
  → 세션 종료 시 WorkManager로 서버 업로드
```

- **카메라**: 밀린 프레임은 버리고 최신 프레임만 분석합니다. 자리비움 중에는 1fps로 낮춥니다. 앱이 백그라운드로 가면 카메라를 멈추고 일시정지합니다.
- **판정 기준값**: 서버에서 받은 기준값 버전(현재 v2, 기울기 15°)을 사용하고, 세션마다 사용한 버전을 함께 저장합니다.
- **기록 복구**: 앱 프로세스가 중단되어도 마지막 임시 저장 시점까지 세션을 복구합니다.
- **오프라인 우선**: 기록은 먼저 기기에 저장되고, 서버에 연결되면 전송합니다. 실패하면 WorkManager가 재시도합니다.
- **서버 인증**: 회원가입 없이 설치 ID로 기기 인증을 하고, 받은 토큰은 Android Keystore로 암호화해 보관합니다.
- **개인정보**: 카메라 프레임과 관절 좌표는 메모리에서만 쓰고 버립니다. 서버에는 시간과 자세 상태만 보냅니다.

## 기술 스택

| 분류 | 사용 기술 |
| --- | --- |
| 언어 · UI | Kotlin, Jetpack Compose (Material 3) |
| 카메라 · 자세 추정 | CameraX 1.4, MediaPipe Tasks Vision 0.10 (Pose Landmarker Lite) |
| 저장 | Room 2.7, SharedPreferences |
| 네트워크 · 동기화 | Retrofit 2.11, OkHttp 4.12, kotlinx.serialization, WorkManager 2.10 |
| 보안 | Android Keystore |
| 테스트 | JUnit, Robolectric, MockWebServer |
| 대상 | Android 8.0(API 26) 이상, target API 35 |

## 프로젝트 구조

```
core/            Android에 의존하지 않는 로직: 자세 안정화, 세션 집계, 일별 통계, 업로드 DTO
app/
  camera/        CameraX 수명주기, MediaPipe 프레임 변환, 센서, 스켈레톤
  data/          Room 세션 저장소, 설정 저장
  sync/          Retrofit API, Keystore 토큰, WorkManager 업로드
  ui/            Compose 화면: 홈 · 세팅 · 공부 · 리포트 · 기록 · 설정
docs/            서버 API 계약, 실기기 확인 항목, 발표 자료 캡처
tools/           Android SDK 설치, 자동 검증 스크립트
```

## 실행 방법

1. JDK 21과 Android SDK 35를 준비합니다.
2. Android Studio에서 이 폴더를 열고 실기기나 에뮬레이터에서 실행합니다.
3. 명령줄로 빌드·테스트하려면 아래 명령을 사용합니다. Windows에서는 `gradlew.bat`을 씁니다.

```
./gradlew :core:test :app:testDebugUnitTest :app:assembleDebug :app:lintDebug
```

- APK 위치: `app/build/outputs/apk/debug/app-debug.apk`
- SDK가 없는 Windows PC: `./tools/bootstrap-android.ps1 -InstallSdk`
- MediaPipe Lite 모델과 Gradle Wrapper는 저장소에 포함되어 있습니다.

서버 없이도 앱을 사용할 수 있습니다. 서버와 연결하려면 **설정 → 개발용 서버 연결**에 서버 주소를 입력합니다. USB로 연결한 실기기는 `http://127.0.0.1:8080`을 사용할 수 있습니다. API 형식은 [백엔드 계약](docs/backend-contract.md)을 참고하세요.

## 테스트와 검증

자동 테스트 39개 통과, Android Lint 오류 0개

- **core 단위 테스트**: 공부/휴식 분리, 시간 역행, 날짜 경계, 가중 비율, 상태 안정화, 구도 카운트다운, API 직렬화
- **MockWebServer 테스트**: 토큰 재발급 한도, 중복 업로드 방지, 400/503 오류 처리, 삭제 요청
- **Robolectric UI 테스트**: 홈 → 기록 → 설정 → 권한 안내 → 데모 → 일시정지/재개 → 종료 → 리포트

서버 연동 확인

- 기기 인증과 판정 기준값 조회가 HTTP 200으로 성공하고, 앱이 기준값 v2를 받았습니다.
- 실기기에서 마친 세션이 기준값 v2로 서버 DB에 저장되었습니다.

<img src="docs/demo/07-server-db.png" alt="서버 DB의 sessions 테이블 조회 결과">

카메라·음성·진동·성능 확인 방법은 [실기기 확인 항목](docs/device-validation.md), 중간 발표 캡처 조건은 [중간 발표용 화면 기록](docs/presentation/2026-11-21/README.md)에 정리했습니다.

## 라이선스

사용한 오픈소스 라이선스는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 있습니다.
