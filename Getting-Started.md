# Getting Started — SPARK 0.0.2

## 1. Transport 연결

Windows에서 Node.js(권장 24)와 Tunnel 실행 클라이언트를 준비하고, SPARK 소스를 가져옵니다.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 --help
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 init
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 status
```

`init` 이후 비공개 사용자 설정에서 `allowedRoot`와 Tunnel ID를 확인하고, 별도 보관된 Bearer 및 Tunnel 인증정보로 인증합니다. ChatGPT Custom MCP App에는 로컬 주소가 아닌 **HTTPS Tunnel URL + Bearer 인증**을 등록합니다. **[Transport 자세히](Transport)**

## 2. UI 테마와 Metadata

`mod/spark_ui/config/dark-red-theme.json`을 수정하고 아래 명령으로 검증합니다.

```powershell
npm --prefix out run chatgpt-ui:validate
```

창 너비에 따른 본문 wrapping, 송신/수신 model/effort, Current/Last Good와 녹화 설정은 **[UI](UI)**를 확인하십시오. 실제 UI 적용/재시작은 활성 ChatGPT 세션에 영향을 주므로 승인된 때만 실행합니다.

## 3. Chat Log

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 chatlog -Help
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 chatlog -b
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 chatlog -v
```

영속 백업은 Windows 사용자별 애플리케이션 데이터 영역에 보존하며, Archive는 요청 및 SHA-256 확인 후에만 실행합니다. **[Log](Log)**

## 4. CII

CII는 Windows Electron 채팅의 `startCompletionStream` 요청 객체에 지침을 결합하는 상주 watcher입니다. 설정 원문은 별도의 개인 데이터 영역에 보관합니다.

```powershell
node mod/spark_cii/src/cli.mjs validate
node mod/spark_cii/src/cli.mjs probe --json
node mod/spark_cii/src/cli.mjs audit --tail 100 --json
```

`EGRESS_BOUNDARY_ARMED_UNVERIFIED`는 주입 장치 설치 상태일 뿐 실제 송신 성공을 뜻하지 않습니다. Send/Enter 차단 정책과 화면 마스킹 제한은 **[CII](CII)** 문서를 확인하십시오.

## 품질·한계

정적 소스 및 CI 성공은 모든 GUI/CDP/음성 전송 E2E 성공을 의미하지 않습니다. [Architecture QGate](Architecture-QGate)에서 항목별 상태를 확인하십시오.
