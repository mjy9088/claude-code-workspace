# claude-code-workspace

Claude Code 에이전트가 작업하는 워크스페이스 저장소입니다.

## 에이전트 작업 가이드

### Orphan Branch와 PR 제한사항

Claude Code(및 Codex 등 유사 에이전트)가 빈 저장소나 새 환경에서 세션을 시작하면, 기존 브랜치와 공통 조상(common ancestor)이 없는 **orphan branch** 상태가 될 수 있습니다.

**orphan branch에서 PR을 만들면 발생하는 문제:**

- base 브랜치와 공통 커밋 이력이 없어 **diff가 비정상적**으로 표시됨 (base의 모든 파일 삭제 + orphan의 모든 파일 추가)
- GitHub Web UI에서 `"There isn't anything to compare"` 에러가 발생할 수 있음
- 코드 리뷰가 사실상 불가능

**권장 절차:**

1. 에이전트가 orphan branch에서 작업한 경우, PR을 직접 생성하지 않음
2. main(또는 base) 브랜치에서 새 브랜치를 만든 뒤, cherry-pick 또는 파일 복사로 변경사항을 옮겨서 PR 생성
3. main 브랜치가 아직 없는 경우, 사용자가 직접 초기 커밋을 만들어 main을 생성한 후 위 절차를 진행

### 브랜치 규칙

- 에이전트는 지정된 feature 브랜치(`claude/` 접두사)에서만 작업
- main/master에 직접 push 금지
- 브랜치 맥락이 불명확하면 작업 중단 후 사용자에게 확인 요청
