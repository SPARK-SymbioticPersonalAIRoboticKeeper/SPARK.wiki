# SPARK 릴리스와 버전 관리

**제품 버전:** SPARK 0.0.2

## 1. 저장소 구성

| 저장소 | 목적 |
|---|---|
| [SPARK Public](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK) | 배포용 소스·문서·테스트 |
| [SPARK Public Wiki](Home) | 설치·사용·설계 탐색 |
| Private 개발 저장소 | 상세 개발·검토 이력 유지, 공개하지 않음 |

Public 배포 스냅샷은 승인된 소스와 문서만 포함하며 개인 인증정보, 사용자 메시지, Runtime 로그, Private 작업 자료와 개발 커밋 부모 이력을 포함하지 않습니다.

**6.5 저장소 재구성:** 기존 저장소에서 Force Push를 반복하는 것과 기존 GitHub 저장소를 삭제한 후 동일한 이름으로 새 저장소를 만드는 것은 다릅니다. 6.5에서는 삭제 전 백업·조직 권한·GitHub 비Git 데이터 영향을 확인한 후 새 저장소를 생성하는 방법을 기준으로 합니다. 새 저장소의 생성과 첫 Push 자체는 새로운 Activity로 기록될 수 있습니다. 과거 Fork·캐시·메일까지 전부 삭제된다는 보장은 없습니다.

## 2. 소스와 검증

| 확인할 것 | 위치 |
|---|---|
| 프로젝트 목적과 네 모듈 | [Public README](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK) |
| 설치·운영 | [시작하기](Getting-Started) · [독립 설치 검증](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/COLD_START.md) |
| 상세 코드 계약 | [아키텍처](Architecture) |
| 검증 결과·미완료 항목 | [품질 게이트](Architecture-QGate) |
| 릴리스 절차와 복구 정책 | [RELEASE.md](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/RELEASE.md) |

## 3. GitHub Actions

[GitHub Actions](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/actions)는 소스 변경 시 Windows/Ubuntu Node 회귀를 실행합니다. 이 워크플로는 **테스트 용도**이며 사용자 PC에 소프트웨어를 설치하거나 원격 제어하는 배포 명령이 아닙니다. 실패한 과거 Actions 기록과 현재 HEAD의 검증 결과는 구분해야 합니다.

[커밋 이력](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/commits/main) · [전체 릴리스 문서](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/RELEASE.md)
