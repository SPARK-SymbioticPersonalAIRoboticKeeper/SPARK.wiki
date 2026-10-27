# 3. Log — SPARK 0.0.2

SPARK Log는 **원본 JSONL 백업**과 **오프라인 읽기 전용 Viewer**를 구분합니다. 실제 ChatGPT 인증 세션을 활용하는 백업은 프런트엔드 조작에 영향을 줄 수 있으므로 명시적으로 실행할 때만 사용합니다.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 chatlog -Help
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 chatlog -b
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 chatlog -b -Title "Chat title" -OutputDirectory "C:\Approved\Backups"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 chatlog -v
```

기본 GUI 출력은 Windows 사용자별 애플리케이션 데이터 폴더에 저장합니다. CLI는 명시적인 기존 승인 경로만 사용하며, 일회성 `log/`를 영속 대화 기록용으로 사용하지 않습니다.

## 백업·보안

원본 conversation JSONL과 metadata를 보존하고 SHA-256 무결성 확인 후에만 요청된 `-ArchiveAfterBackup`을 실행합니다. Archive는 별도의 명시 요청이 필요하며 영구 삭제가 아닙니다. 공개 저장소·Wiki에 개인 대화 JSONL, 쿠키, 세션, 인증 키를 넣지 않습니다.

## Viewer 범위

기존 OpenUI 라이브러리로 저장된 CodeBlock·WritingBlock 등 지원 컴포넌트를 표시합니다. 원본 ChatGPT DIL v2 payload와 콜백은 보존하지만, 전체 ChatGPT 위젯/Map/동적 상태를 동일하게 재실행하는 것은 확인되지 않았습니다. Work rollout Viewer는 미지원입니다. [자세한 LOG 아키텍처](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/LOG.md).
