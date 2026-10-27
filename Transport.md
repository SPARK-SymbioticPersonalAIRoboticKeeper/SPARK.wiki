# 1. Transport — SPARK 0.0.2

**소스:** `mod/spark_transport/` · **프로토콜:** MCP `2026-07-28` · **실행 진입점:** `out/SPARK.ps1`

## 1.1. 연결 구조

```text
ChatGPT Custom MCP App
  → OpenAI Secure MCP Tunnel
  → http://127.0.0.1:8765/mcp
  → SPARK Transport (Bearer 인증)
  → 승인된 allowedRoot의 파일·프로세스 기능
```

SPARK는 로컬 loopback에서 표준 MCP를 제공합니다. 외부 ChatGPT 연결에는 Tunnel의 HTTPS URL을 사용하며, 로컬 `127.0.0.1` 주소를 Custom App URL로 직접 입력하지 않습니다. 모델 API 로그인과 MCP Bearer 인증은 서로 다른 문제입니다.

## 1.2. 설치와 연결

1. Node.js 20 이상(권장 24) 및 공식 Tunnel 실행 도구를 준비합니다. 다운로드된 실행 바이너리는 Public Git에 포함되지 않습니다.
2. `out/SPARK.ps1 init`으로 개인 설정과 Access Token을 초기화합니다. 기존 사용자 설정을 임의 덮어쓰지 않습니다.
3. 비공개 Transport 설정의 `transport.allowedRoot` 및 권한 `R/W/X`, `tunnel.id`를 확인합니다. 공개 예시는 `mod/spark_transport/config/spark.example.json`입니다.
4. 별도 보호된 MCP Bearer Token과 Tunnel 인증 키를 사용합니다. 값은 Git, 문서, 로그에 넣지 않습니다.
5. ChatGPT의 지원되는 Custom MCP App에 Tunnel HTTPS URL과 Bearer 방식으로 연결합니다. 인증 값은 공개 URL에 포함하지 않습니다.
6. `out/SPARK.ps1 status`에서 Transport의 Bearer health와 Tunnel `identity=verified`, `control-plane=ok`를 별도로 확인합니다.

## 1.3. PowerShell 명령

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 --help
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 init
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 start
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 start -SkipChatGPTUi
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 status
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 stop
```

`start`, `stop`, `restart`, `validate` 중 일부는 활성 프로세스·사용자 세션 또는 실파일에 영향을 줄 수 있습니다. 무인자 `out/SPARK.vbs`는 Tray 및 lifecycle을 실행하므로 비간섭 상태 검사에 사용하지 않습니다.

## 1.4. 표준 도구

`list_directory`, `read_file`, `create_file`, `write_file`, `modify_file`, `create_directory`, `copy_path`, `move_path`, `delete_path`, `run_command` 총 10개입니다. 경로 탈출과 symlink/junction 우회 차단, Windows Recycle Bin(영구삭제 fallback 없음), 수신 Bearer 검증, 변경 전 복구 스냅샷을 제공합니다. 단, `cwd` 제한은 OS 수준의 명령 샌드박스와 동일하지 않습니다.

## 1.5. 영속/임시 경계

| 종류 | 저장 경로 | 취급 |
|---|---|---|
| 사용자별 Tunnel·Transport 설정 | 비공개 사용자 설정 | 영속 |
| Access/API/SSH 자격증명 | 별도 보호된 비공개 인증 영역 | 영속 |
| 작업 감사 이력 | Windows 사용자별 애플리케이션 데이터의 감사 영역 | 영속 |
| PAL 자동 복구 스냅샷 | 생성하지 않음 | 소스 복원은 Git 기준선 사용 |
| PID, 현재 실행 식별·Tray/Transport 진단 | `log/system/` | 임시, 삭제 가능 |

구 데몬 종료 후 최신 감사 이력을 외부 사용자 데이터 저장소로 옮겨 SHA-256을 검증했습니다. 레거시 PAL 스냅샷과 로그 안의 과거 감사 디렉터리를 Windows 휴지통으로 정리했고, 새로운 Transport 시작 뒤에도 재생성되지 않았습니다. Git 미관리 파일을 Git으로 복원할 수 있다고 주장하지 않으며 별도 사전 승인 없이 파괴적 변경을 지시하지 않습니다.

## 1.6. 0.0.2 기준선의 비간섭 검증

Transport는 CII가 연결한 ChatGPT 렌더러와 **별도의** 로컬 MCP 서비스입니다. CII 요청 객체 후킹·UI DisplayMask는 Transport의 열 가지 도구, Bearer 인증, 허용 루트, Tunnel identity, Windows Recycle Bin 실행 경계를 변경하지 않습니다.

정적 통합 검사는 `npm --prefix out test`, 런타임 상태는 `out/SPARK.ps1 status`로 확인합니다. 건강한 Tunnel과 Transport만으로 CII Prefix의 서버 수신을 입증할 수 없으며, CII `healthy=false`만으로 MCP Transport 장애라고 판정할 수 없습니다.

## 1.7. 검증과 장애 대응

안전한 정적 테스트: `npm --prefix out test`. Windows 실제 휴지통·UI/ChatGPT 앱 조작 E2E는 별도 허가 아래 검증합니다. `identity=verified`는 Tunnel, `healthy=True`는 Transport 각각의 근거이며 한쪽만으로 전체 기능을 판정하지 않습니다. 최신 품질 상태는 [Architecture QGate](Architecture-QGate), 내부 설계는 [Architecture](Architecture)에 있습니다.

**원본:** [SPARK 0.0.2 TRANSPORT.md](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/TRANSPORT.md).

## Windows 사용성·자동 시작 — 6.3

Explorer에서 `.ps1`을 "PowerShell로 실행"하면 무인수 시작을 요청합니다. 가장 안정적인 더블클릭 진입점은 `out/SPARK.vbs`이며, 명시적 `--help`는 서비스를 시작하지 않습니다. 아래는 사용자별 로그인 시 자동 시작 설정입니다.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 autostart on
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 autostart off
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 autostart status
```

AutoStart는 현재 사용자 Windows 로그인 뒤의 Startup 바로가기입니다. **로그인 전에 GUI Tray가 실행된다고 보장하지 않으며 실제 Windows 재부팅 테스트는 별도입니다.** 중복 클릭은 Start/Restart 요청을 직렬화합니다. Tray Stop 후에도 Tray는 남아 있고, 재실행은 Transport/Tunnel, ChatGPT 테마 UI, CII를 복구합니다. 설정 충돌이나 권한 오류는 기존 사용자 설정을 덮어쓰지 않습니다.
