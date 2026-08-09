# 프론트엔드 에이전트 문서 라우팅

이 저장소는 Onbit의 public 프론트엔드 저장소다.

## 항상 먼저 읽을 문서

1. `docs/context/project-overview.md`
2. `docs/fe/overview.md`
3. `docs/fe/conventions.md`
4. `docs/design/README.md`
5. `docs/conventions/common.md`
6. `docs/conventions/testing.md`

## 작업 원칙

- 현재 프론트엔드는 백엔드 수직 기능과 공개 API 계약을 검증하는 데 필요한 범위부터 구현한다.
- 프레임워크와 패키지 관리자를 문서 결정 없이 추가하지 않는다.
- private sibling 저장소나 로컬 절대 경로에 의존하지 않는다.
- 공개 API 변경이 필요하면 백엔드 저장소의 계약 변경과 함께 조율한다.

## GitHub 변경 작업

- Commit, Push, Pull Request, Label, Review, Merge와 Hotfix 작업에서는 개인 전역 Skill `github-change-workflow`를 우선 사용한다.
- Commit 제목은 `docs`, `feat`, `update`, `refactor`, `chore`, `fix`, `hotfix`, `deploy` 중 하나를 사용해 `{type}: {message}` 형식으로 작성한다.
- PR 제목에는 주요 Type 한 개 또는 두 개를 대문자로 표시한다. 예: `[FEAT][DOCS] 방송 시청 화면 추가`.
- PR 제목의 Type과 동일한 Label을 지정하고 Assignee는 `6Whistle`, Reviewer는 지원되는 경우 GitHub Copilot으로 설정한다.
- 기본 병합 방식은 작업 Commit을 보존하는 일반 Merge Commit이다. Merge Commit 제목은 `{PR title} (#{PR number})` 형식을 사용한다.
- Hotfix도 긴급 PR을 원칙으로 하며 운영 장애로 인한 `main` 직접 반영은 사용자가 명시적으로 승인한 경우에만 수행한다.
- Commit, Push, PR 생성, Merge와 브랜치 삭제는 사용자의 현재 요청이 허용한 범위에서만 수행한다.
