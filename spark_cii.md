# spark_cii — Custom Instruction Injector

[SPARK 소개](Home) · [전체 사용 가이드](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/CII.md) · [아키텍처](Architecture)

## 1. 목적

**spark_cii**는 Windows ChatGPT 앱의 송신 요청 객체에 사용자 정의 Instruction Prefix를 결합하는 Custom Instruction Injector(CII)입니다. 사용자 입력창과 전송할 데이터, 말풍선의 화면 표시를 구분합니다.

~~~mermaid
flowchart TB
    Input["사용자 원문"] --> Gate["Send Gate"]
    Gate --> CDP["CDP 요청 경계"]
    Prefix["관리형 Prefix"] --> CDP
    CDP --> App["ChatGPT 송신 처리"]
    App --> Display["Display Mask"]
    Display --> Bubble["원문만 표시하는 말풍선"]
~~~

## 2. 모듈 구성

| 구성 | 역할 |
|---|---|
| Request Interceptor | `startCompletionStream`에서 Prefix 결합과 로컬 읽기 검증 |
| Send Gate | 준비되지 않은 인식 가능한 Send/Enter 차단 |
| Display Mask | 사용자 말풍선의 Prefix를 화면에서만 숨김 |
| Watcher | 창·CDP 상태와 브레이크포인트 관리 |
| Audit | 원문을 제외한 단계·상태·오류 기록 |

## 3. 설정과 확인

SPARK 루트에서 실행합니다.

~~~powershell
node mod/spark_cii/src/cli.mjs validate
node mod/spark_cii/src/cli.mjs probe --json
node mod/spark_cii/src/cli.mjs audit --tail 100 --json
powershell.exe -NoProfile -ExecutionPolicy Bypass -File mod/spark_cii/script/spark-cii.ps1 -Action status
~~~

| 결과 | 의미 |
|---|---|
| Prefix 설정 유효 | 개인 UTF-8 Instruction 준비 |
| Gate·Breakpoint 장착 | 인식된 전송 경계의 준비 상태 |
| Prefix Verified · Local | 로컬 요청 객체의 결합과 읽기 검증 |
| 실제 서버 수신 | 별도의 네트워크·서버 증거가 필요 |

## 4. 화면 표시와 저장 데이터

Display Mask는 정확한 Prefix를 **시각적으로** 숨깁니다. 원본 메시지를 삭제하는 기능은 아니므로 Copy·Edit·Export와 서버 데이터까지 변경됐다고 판단하지 않습니다. 입력창의 원문을 유지하며, 지원되지 않는 송신 경로는 완료로 주장하지 않습니다.

[설정·상태·복구·자세한 설계](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/CII.md)
