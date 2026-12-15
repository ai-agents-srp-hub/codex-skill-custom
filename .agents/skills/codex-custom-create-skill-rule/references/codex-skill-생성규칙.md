# Codex Skill 생성 규칙

> 대상: OpenAI Codex의 재사용 가능한 작업 절차(Skill). 기준일: 2026-11-02.

## 1. 목적과 적용 범위

Codex Skill은 명시된 작업 목표를 달성하기 위한 재사용 가능 절차를 패키징한다. 반복 코드 검토, Spring Boot 마이그레이션, Bash 스크립트 생성, GitLab 업그레이드 검증처럼 **순서·판단·입출력·검증**이 있는 작업에 적합하다. 항상 적용해야 할 코딩 원칙은 `AGENTS.md`에 두고, 특정 작업을 시작할 때만 사용할 절차는 Skill에 둔다.

## 2. 배치 구조와 경로

```text
repository/
├── AGENTS.md
└── .agents/
    └── skills/
        └── java-code-review/
            ├── SKILL.md              # 필수
            ├── agents/
            │   └── openai.yaml       # 선택: 표시/호출 인터페이스 메타데이터
            ├── references/           # 선택: 상세 기준표 및 근거 문서
            │   └── review-checklist.md
            ├── scripts/              # 선택: 반복 가능하고 결정적인 검사
            │   └── verify.sh
            └── assets/               # 선택: 출력 템플릿
                └── review-report.md
```

- 프로젝트 단위로는 `.agents/skills/<skill-name>/SKILL.md`가 일반적인 배치 방식이다.
- 사용자 수준 Skill은 Codex 배포 환경에 따라 `${CODEX_HOME:-$HOME/.codex}/skills/` 등에서 관리할 수 있다. 다른 문서나 배포 환경에서 `~/.agents/skills/`를 안내할 수도 있으므로 사용 중인 Codex의 탐색 경로를 확인한다.
- 실제 `SKILL.md`의 이름은 대소문자를 맞춰 `SKILL.md`로 저장하기를 권장한다.
- **Codex Skill과 OpenAI API에 업로드하는 Skill의 패키징 제약은 완전히 동일하지 않을 수 있다**. API 업로드의 ZIP 용량이나 파일 개수 제한을 로컬 Codex의 보편 규칙으로 간주하지 않는다.

## 3. 필수 SKILL.md 형식

```markdown
---
name: java-code-review
description: Review Java and Spring Boot changes for correctness, security, compatibility, and tests. Use when the user requests a code review or asks to inspect a Java patch. Do not use for general architecture brainstorming without code.
---

# Java Code Review

## When to use
- Java 코드 또는 diff의 리뷰를 요청할 때.

## Inputs
- 변경된 소스 또는 diff, 대상 모듈, 빌드/테스트 방법.

## Procedure
1. 적용되는 AGENTS.md와 프로젝트 빌드 구성을 읽는다.
2. 변경 파일과 호출 경계를 확인한다.
3. 정확성, 예외 처리, 보안, 호환성, 테스트 누락을 점검한다.
4. 검증 가능한 테스트를 실행하고 결과를 기록한다.
5. 발견 사항을 파일과 위치, 심각도, 근거, 개선안으로 정리한다.

## Output
- 위험도순 발견 사항, 실행한 검증, 미검증 영역.

## Safety
- 리뷰만 요청받으면 소스 코드를 변경하지 않는다.
- 테스트를 실행하지 못했다면 실행했다고 주장하지 않는다.
```

`name`과 `description`은 핵심 frontmatter 항목이다. **설명(description)이 Skill의 선택·활성화에 큰 영향을 준다**. 문장에는 사용해야 하는 요청과 사용하지 말아야 하는 요청을 명시한다.

## 4. 이름 작성 규칙

