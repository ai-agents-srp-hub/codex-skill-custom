# Codex Rule 생성 규칙 (`AGENTS.md`)

> 대상: OpenAI Codex가 지속적으로 참고하는 저장소·경로별 작업 지침. 기준일: 2026-11-02.

## 1. Rule이란

Codex의 일반적인 프로젝트 규칙 진입점은 **`AGENTS.md`**다. Claude의 `.claude/rules/*.md` 또는 Antigravity의 `.agents/rules/*.md`와 같은 디렉터리 구조를 Codex의 표준 Rule 포맷으로 가정하지 않는다. Codex의 실행 정책과 관련된 별도의 설정 파일이 존재할 수 있지만, 이 문서는 **코드 작성·검토에 적용되는 자연어 지침**을 다룬다.

Rule의 목적은 같은 저장소에서 반복해서 적용할 안전·구조·테스트 원칙을 문서화하는 것이다. `AGENTS.md`는 작업 절차(Skill)나 사용자의 개별 요청을 대체하지 않는다.

## 2. 권장 배치

```text
repository/
├── AGENTS.md                # 저장소 전체
├── backend/
│   ├── AGENTS.md            # backend 하위에 적용할 구체화
│   └── src/
├── frontend/
│   ├── AGENTS.md            # frontend 하위에 적용할 구체화
│   └── src/
└── infra/
    └── AGENTS.md            # 인프라 관련 변경 지침
```

- 전역 사용자 지침은 일반적으로 `${CODEX_HOME:-$HOME/.codex}/AGENTS.md`에 둘 수 있다.
- 저장소 루트에서 현재 작업 디렉터리까지 상위·하위 `AGENTS.md`가 읽히며, 더 가까운 경로의 지침으로 구체화할 수 있다.
- `AGENTS.override.md`는 같은 위치의 기본 지침을 대신하도록 사용하는 선택적 파일명이다. 실제 탐색·우선순위는 Codex 버전을 확인한다.
- Codex 설정의 사용자 지정 fallback 파일명 등을 사용한 경우 기본 파일명 외의 동작이 가능하므로 팀에서는 기본 이름을 우선한다.

## 3. 우선순위와 적용 범위

일반적인 읽기 순서는 전역 → 프로젝트 루트 → 현재 작업 위치까지의 디렉터리 계층이다. 하위 경로의 구체적 규칙은 상위 규칙을 보완한다. 서로 충돌하는 지침이 있다면 해당 범위와 더 구체적인 파일을 확인해야 한다. 단, 모든 문장에 대해 단순한 ‘마지막 문장 승리’라고 생각해서는 안 되며, 시스템·개발자 지침과 사용자의 명시적 요청 및 안전 제한은 별도로 적용된다.

**중요:** 특정 파일의 실제 적용 여부는 Codex가 어떤 디렉터리에서 시작했는지, 무엇을 탐색했는지, 현재 버전에서 어떤 지침 파일을 주입하는지에 따라 달라질 수 있다. 경로가 중요한 작업은 그 파일에 적용되는 지침을 명시적으로 확인한다.

## 4. 문법 및 작성 규칙

`AGENTS.md`는 일반 Markdown 문서다. **표준적으로 YAML frontmatter가 필수인 파일이 아니다.** 타 도구의 `trigger: always_on`, `paths:` 필드를 붙인다고 Codex에서 자동 해석된다고 가정하지 않는다.

### 프로젝트 루트 예제

```markdown
# Repository Instructions

## Project
- This repository contains a Java/Spring Boot backend and a React frontend.
- Inspect the existing build files before assuming framework versions.

## General rules
- Keep changes limited to the requested scope.
- Preserve public API behavior unless the user requests a breaking change.
- Never commit passwords, tokens, or private keys.
- Report untested behavior explicitly.

## Backend
- Prefer constructor injection for Spring components.
- Keep business logic out of controllers.
- Treat SQL migration scripts as reviewable, reversible changes.

## Verification
- Run relevant unit tests for changed modules when available.
- Do not claim tests passed without execution evidence.

## Reporting
- Summarize changed files, checks run, and remaining risks.
```

