# SPARK 아키텍처

**SPARK 0.0.2**는 Windows ChatGPT 앱 통합과 MCP 서버 작업을 구분하는 네 모듈 구조입니다. 설계의 상세 Source of Truth(SSOT)는 [ARCH.md](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/ARCH.md)입니다.

## 1. 시스템 컨텍스트

~~~mermaid
flowchart LR
  Plugin["ChatGPT Plugin"] <-->|MCP| Tunnel["Secure MCP Tunnel"]
  Tunnel <--> T["spark_transport"]
  T --> Policy["인증·Root 권한"]
  Policy --> Files["Windows 작업"]
  App["Windows ChatGPT 앱"] <-->|CDP| U["spark_ui"]
  App <-->|CDP| C["spark_cii"]
  App <-->|대화| L["spark_log"]
~~~

## 2. 모듈의 책임

| 모듈 | 계약 | 코드 |
|---|---|---|
| **spark_transport** | 인증된 MCP 요청의 정책 검증 및 로컬 파일·명령 작업 | [소스](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/tree/main/mod/spark_transport) |
| **spark_ui** | Theme·상태 관측·시각화; 실제 앱 데이터와 추정값 구분 | [소스](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/tree/main/mod/spark_ui) |
| **spark_log** | 대화 원본 Backup과 읽기 전용 Viewer | [소스](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/tree/main/mod/spark_log) |
| **spark_cii** | 송신 경계 Prefix 결합, Send Gate, Display Mask | [소스](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/tree/main/mod/spark_cii) |

## 3. 데이터와 신뢰 경계

| 경계 | 설계 의도 |
|---|---|
| ChatGPT Plugin ↔ Tunnel | Workspace 권한·별도 인증 |
| Tunnel ↔ spark_transport | 로컬 MCP Endpoint 접근 및 Bearer 검증 |
| spark_transport ↔ Windows 파일·명령 | Allowed Root와 R/W/X 권한 |
| Windows ChatGPT ↔ spark_ui | CDP 관측·표시 |
| Windows ChatGPT ↔ spark_cii | Renderer 요청 객체의 Prefix 결합 |
| Windows ChatGPT ↔ spark_log | 대화 원본의 선택적 Backup |

**spark_ui에서 메시지가 보인 사실**, **spark_cii에서 로컬 Prefix 결합에 성공한 사실**, **원격 서버가 이를 수신한 사실**은 별개의 증거입니다. 정확한 단계 정의는 [ARCH `29](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/ARCH.md)를 참조하십시오.

## 4. 구현 가이드

- [spark_transport](spark_transport) — MCP 실행·보안
- [spark_ui](spark_ui) — CDP Theme·진단
- [spark_log](spark_log) — JSONL와 Viewer
- [spark_cii](spark_cii) — Instruction Request Boundary
- [QGate](Architecture-QGate) — 검증·릴리스 기준