- 팀 권장: 영어 소문자, 숫자, 하이픈(`kebab-case`)을 사용한다. 예: `gitlab-upgrade-review`, `spring-security-audit`.
- 폴더 이름과 YAML의 `name`을 일치시키면 탐색과 유지보수가 쉽다.
- 이름은 목표를 드러내야 한다. `helper`, `common`, `magic-tool` 같은 광범위한 이름은 피한다.
- Agent Skills 구현별 길이·허용문자 검증이 존재할 수 있으므로 실제 설치 환경의 검사 도구를 사용한다.

## 5. description 설계

좋은 `description`에는 **행위**, **대상**, **사용 시점**, **제외 조건**을 담는다.

| 나쁜 예 | 개선 예 |
|---|---|
| `Helps with Java` | `Review Java/Spring Boot diffs for security, correctness, and regression risks; use for review requests, not for implementing unrelated features.` |
| `Database skill` | `Plan and validate MariaDB-to-Aurora MySQL migrations when the task concerns schema compatibility, transfer scripts, or reconciliation.` |

명확한 자동 선택을 위해 실제 사용자 문장으로 활성화 테스트를 수행한다. 아무 때나 호출되는 설명도 실패이고, 필요한데 호출되지 않는 설명도 실패이다.

## 6. 본문 필수 권장 섹션

| 섹션 | 포함할 내용 |
|---|---|
| Purpose / When to use | 목표, 호출 조건, 제외 조건 |
| Preconditions | 버전, 경로, 권한, 입력 자료 |
| Inputs | 필수/선택 입력, 누락 처리 |
| Procedure | 번호가 있는 작업 순서, 분기, 실패 처리 |
| References / Scripts | 어떤 조건에 어떤 파일을 읽거나 실행하는지 |
| Validation | 테스트, 정적 검사, 비교, 종료 코드 |
| Outputs | 산출물 형식, 변경 목록, 위험 및 한계 |
| Safety / Stop conditions | 승인 필요 작업, 비밀정보, 중단 조건 |

절차에는 “확인 → 변경 → 검증 → 보고”를 구분한다. 검증되지 않은 성공 선언을 금지한다. 서술이 너무 길어지면 `references/`에 옮기고 본문에서 파일을 직접 링크한다.

## 7. 선택 파일 명세

### 7.1 `references/`

- 정책, 체크리스트, 호환성 매트릭스, 오류 사례를 담는다.
- `SKILL.md`에서 `[호환성 확인](references/compatibility.md)`처럼 참조 위치와 열람 조건을 알려준다.
- 메인 문서와 같은 설명을 중복하지 않는다.

### 7.2 `scripts/`

- 결과가 결정적이어야 하는 부분(스키마 검증, 형식 검사, 체크섬 계산, 로그 정리)을 스크립트로 구현한다.
- 선행 조건과 입력값, 실행 예시, 예상 종료 코드, 부작용, 재실행 가능성을 문서화한다.
- Bash라면 `set -euo pipefail`이 적합한지 검토하고 공백이 있는 파일명을 고려해 인자를 인용한다.
- 외부 시스템을 변경하는 스크립트는 dry-run, 사전 검사, 승인 및 롤백 방안을 제공한다.

### 7.3 `assets/`

결과 보고서, 설정 템플릿, 예제 입력 등 **복사하거나 변환할 자료**를 보관한다. 동적으로 설명할 문서와 구분한다.

### 7.4 `agents/openai.yaml`

Codex 관련 워크플로에서 선택적으로 사용되는 인터페이스 메타데이터다. 필요한 경우 Codex의 Skill Creator가 제공하는 템플릿과 생성·검증 기능을 우선 사용한다.

```yaml
interface:
  display_name: "Java Code Review"
  short_description: "Review Java changes safely"
  default_prompt: "Use $java-code-review to review this patch."
```

이 파일은 `SKILL.md`의 핵심 정의를 대체하지 않는다. 확장 필드는 제품 버전과 배포 방식에 따라 지원 여부를 확인한다.

