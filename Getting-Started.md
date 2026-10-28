# SPARK 설치 시작하기

이 문서는 처음 설치하는 사람과 다른 에이전트가 **기존 대화나 개인 설정을 모르는 상태**에서 설치 경로를 선택할 수 있도록 안내합니다. 새 환경 전체 확인표는 [독립 설치·에이전트 인계](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/COLD_START.md)에서, 실제 모든 단계·버튼·오류 조치는 [spark_transport 설치 매뉴얼](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/TRANSPORT.md)에서 확인할 수 있습니다.

## 1. 사전 준비

| 준비 항목 | 확인 방법 |
|---|---|
| Windows 11 | Windows 설정에서 운영체제 확인 |
| Git | PowerShell의 `git --version` |
| Node.js 20 이상 | `node --version` |
| ChatGPT Workspace | Custom MCP 서버 등록 권한 |
| OpenAI Platform | Secure MCP Tunnel 생성·사용 권한 |
| 작업 폴더 | 기존 시스템 파일과 분리된 사용자 승인 디렉터리 |

ChatGPT Custom MCP 연결을 생성·관리하는 인터페이스와 Windows ChatGPT 앱의 화면 제어는 **서로 다릅니다**. ChatGPT Plugins 연결 UI는 계정·권한에 따라 다를 수 있으므로 [공식 연결 가이드](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)를 기준으로 확인하십시오.

## 2. 설치 흐름

~~~mermaid
flowchart TB
  A["Windows·Git·Node.js 준비"] --> B["OpenAI Tunnel ID·Runtime key"]
  B --> C["Public Git Clone"]
  C --> D["SPARK init + 허용 Root + MCP Access Token"]
  D --> E["MCP 서버 / Tunnel 시작"]
  E --> F["ChatGPT Plugin 설정"]
  F --> G["도구 10개 발견"]
  G --> H["안전한 파일·명령 Smoke Test"]
~~~

## 3. 소스 가져오기

기존 빈 폴더를 파일 탐색기에서 열어 주소 표시줄에 `powershell`을 입력하십시오.

~~~powershell
git clone https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK.git
Set-Location .\SPARK
Test-Path .\out\SPARK.ps1
node -p "require('./out/package.json').version"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 --help
~~~

| 예상 결과 | 조치 |
|---|---|
| `True`, `0.0.2`, 도움말 | 소스 준비 완료 |
| `False` | `out`·`mod`가 있는 저장소 루트로 이동 |
| 버전·Git 오류 | 설치 전제 조건과 저장소 주소 확인 |

**중요:** `out/SPARK.ps1`을 인수 없이 실행하면 실제 서비스를 시작할 수 있습니다. 읽기 전용 도움말에는 반드시 `--help`를 사용하십시오.

## 4. 개인 설정과 실행

1. [spark_transport 가이드](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/TRANSPORT.md)의 **2장**에서 Secure MCP Tunnel과 Runtime API key를 준비합니다.
2. **3장**의 `init`으로 개인 설정과 MCP Access Token을 생성합니다.
3. 실제 허용 Root와 Tunnel ID를 개인 설정에 입력합니다.
4. **4장**의 Backend 시작·상태 확인을 수행합니다.

두 인증정보는 서로 다릅니다. Runtime API key를 MCP Plugin에 입력하거나 Access Token을 Tunnel Client 인증에 사용하지 마십시오.

## 5. Plugin 연결과 검증

1. ChatGPT Plugins에서 사용 가능한 Custom MCP 연결을 생성합니다.
2. Secure MCP Tunnel ID를 선택합니다.
3. SPARK 서버의 고정 Bearer 인증을 실제 화면에서 지원하는지 확인합니다. **호환되지 않으면 인증을 끄지 말고 중단합니다.**
4. Plugin이 노출하는 열 개의 도구를 확인합니다.
5. 테스트용으로 허가한 폴더에서 파일 생성→읽기→수정→재확인과 단순 명령을 실행합니다.

단계별 명령·검증표·기존 Apps 화면 이미지·FAQ: **[spark_transport 설치 매뉴얼](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/TRANSPORT.md)**.

## 6. 추가 모듈

| 작업 | 다음 문서 |
|---|---|
| Windows Theme·Route Monitor | [spark_ui](spark_ui) |
| 대화 Backup·Viewer | [spark_log](spark_log) |
| Instruction Prefix | [spark_cii](spark_cii) |

각 모듈의 실행/검증은 독립적입니다. 모듈 하나가 설치됐다는 것만으로 다른 모듈까지 검증된 것은 아닙니다.