### 하위 디렉터리 예제

`backend/AGENTS.md`:

```markdown
# Backend Instructions

- Follow the repository root AGENTS.md.
- Do not change database schema without an approved migration plan.
- For authentication changes, check login, logout, session persistence,
  denied access, and MFA partial-authentication paths.
- When modifying production configuration, document rollback steps.
```

## 5. 좋은 Rule을 만드는 구성

| 항목 | 권장 내용 |
|---|---|
| Repository identity | 서비스 개요, 주요 컴포넌트, 실제 환경 |
| Source of truth | 설정, API 정의, 스키마와 요구사항의 정본 위치 |
| Architecture | 계층 책임, 의존성 방향, 금지할 결합 |
| Coding conventions | Java/JS/Bash/SQL별 필수 불변 조건 |
| Compatibility | API, DB 스키마, 설정 호환성 유지 원칙 |
| Security | 비밀정보 처리, 권한 경계, 인증·인가 검증 |
| Testing | 영향 범위별 테스트 명령과 결과 보고 방법 |
| Operations | 배포 승인, dry-run, 백업, 롤백 요구사항 |
| Deliverables | 파일 변경 요약, 실행 검증, 미해결 리스크 |

문서가 비대해지면 `backend/AGENTS.md`와 `frontend/AGENTS.md`처럼 실제 소유 범위에 따라 나눈다. 거대한 공통 파일에 모든 세부사항을 넣는 것은 컨텍스트 충돌과 유지보수 비용을 증가시킨다.

## 6. 판단 가능한 규칙 작성법

나쁜 예:

```markdown
- Write clean, secure, high-quality code.
- Always do the best possible job.
```

개선 예:

```markdown
- Do not log session cookies, Authorization headers, or OTP secrets.
- If a controller signature changes, inspect affected clients and tests.
- For shell scripts, quote variables that may contain spaces and validate
  required environment variables before destructive commands.
- Before changing a Docker or firewalld rule, record the current configuration
  and provide a rollback command.
```

‘무엇을 금지하는지’뿐 아니라 ‘대신 어떤 안전한 방법을 선택하는지’까지 명시한다.

## 7. Rule과 Skill의 분리 기준

| 내용 | 저장 위치 |
|---|---|
| 모든 수정에 적용할 비밀정보 정책 | 루트 `AGENTS.md` |
| Backend 파일에 적용할 Spring 계층 원칙 | `backend/AGENTS.md` |
| GitLab 업그레이드 실행·검증의 단계별 작업 | `.agents/skills/gitlab-upgrade-review/SKILL.md` |
| DB 이관에 사용하는 상세 검증 SQL | Skill의 `references/` 또는 `scripts/` |
| 특정 이슈 1회성 작업 요청 | 그때의 사용자 프롬프트 또는 이슈 문서 |

## 8. 변경 금지 범위와 승인 게이트

다음 지침을 프로젝트의 성격에 맞게 구체화한다.

```markdown
## Safety and change control
- Never run a production deployment or migration solely because a plan exists.
- Seek explicit approval before deleting data, rotating credentials,
  modifying firewall policy, or restarting critical production services.
- Preserve user changes outside the requested scope.
- Prefer read-only diagnostics before modifying systems.
- List rollback steps for high-risk infrastructure changes.
```

모든 작업에 승인을 무조건 반복 요구하기보다는 **실제 외부 시스템 변경, 파괴적 작업, 배포·비밀정보 사용**처럼 영향이 큰 조작에 명확한 게이트를 둔다.

## 9. 작성 및 변경 프로세스

1. 기존 `AGENTS.md`, `AGENTS.override.md`, 하위 규칙을 조사한다.
2. 저장소 구조와 현재 스택을 확인한다.
3. 항상 지켜야 하는 불변 조건만 선별한다.
4. 전체 규칙과 하위 디렉터리 규칙의 적용 범위를 분리한다.
5. 모호한 권고를 점검 가능한 조건으로 수정한다.
6. 이미 명시한 내용을 중복해서 쓰지 않는다.
7. 정상 작업과 충돌하는 제한이 없는지 평가한다.
8. 예시 작업으로 Codex의 준수 여부를 점검한다.
9. 변경 전후를 비교해 과잉 적용과 누락을 확인한다.