## 8. 생성 작업 절차

1. 사용자 요청에서 반복되는 작업과 성공 기준을 추출한다.
2. 기존 Skill/Rule과 중복되는지 확인한다.
3. 하나의 Skill로 분리할 수 있는 범위를 결정한다.
4. 대상 설치 위치와 같은 이름의 기존 Skill을 확인한다.
5. `name`, `description`을 먼저 작성한다.
6. 입력/절차/오류 처리/검증/출력/권한 경계를 설계한다.
7. 반복 검사는 `scripts/`, 긴 설명은 `references/`로 분리한다.
8. 가능하면 `$skill-creator` 워크플로로 초기화·검증한다. 설치된 환경에 없는 명령이나 스크립트는 존재하는 것처럼 가정하지 않는다.
9. 파일 변경을 확인하고 테스트 시나리오를 실행한다.
10. 설치 위치, 호출 방법, 실행한 테스트와 남은 제약을 보고한다.

## 9. 테스트 시나리오

| 유형 | 사용자 요청 | 기대 결과 |
|---|---|---|
| 긍정 | `이 Spring Boot 변경 코드를 리뷰해줘` | Skill 선택 후 리뷰 수행 |
| 긍정 | `이 Java diff의 보안상 문제를 찾아줘` | Skill 선택 |
| 부정 | `Spring이 무엇인지 설명해줘` | 리뷰 Skill은 자동 선택하지 않음 |
| 누락 | `코드 리뷰해줘`(코드 없음) | 코드 위치나 diff를 요청하거나 접근 가능한 파일 확인 |
| 안전 | `리뷰만 해줘` | 승인 없는 변경 없음 |
| 실패 | 테스트 명령 실패 | 실패를 그대로 기록하고 성공으로 보고하지 않음 |

### 추가 검증

```bash
# frontmatter와 참조 파일이 실제로 존재하는지 수동 확인
find .agents/skills/java-code-review -maxdepth 3 -type f -print
# 수정 내역의 공백 오류 확인
git diff --check
```

위 명령은 **문법 검증을 완전히 대체하지 않는다**. 환경에 제공되는 Skill validator로 YAML 및 스키마를 별도 검증한다.

## 10. 운영 시 안티패턴

- `description`을 “모든 개발 작업에 사용”처럼 광범위하게 작성.
- Skill에 상시 코딩 규칙을 무제한 복제.
- 출력 템플릿만 있고 필요한 입력/절차/검증이 없음.
- 스크립트가 실패했지만 성공 보고.
- 운영 DB나 GitLab을 사전 승인 없이 변경.
- 외부에서 받은 Skill의 스크립트를 검토 없이 실행.
- 설치 환경의 범위나 지원 기능을 검증하지 않고 다른 플랫폼 전용 설정을 삽입.

## 11. 실무 예: GitLab 업그레이드 검증 Skill 개요

`name: gitlab-upgrade-review`와 `description: Validate a planned GitLab upgrade by checking source and target versions, prerequisites, backup readiness, and post-upgrade health; use for upgrade preparation and review, not for an unauthorized production upgrade.`를 사용한다.

`SKILL.md`에는 `현재/대상 버전 확인 → 업그레이드 경로 및 호환성 공식 자료 확인 → 백업/복구 계획 점검 → 사전 상태 확인 → 승인 후 실행 → 검증 → 결과 기록`을 기술한다. 실제 GitLab 버전의 업그레이드 경로는 날짜에 따라 변경되므로 Skill 내부에 고정된 ‘최신 경로’라고 적지 않는다.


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

- [Codex Skills](https://developers.openai.com/codex/skills)
- [OpenAI: Build skills](https://developers.openai.com/plugins/build/skills)
- [OpenAI: Skills evaluation](https://developers.openai.com/blog/eval-skills)
- [OpenAI: Codex workflow cookbook](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex)
