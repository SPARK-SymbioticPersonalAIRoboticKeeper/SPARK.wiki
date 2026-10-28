# spark_ui — Windows ChatGPT 화면과 상태 관측

[SPARK 소개](Home) · [전체 사용 가이드](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/UI.md)

## 1. 목적

**spark_ui**는 Chrome DevTools Protocol(CDP)을 이용해 Windows ChatGPT 앱의 Theme를 적용하고 Model·Effort·메시지 흐름을 구분해 표시합니다.

| 기능 | 역할 |
|---|---|
| Theme | 색상·본문 폭·줄바꿈·화면 구성 |
| Route Monitor | Model/Effort와 상태 출처 확인 |
| Current / Last Good | 최신 관측과 마지막 유효 기록 분리 |
| Message Flow | UI·React·CDP 등 출처별 관측 구분 |
| Metadata Recording | 사용자의 Record/Stop으로 선택적 기록 |
| Tray / AutoStart | Windows 로그인 세션의 실행·상태 관리 |

## 2. 구성

~~~mermaid
flowchart LR
    App["Windows ChatGPT 앱"] <-->|"CDP"| CDP["spark_ui Watcher"]
    CDP --> Theme["Theme"]
    CDP --> Route["Route Monitor"]
    Route --> Current["Current"]
    Route --> Good["Last Good"]
~~~

## 3. 설정과 확인

SPARK 루트의 PowerShell에서 실행합니다.

~~~powershell
npm --prefix out run chatgpt-ui:validate
node mod/spark_ui/src/cli.mjs validate --theme mod/spark_ui/config/dark-red-theme.json
node mod/spark_ui/src/cli.mjs probe --json
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 status
~~~

| 명령 | 판정 |
|---|---|
| `validate` | Theme JSON과 CSS 컴파일 검증 |
| `probe` | ChatGPT CDP 연결 대상 탐색 |
| `status` | 실행 중인 SPARK 소유 프로세스 상태 |
| `apply` / `restore` | **실제 화면 변경** 명령; 복구 준비 후 사용 |

## 4. 관측값 해석

| 정보 | 해석 |
|---|---|
| Selected Model / Effort | 화면에서 선택한 설정 |
| Resolved Model / Effort | 실제 응답 메타데이터에서 관측한 정보 |
| Current | 최신 응답 기준 관측 |
| Last Good | 마지막으로 관측한 유효 기록 |
| Not Observed | 실제 값이 확인되지 않음 |

`finished_successfully`는 응답 완료를 뜻하며 Resolved Effort의 근거가 아닙니다. CDP의 한 단계에서 확인된 메시지를 서버 수신 성공이라고 단정하지 않습니다.

[Theme·Route Monitor·Tray·AutoStart 상세 가이드](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/UI.md)
