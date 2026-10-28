# spark_log — Conversation Backup 및 Viewer

[SPARK 소개](Home) · [전체 사용 가이드](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/LOG.md)

## 1. 목적

**spark_log**는 ChatGPT 대화의 원본 보존을 위한 **Backup**과 로컬 열람을 위한 **Viewer**를 제공합니다. Backup 파일과 표시용 데이터는 별개입니다.

~~~mermaid
flowchart LR
    Chat["ChatGPT 대화"] --> Backup["spark_log Backup"]
    Backup --> File[("원본 JSONL")]
    File --> Viewer["spark_log Viewer"]
    Viewer --> Browser["로컬 브라우저"]
~~~

## 2. 기능

| 기능 | 입력 | 결과 |
|---|---|---|
| Backup | 선택한 Chat/Work 대화 | 원본 JSONL과 무결성 정보 |
| Viewer | 저장된 JSON/JSONL | 읽기 전용 표시 |
| Archive | 사용자가 승인한 완료된 Backup | 별도의 선택적 Archive |

## 3. 사용

SPARK 루트에서 실행합니다.

~~~powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 chatlog --help
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 chatlog -b
powershell.exe -NoProfile -ExecutionPolicy Bypass -File out\SPARK.ps1 chatlog -v
~~~

| 명령 | 동작 |
|---|---|
| `chatlog -b` | Backup GUI |
| `chatlog -b -Title "..." -OutputDirectory "..."` | 대화 제목과 기존 출력 폴더를 지정한 Backup |
| `chatlog -v` | Viewer GUI |
| `chatlog -v -InputFile "..."` | 해당 파일 열기 |

## 4. 원본 보존과 복구

1. 저장할 대화와 사용자 승인 폴더를 확인합니다.
2. 실제 생성된 JSONL과 SHA-256 무결성을 확인합니다.
3. 마지막 Assistant 답변이 완료된 스냅샷인지 확인합니다.
4. Archive는 Backup 검증 후 명시적으로 선택할 때만 실행합니다.
5. Viewer에서 재현되지 않는 Widget이 있어도 원본 정의와 메시지 데이터를 수정하지 않습니다.

Viewer에서 Code·Writing·Dynamic Widget을 렌더링하는 동작과 원본 데이터 보존은 구분됩니다.

[Backup·Viewer·Archive 자세히 보기](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/LOG.md)
