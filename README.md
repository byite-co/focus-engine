# focus-engine

An on-device engine that measures a learner's inattention and absence using only a phone's front camera.
It has two parts: a native measurement engine that plugs into a Flutter app (Android first) and a pure-logic Kotlin core.

**Status: early development (v0).** The Android capture pipeline, raw feature logging, the log schema, log replay and the ground-truth diff tool exist.
State gates and calibration are not implemented yet. There is no stable API and no published library artifact.

Working documents are in Korean; the Korean part of this page starts at [한국어](#한국어).
Algorithm details live in `docs/focus/` and are not repeated here.

## Data boundary

- Video, image frames and raw landmarks are never written to files, logs or crash reports, and never sent over the network.
- The engine has no `INTERNET` permission. CI inspects the merged manifest on every pull request that touches the engine.
- Unit tests fail if frame or landmark types appear outside the pipeline packages (`DataBoundaryTest`) or if a log record gains a raw array field (`SchemaBoundaryTest`).
- Media files are rejected outside `docs/assets/` by a pre-commit hook and CI.

## What you can reuse

| Path | What it is |
|---|---|
| `core/focus-core/` | Pure Kotlin with no Android or `java.*` imports (enforced by a test). Record schema, deterministic log replay, and `gt-diff`, a CLI that scores a session log against a scripted ground-truth timeline second by second. |
| `android/focus-engine/` | CameraX and MediaPipe Tasks Vision capture pipeline that runs in a camera foreground service with the screen off. Includes the recipe below. |
| `android/spike-r1/` | A small measurement app. It checks whether a camera foreground service keeps receiving frames with the screen off and locked, whether the fps lock holds, and whether frame timestamps convert to `elapsedRealtime`. |

### MediaPipe Tasks Vision without the INTERNET permission

`com.google.mediapipe:tasks-vision` depends on Google's `datatransport` libraries. They add `INTERNET` and `ACCESS_NETWORK_STATE` to the merged manifest, and MediaPipe uses them to send usage statistics.
Excluding the dependency alone makes landmarker creation fail with `NoClassDefFoundError`.
This repository pins `tasks-vision` 1.0.0 and does four things:

1. excludes the `com.google.android.datatransport` group from every configuration,
2. provides eight no-op stubs for the symbols MediaPipe links against, in `android/focus-engine/engine/src/main/java/com/google/android/datatransport/`,
3. removes both permissions in the manifest with `tools:node="remove"`,
4. checks the merged manifest in CI.

The result is checked at build level (merged manifest permissions and dex contents), and the engine runs a landmarker self-check when the service starts.
The analysis, the stub table and the commands to repeat on a version bump are in the section "MediaPipe 원격 통계 로깅 차단" of [`android/focus-engine/README.md`](android/focus-engine/README.md) and in [`RN-002`](docs/research-notes/RN-002-mediapipe-telemetry-and-jitter.md), both in Korean.

## Build and test

JDK 17 or later. The Android modules also need the Android SDK (`platforms;android-37.2`, `build-tools;37.0.0`).

```sh
cd core/focus-core
./gradlew :focus-core:test :gt-diff:test
./gradlew :gt-diff:installDist
gt-diff/build/install/gt-diff/bin/gt-diff \
  --log samples/T2-session.jsonl --gt samples/T2-gt.json --params samples/params.json

cd ../../android/focus-engine
./gradlew :engine:testDebugUnitTest :devapp:assembleDebug
```

Debug APKs of the development app are published as prereleases on the Releases page.

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md).
Licensed under the [Apache License 2.0](LICENSE). Third-party notices are in [NOTICE](NOTICE).

---

## 한국어

스마트폰 전면 카메라 하나로 학습자의 비집중·부재 상태를 측정하는 엔진이다.
Flutter 앱에 붙는 네이티브 측정 엔진(Android 우선)과 순수 로직 코어로 구성된다.
설계 기준선과 검증 규칙은 `docs/focus/`에 있고, 알고리즘 세부는 이 문서에 쓰지 않는다.

## 디렉터리

| 경로 | 용도 |
|---|---|
| `CLAUDE.md` | 세션 공통 규칙. 정본, 수정 범위, 데이터 경계, 시간, 커밋 |
| `CHANGELOG.md` | v0.2.x 설계 변경 기록. 설계 변경은 여기에만 쌓는다 |
| `LICENSE`, `NOTICE` | Apache License 2.0 전문과 제3자 파일 고지(MediaPipe 모델, Gradle Wrapper) |
| `CONTRIBUTING.md` | 외부 기여 안내(영문). 규칙은 `CLAUDE.md` 와 같다 |
| `docs/focus/` | 정본. `spec-v0.2.0.md`(설계 기준선, 동결)와 `v0-plan-and-gt.md`(v0 작업 분해·GT 검증 규칙). 읽기 전용 |
| `docs/research-notes/` | 연구노트 `RN-###-제목.md`. 템플릿은 `RN-000-template.md` |
| `docs/assets/` | 문서용 이미지·영상. 저장소에서 미디어 파일이 허용되는 유일한 위치 |
| `gt/scenarios/` | GT 시나리오 T1~T11 대본 |
| `gt/sessions/` | 실측 세션 로그. git에 올리지 않는다 (`.gitkeep`만 추적) |
| `core/focus-core/` | 순수 로직 코어. Kotlin JVM, Android·java.* 의존 금지 |
| `android/spike-r1/` | 리스크 스파이크 R1. 버리는 코드 |
| `android/focus-engine/` | V0-A/B 측정 엔진. `:engine`(Android 라이브러리, `core/focus-core`를 composite build로 참조)과 `:devapp`(개발용 앱). 지시문 `directives/C-v0ab-raw-features.md` |
| `directives/` | CC 세션 지시문 보관 |
| `tools/hooks/` | git 훅. `pre-commit`이 미디어 파일 규칙을 검사한다 |
| `.github/workflows/guard-media.yml` | push와 PR에서 같은 미디어 규칙을 검사한다 |
| `.claude/settings.json` | Claude Code 세션 시작 시 `core.hooksPath`를 `tools/hooks`로 설정한다 |

## 세션별 수정 범위

- 세션마다 지시문에 적힌 디렉터리만 수정한다. 다른 경로는 읽기 전용이다.
- `docs/focus/`는 동결 상태다. 설계 변경은 `CHANGELOG.md`의 v0.2.x 항목으로만 쌓는다.
- 순수 로직은 `core/focus-core/`에만 둔다.
- 스펙과 지시문·코드가 충돌하면 구현 전에 보고한다.

## 미디어 파일 규칙

`mp4, mov, avi, mkv, jpg, jpeg, png, heic, webp, bmp` 파일은 `docs/assets/` 아래에만 둔다.
다른 경로에 있으면 로컬 pre-commit 훅과 CI(guard-media)가 실패한다.
측정 세션의 녹화물이나 캡처는 저장소에 넣지 않는다.

## hooksPath 설정

Claude Code 클라우드 세션에서는 `.claude/settings.json`의 SessionStart 훅이 `core.hooksPath`를 자동으로 잡는다.
로컬 클론에서는 한 번 실행한다.

```sh
git config core.hooksPath tools/hooks
```
