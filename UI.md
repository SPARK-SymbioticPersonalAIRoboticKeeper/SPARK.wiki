# 2. UI — SPARK 0.0.2

**소스:** `mod/spark_ui/` · **대상:** Windows ChatGPT 앱의 CDP 테마·라우팅 메타데이터 관측

## 2.1. UI 테마 설정과 검증

공개 가능한 설정은 `mod/spark_ui/config/default-theme.json`, `dark-red-theme.json`, `theme.schema.json`에 있습니다. UI 코드는 CDP로 테마를 적용하며 설치된 ChatGPT 바이너리를 변경하지 않습니다.

```powershell
npm --prefix out run chatgpt-ui:validate
node mod/spark_ui/src/cli.mjs validate --theme mod/spark_ui/config/dark-red-theme.json
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 status
```

테마를 수정한 뒤 먼저 schema/CLI 검증을 통과해야 합니다. `start-chatgpt-ui.ps1` 및 `restore-normal.ps1`은 ChatGPT 프로세스를 변경할 수 있으므로 활성 세션의 일반적인 읽기 전용 검사에 실행하지 않습니다.

## 2.2. 화면 폭 반응형 줄바꿈

이전에는 대화 본문이 고정된 약 `48rem` 너비에서 멈추고 창을 넓혀도 좌우 여백이 증가했습니다. `mod/spark_ui/src/theme.mjs`가 생성하는 CSS에서 본문·스크롤 컨테이너가 사용 가능한 창 너비를 반영하도록 수정했습니다. 좁은 화면과 넓은 화면에서 줄바꿈을 재계산하지만, ChatGPT가 DOM을 바꿀 수 있으므로 앱 버전별 실제 GUI 확인과 정적 테스트는 서로 다른 QGate입니다.

## 2.3. GPT 송신·응답 모델/effort 패널

| 패널 항목 | 입증 가능한 의미 |
|---|---|
| 선택 UI Model / Effort | 사용자가 UI에서 선택한 값입니다. 서버 적용 확정값이 아닙니다. |
| 송신 시도 | Send 버튼 또는 Enter 입력 관측 시점이며 서버 수신 증거가 아닙니다. |
| 수신 Model / Resolved Effort | React props·응답 메타데이터 등 식별 가능한 출처에서 관측한 값입니다. |
| Current | 최신 응답의 관측 상태입니다. 미관측이면 추측하지 않습니다. |
| Last Good | 이전 응답에서 실제 값이 관측된 마지막 상태이며 Current와 혼합하지 않습니다. |
| Message status | `finished_successfully`는 응답 완료를 뜻할 뿐 실제 적용 Effort를 증명하지 않습니다. |
| 네트워크/CDP | 관측된 요청/응답·오류만 표시하며 패킷 원문 전체가 아닙니다. |

관련 소스는 `src/route-overlay.mjs`, `route-response-model.mjs`, `route-last-good.mjs`, `route-collector.mjs`입니다. 출처가 없으면 `unavailable/not observed`로 유지하며 모델 이름·effort를 생성하지 않습니다.

## 2.4. Metadata Recording

사용자가 `Record / Stop log`를 명시적으로 선택할 때에만 허용된 모델/effort·상태·메타데이터 필드를 JSONL로 기록합니다. **영속 비공개 경로는 Windows 사용자별 애플리케이션 데이터의 녹화 영역**입니다. 기존 임시 로그 위치에 있던 JSONL 녹화본은 원본 해시 검증 후 사용자 데이터 저장소로 이전했습니다. 메시지 본문, 인증 헤더와 원시 쿠키는 기록하지 않도록 필드를 차단하며, 녹화가 실제 서버 패킷 전체의 관측이라는 주장은 하지 않습니다.

## 2.5. CII와 Route Monitor의 표시 경계

현행 CII 주입은 ProseMirror 입력창을 변경하지 않고 Electron 요청 객체에서 수행합니다. 독립 DisplayMask는 사용자 말풍선의 정확한 Prefix를 시각적으로 숨기며, Route Monitor는 같은 `projectText()`를 사용해 사용자 원문만 표시합니다. 최소화된 패널에 남아 있던 이전 메시지 본문 DOM도 비웁니다. 이 기능은 **복사·편집·내보내기나 저장된 대화에서 Prefix를 제거하지 않습니다.**

현재 구현: `src/route-overlay.mjs`, `src/route-flow.mjs`, `src/route-metadata.mjs`, `src/watch.mjs`. 마스킹 소유권과 CDP 장착 상태는 [CII](CII)에서 확인하십시오.

## 2.6. Tray 안정성

`out/spark/script/spark-tray.ps1`은 Windows Shell 아이콘 등록을 검사합니다. `shell=main` 및 `shell=overflow`는 정상 등록이며, 연속 등록 누락 시에만 제한된 간격으로 다시 등록합니다. Tray 실행 여부와 실제 사용자가 아이콘을 볼 수 있는지는 별도 검증 대상입니다.

**관련 문서:** [Architecture](Architecture)의 UI 및 Tray 설계, [Architecture QGate](Architecture-QGate)의 검증·미확인 항목.

**원본:** [SPARK 0.0.2 UI.md](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/UI.md).

## 6.3 Tray 안정성·AutoStart

SPARK Tray는 독립 supervisor가 감시하여 예기치 않은 PowerShell Tray 종료 후 제한된 간격으로 재실행합니다. Start / Stop / Restart 및 AutoStart ON / OFF를 제공하며 **Stop은 Tray를 종료하지 않습니다.** `Exit Tray`를 사용하면 supervisor도 의도적으로 종료됩니다.

Windows Shell `main` 또는 `overflow`는 모두 아이콘이 등록됐음을 의미합니다. `overflow`라면 사용자 Windows 알림 영역의 숨겨진 아이콘 목록에서 확인할 수 있고, 메인 작업 표시줄 고정 여부는 Windows 설정에 따릅니다.

Windows에서 실제 Tray 프로세스 종료→감시기 자동 재생성, Stop→무인수 PowerShell 시작→UI/CDP/CII 복구를 검사했습니다. 화면에서 아이콘을 직접 클릭한 시험, Windows 재부팅·로그인 시험, CII 메시지 서버 수신은 수행하지 않았습니다.
