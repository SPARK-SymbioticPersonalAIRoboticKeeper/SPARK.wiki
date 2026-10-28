# spark_transport — MCP 연결과 Windows 실행

[SPARK 소개](Home) · [설치 시작하기](Getting-Started) · [전체 설치 매뉴얼](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/TRANSPORT.md)

## 1. 목적

**spark_transport**는 Windows에서 Model Context Protocol(MCP) 서버를 실행하며, ChatGPT Plugin을 OpenAI Secure MCP Tunnel로 연결합니다. 실제 작업은 사용자가 허용한 Root 및 도구별 권한을 확인한 뒤 수행합니다.

~~~mermaid
flowchart LR
    P["ChatGPT Plugin"] <-->|"MCP"| T["Secure MCP Tunnel"]
    T <-->|"인증"| S["spark_transport"]
    S --> A["Access Token + Allowed Roots"]
    A --> F["Windows 파일 · 명령"]
~~~

## 2. 구성과 기능

| 구성 | 역할 |
|---|---|
| MCP Endpoint | 요청 수신과 도구 호출 |
| MCP Access Token | SPARK 서버의 Bearer 인증 |
| Runtime API key | Tunnel Client의 OpenAI 인증 |
| Allowed Roots | 파일과 명령에 대한 R/W/X 권한 |
| Operation Ledger | 실행 결과와 진행 상태 관리 |

**두 인증정보는 서로 다른 목적으로 사용합니다.** Runtime API key를 MCP 연결 인증란에 사용하거나 Access Token을 Tunnel Client 설정으로 사용하지 마십시오.

## 3. 도구

| 도구 | 목적 |
|---|---|
| `list_directory` | 폴더 항목 조회 |
| `read_file` | UTF-8 파일 읽기 |
| `create_file` | 새 파일 생성 |
| `write_file` | 기존 파일 교체 |
| `modify_file` | 지정 문자열 정확히 1회 변경 |
| `create_directory` | 폴더 생성 |
| `copy_path` | 파일·폴더 복사 |
| `move_path` | 이동·이름 변경 |
| `delete_path` | Windows 휴지통 이동 |
| `run_command` | 비관리자 명령 |

## 4. 처음 설치하기

1. [설치 시작하기](Getting-Started)에서 Windows·Git·Node.js·ChatGPT Workspace 권한을 확인합니다.
2. OpenAI Platform에서 Tunnel ID와 Runtime API key를 준비합니다.
3. [설치 매뉴얼](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/TRANSPORT.md)대로 Public 소스를 Clone하고 개인 설정을 초기화합니다.
4. Allowed Root, Tunnel ID, Access Token을 확인하고 로컬 MCP와 Tunnel을 시작합니다.
5. ChatGPT Plugins의 지원되는 인증 방식으로 연결합니다.
6. 테스트용 폴더에 대해 실제 CRUD·명령 Smoke Test를 수행합니다.

## 5. 읽기 전용 점검

SPARK 루트에서 실행합니다.

~~~powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 --help
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 status
npm --prefix out run test:protocol
~~~

| 결과 | 대응 |
|---|---|
| MCP·Tunnel 상태 정상 | ChatGPT Plugin의 도구 검색과 실제 호출로 진행 |
| 연결 준비 안 됨 | Tunnel ID·권한·Access Token 구분을 확인 |
| 401 Unauthorized | 인증 방식을 확인하되 서버 인증을 임의로 해제하지 않음 |
| 도구 0개 | Plugin 검색과 권한·서버 상태를 각각 진단 |

[전체 설치·클릭 화면·Smoke Test·FAQ](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/TRANSPORT.md)
