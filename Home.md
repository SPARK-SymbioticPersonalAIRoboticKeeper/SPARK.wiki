# SPARK
### Symbiotic Personal AI Robotic Keeper

![SPARK 로고](spark_icon2.png)

**ChatGPT와 Windows 작업 환경을 안전하게 연결하는 모듈형 오픈소스 프로젝트**

SPARK는 Model Context Protocol(MCP)을 통한 로컬 도구 실행, Windows ChatGPT 앱의 화면 개선, 대화 Backup·Viewer, Custom Instruction Injector(CII)를 제공합니다. 네 모듈은 역할이 구분되어 있으며 공통 Windows Launcher로 관리할 수 있습니다.

## 1. SPARK 한눈에 보기

~~~mermaid
flowchart LR
    subgraph Chat["ChatGPT"]
       Plugin["ChatGPT Plugin"]
       Desktop["Windows ChatGPT 앱"]
    end
    Tunnel["Secure MCP Tunnel"]
    subgraph PC["Windows PC · SPARK"]
       T["spark_transport<br/>MCP 도구"]
       U["spark_ui<br/>화면 · 메타데이터"]
       L["spark_log<br/>Backup · Viewer"]
       C["spark_cii<br/>Instruction"]
       Work["허가된 파일·명령"]
    end
    Plugin <-->|"MCP"| Tunnel <-->|"암호화 연결"| T
    T --> Work
    U <-->|"CDP"| Desktop
    L <-->|"대화 데이터"| Desktop
    C <-->|"CDP"| Desktop
~~~

| 모듈 | 주요 기능 | Wiki 가이드 | 소스 매뉴얼 |
|---|---|---|---|
| **spark_transport** | Secure MCP Tunnel, MCP 도구, 접근 권한 | [spark_transport](spark_transport) | [전체 설치](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/TRANSPORT.md) |
| **spark_ui** | Windows ChatGPT 테마·Route Monitor | [spark_ui](spark_ui) | [사용 가이드](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/UI.md) |
| **spark_log** | 대화 Backup와 Offline Viewer | [spark_log](spark_log) | [사용 가이드](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/LOG.md) |
| **spark_cii** | Instruction Prefix와 화면 표시 분리 | [spark_cii](spark_cii) | [사용 가이드](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/CII.md) |

## 2. 어떤 문서부터 읽어야 합니까?

| 하고 싶은 일 | 먼저 열 문서 |
|---|---|
| SPARK를 처음 설치하기 | **[설치 시작하기](Getting-Started)** 및 [새 PC·에이전트 인계 문서](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/COLD_START.md) |
| MCP 연결·인증·툴 호출에 문제가 있을 때 | [spark_transport](spark_transport) |
| Windows ChatGPT 화면·모델·Effort 패널을 수정할 때 | [spark_ui](spark_ui) |
| ChatGPT 대화를 Backup하거나 Viewer로 볼 때 | [spark_log](spark_log) |
| 사용자 메시지의 Instruction Prefix를 관리할 때 | [spark_cii](spark_cii) |
| 다른 에이전트에게 구조를 설명하거나 코드에 기여할 때 | [아키텍처](Architecture) |
| 릴리스 범위·안전 기준을 확인할 때 | [릴리스 정책](Release) |

## 3. 시작 전 알아둘 구성 요소

| 명칭 | 의미 |
|---|---|
| **Windows ChatGPT 앱** | spark_ui·spark_log·spark_cii가 대상으로 삼는 데스크톱 환경 |
| **ChatGPT Plugins 관리 화면** | 사용자 Workspace에 spark_transport의 MCP 서버 연결을 설정하는 화면 |
| **Secure MCP Tunnel** | ChatGPT Plugin과 로컬 Windows MCP 서버 사이 연결 |
| **MCP Access Token** | spark_transport 서버 호출 인증 |
| **Runtime API key** | Windows Tunnel Client의 OpenAI 인증 |

처음 사용하신다면 **[설치 시작하기](Getting-Started)**에서 소스 준비부터 도구 검증까지 순서대로 진행하십시오.

## 4. 설계·코드·기여

- [아키텍처](Architecture) — 네 모듈의 책임과 경계
- [품질 게이트](Architecture-QGate) — 검증 방법과 결과의 관리 위치
- [릴리스](Release) — 버전과 게시 절차
- [SPARK Public 소스](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK)
- [GitHub Issues](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/issues)

**SPARK 0.0.2**의 기준 자료는 Public 소스와 연결된 모듈 매뉴얼입니다. 임시 실행 상태·시험 횟수는 Wiki 소개에 중복 기록하지 않습니다.
