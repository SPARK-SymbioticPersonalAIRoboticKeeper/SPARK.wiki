# SPARK 품질 게이트

SPARK는 **소스가 재현 가능하다**는 판단과 **외부 서비스에서 기능이 실제 수행된다**는 판단을 분리합니다. 6.5 문서 개정은 새 Git Clone의 설치 재현, 네 모듈 매뉴얼·소스 대조, Wiki 동기화 및 공개 자료 보안 검사를 추가로 요구합니다. 구체적인 빌드별 결과와 최신 실행 증거는 [ARCH QGate](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/ARCH_QGate.md)를 참조하십시오.

| 검증 종류 | 확인할 증거 |
|---|---|
| 소스·형식 | Node 테스트·PowerShell 파서·JSON·링크·라이선스 |
| 새 환경 설치 | 새로운 PowerShell에서 Clone·Init·설정·시작·복구 |
| MCP 연결 | Tunnel 연결·인증·10개 도구의 실제 호출 |
| Windows UI | Theme 표시·CDP 연결·사용자 입력 보존 |
| 대화 Backup | 파일 존재·원본 구조·SHA-256·최신 턴 완료 |
| CII | Request Prefix 결합, Send Gate, Display Mask, 실제 송신 경로 |
| Public 보안 | Private 이력·개인 자료 제외, 검증된 공개 스냅샷 |
| GitHub CI | Windows·Ubuntu 자동 회귀 |

정상적인 서비스 Health가 원격 MCP 도구 호출 성공을 대신하지는 않습니다. 공개 소개 문서에는 임시 테스트 횟수를 복사하지 않으며, QGate에서 테스트 수행 시점·환경·범위를 확인합니다.