## 10. 검증 방법

```bash
find . -name AGENTS.md -o -name AGENTS.override.md

git diff --check
```

실제 Codex 작업에서 “현재 적용된 프로젝트 지침을 요약하되 파일을 수정하지 마라”와 같은 읽기 전용 검증을 수행한다. 루트에서 시작한 작업과 `backend/` 등 하위 경로에서 시작한 작업을 비교한다. 모델이 규칙을 따랐다는 자기 보고만으로 충분하지 않으므로 실제 diff·테스트·로그를 확인한다.

**검증 사례**: 인증 로직 변경 시 세션/MFA 체크 항목이 보고되는지, 문서 작업 시 불필요한 빌드를 강제하지 않는지, React 변경에 인프라 전용 정책이 과도하게 개입하지 않는지를 살핀다.

## 11. 흔한 오류

- `AGENTS.md` 대신 `.agents/rules/java.md`만 생성하고 Codex가 자동 로딩한다고 가정.
- Claude의 `CLAUDE.md` 내용을 수정하지 않고 Codex도 읽는다고 가정.
- Rule에 운영 서버의 고정 암호나 토큰을 기록.
- 서로 모순되는 명령을 루트와 하위 파일에 중복 배치.
- 규칙이 길어지고 오래되어 현재 빌드/설정과 불일치.
- 작업별 절차까지 상시 파일에 넣어 모든 요청의 컨텍스트를 오염.


## 공통 설계 원칙

1. **단일 책임**: 한 파일은 하나의 업무 영역 또는 명확한 개발 원칙을 소유한다. 서로 다른 목적을 하나의 거대한 Skill/Rule로 합치지 않는다.
2. **검증 가능한 표현**: “좋은 코드 작성” 대신 “수정한 Java 소스에 대해 해당 모듈의 테스트 명령을 실행하고 실패 원인을 보고”처럼 관찰 가능한 조건을 기술한다.
3. **사실과 제안 구분**: 제품의 내장 기능과 팀에서 권장하는 관례를 구분한다. 본 문서의 ‘권장’은 도구의 필수 문법을 의미하지 않는다.
4. **최소 권한**: 읽기/검사 작업과 변경/배포 작업을 구분한다. 데이터 삭제, 운영 반영, 자격증명 사용, 외부 전송에는 사용자 승인과 환경별 권한 검증을 명시한다.
5. **실제 검증**: 구조 검사만으로 정상 동작을 보장할 수 없다. 명시적 호출·암묵적 호출·비호출 사례와 변경 결과를 검증한다.
6. **프로젝트 우선**: 프로젝트의 기존 스택, 빌드 명령, 파일 위치, 네이밍을 확인하고 예제를 무조건 적용하지 않는다.
7. **컨텍스트 절약**: 항상 필요한 짧은 지침은 Rule에, 특정 상황에 필요한 긴 절차는 Skill 또는 참조 파일에 둔다.

## 명세 관리와 주의

- 기준일: 2026-11-02. CLI/데스크톱/클라우드 및 제품 버전에 따라 지원 기능이 다를 수 있다.
- 예시는 설명을 위한 템플릿이다. `./gradlew`, `mvn`, 경로, 배포 명령 등은 실제 프로젝트 확인 후 결정한다.
- YAML frontmatter는 파일 **맨 처음** `---`로 시작하고 다시 `---`로 닫는다. 탭 대신 공백을 사용한다.
- 명령 예시 중 쓰기/변경 작업은 운영 환경에서 실행하기 전에 별도 승인과 롤백 전략을 확인한다.

## 공식 참고 문서

- [Codex AGENTS.md](https://developers.openai.com/codex/guides/agents-md)
- [Codex prompting guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide)
- [OpenAI Codex custom code review rules](https://developers.openai.com/blog/custom-code-review-rules-for-codex)
