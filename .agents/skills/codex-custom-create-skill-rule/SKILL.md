---
name: codex-custom-create-skill-rule
description: >-
  사용자가 전달한 내용(텍스트 또는 첨부파일)을 분석하여 OpenAI Codex 표준 규격의 Skill(.agents/skills/<name>/SKILL.md) 또는 Rule(AGENTS.md) 파일을 생성합니다.
  사용자가 "주어진 내용을 이용해서", "아래 내용을 이용해서", "첨부파일 내용을 이용해서" 등의 표현과 함께 "codex skill 파일을 생성해 줘" 또는 "codex rule 파일을 생성해 줘"라고 요청할 때 이 스킬을 활성화하십시오.
  요청 문구에 "asr-cli를 이용해서"가 포함된 경우 asr-cli CLI를 호출하여 Codex 커스터마이징 디렉토리에 스캐폴딩 및 직접 반영합니다.
---

# Codex Custom Skill & Rule Generator

## 1. 목적 및 사용 시점 (Purpose / When to use)
사용자가 프롬프트 본문이나 첨부파일로 전달한 요구사항, 컨벤션, 가이드라인을 분석하여 **OpenAI Codex** 공식 규격에 최적화된 **Skill 파일(`SKILL.md`)** 또는 **Rule 파일(`AGENTS.md`)**을 생성합니다.
- 사용자가 **"주어진 내용을 이용해서"**, **"아래 내용을 이용해서"**, **"첨부파일 내용을 이용해서"** 등의 표현과 함께 **"codex skill 파일을 생성해 줘"**라고 요청할 때 실행하십시오.
- 사용자가 **"주어진 내용을 이용해서"**, **"아래 내용을 이용해서"**, **"첨부파일 내용을 이용해서"** 등의 표현과 함께 **"codex rule 파일을 생성해 줘"**라고 요청할 때 실행하십시오.
- 추가로 **"asr-cli를 이용해서"** 요청할 경우 CLI 연동 모드를 실행하십시오.
- *제외 조건*: Antigravity 또는 Claude 전용 규칙 생성 요청이나 단순 일반 마크다운 문서 작성 시에는 사용하지 마십시오.

## 2. 사전 조건 (Preconditions)
1. **입력 데이터 검증**:
   - 사용자가 프롬프트에 직접 작성한 텍스트 또는 멘션(`@[파일경로]`)으로 첨부한 원본 파일의 요구사항을 누락 없이 파악하십시오.
2. **제공 방식 분기 및 `asr-cli` 옵션값 연결 기준**:
   - **기본 모드 (파일 형태 제공)**: 요청 문구에 `"asr-cli를 이용해서"`라는 지시가 **없는 경우**, 다운로드 및 즉시 활용이 가능한 독립된 마크다운 파일(Artifact 및 로컬 파일 링크) 형태로 제공하십시오.
   - **`asr-cli` 연동 모드**: 요청 문구에 `"asr-cli를 이용해서"`라는 지시가 **있는 경우**, `$AI_AGENT_CUSTOMIZATION_HOME` 환경변수를 기반으로 `asr-cli --agent codex create <skill|rule> --category <카테고리> --name <이름>` 명령을 실행하여 스캐폴딩한 후 해당 경로의 파일에 내용을 반영하십시오.
   - **`asr-cli` 옵션값 바인딩 규칙**:
     - **카테고리 (`--category`)**: 사용자 요청에 **'category는'**, **'카테고리는'** 표현과 함께 전달된 정보를 `asr-cli` 도구의 `--category` 옵션값으로 사용하십시오. 미지정 시 내용에서 적절한 도메인을 자동 도출합니다.
     - **이름 (`--name`)**: 사용자 요청에 **'name은'**, **'이름은'**, **'파일명은'**, **'파일이름은'**, **'스킬이름은'**, **'스킬명은'** (Rule의 경우 **'규칙이름은'**, **'규칙명은'**) 표현과 함께 전달된 정보를 `asr-cli` 도구의 `--name` 옵션값으로 사용하십시오. 미지정 시 내용에서 `kebab-case`로 자동 도출합니다.
3. **타 플랫폼 스펙 혼용 엄격 금지**:
   - Codex Rule(`AGENTS.md`)에는 Antigravity의 `trigger: always_on`, `globs:` 또는 Claude의 `paths:`와 같은 Frontmatter를 **일절 포함하지 마십시오**.
   - Codex Skill(`SKILL.md`)에는 `name`, `description`만을 표준 Frontmatter로 사용하십시오.
4. **Skill / Rule 생성 규칙 참조**
   - Skill 을 생성하는 규칙은 `references/codex-skill-생성규칙.md` 파일입니다.
   - Rule 을 생성하는 규칙은 `references/codex-rule-생성규칙.md` 파일입니다.

## 3. 입력 파라미터 (Inputs)
- **원본 내용 (Source Content)**: 프롬프트 본문 텍스트 또는 첨부파일(`@[경로]`) 내용. (필수)
- **생성 대상 (Target Type)**: `Skill` 또는 `Rule`. (사용자 발화에 따라 결정)
- **식별자 이름 (`name`)**: kebab-case 형식의 영문 식별자. 사용자 요청에 'name은', '이름은', '파일명은', '파일이름은', '스킬이름은', '스킬명은' (Rule의 경우 '규칙이름은', '규칙명은') 표현이 있는 경우 해당 값을 우선 적용하며, 미지정 시 내용에서 자동 도출합니다.
- **카테고리 (`category`)**: `asr-cli` 연동 모드 시 사용할 카테고리명. 사용자 요청에 'category는', '카테고리는' 표현이 있는 경우 해당 값을 우선 적용하며, 미지정 시 내용에서 자동 도출합니다.

## 4. 작업 절차 (Procedure)

---

### A. Codex Skill 파일(`SKILL.md`) 생성 절차
> **실행 조건**: `"주어진/아래/첨부파일 내용을 이용해서"` + `"codex skill 파일을 생성해 줘"`

1. **내용 분석 및 메타데이터 도출**:
   - 전달된 내용에서 반복 작업의 목표, 활성화 단서(When to use), 사전 조건, 입출력, 단계별 작업 순서, 검증 기준, 안전 제약사항을 구조화하십시오.
   - **이름 결정**: 사용자 요청에 'name은', '이름은', '파일명은', '파일이름은', '스킬이름은', '스킬명은' 표현이 있으면 해당 값을 영문 소문자, 숫자, 하이픈(`-`)만 사용한 `kebab-case`로 정제하여 사용하십시오. 미지정 시 내용에서 도출합니다.
   - **카테고리 결정**: 사용자 요청에 'category는', '카테고리는' 표현이 있으면 해당 값을 사용하십시오. 미지정 시 내용에서 도출합니다.
2. **YAML Frontmatter 작성 (Codex 규격)**:
   - 파일 최상단에 `---`로 감싼 YAML Frontmatter를 작성하십시오:
     ```yaml
     ---
     name: <skill-name>
     description: <행위, 대상, 구체적 사용 시점, 제외 조건을 포함한 명확한 트리거 설명문>
     ---
     ```
   - ⚠️ **주의**: 타 도구 전용 속성(`disable-model-invocation`, `version`, `author`, `tags` 등)을 임의로 추가하지 마십시오.
3. **본문 구조화 (Codex 표준 권장 섹션 체계)**:
   - 다음 표준 섹션 체계에 맞추어 명확하고 간결하게 작성하십시오:
     ```markdown
     # <Skill Title>

     ## When to use
     - <이 스킬이 활성화되어야 하는 구체적 조건 및 제외 조건>

     ## Preconditions
     - <필수 파일, 도구 버전, 실행 권한, 사전 상태>

     ## Inputs
     - <필수 및 선택 입력 파라미터, 누락 시 처리 방법>

     ## Procedure
     1. **<1단계>**: <확인 및 사전 진단 절차>
     2. **<2단계>**: <핵심 작업 수행 절차>
     3. **<3단계>**: <결과 검증 절차>

     ## References / Scripts
     - <참조할 체크리스트나 스크립트 연결 (references/, scripts/)>

     ## Validation
     - <테스트, 정적 검사, diff 확인 등 검증 가능한 실행 방법>

     ## Outputs
     - <최종 산출물 형식, 변경 파일 요약, 미해결 위험 보고 양식>

     ## Safety
     - <사전 승인 필수 작업, 비밀정보 보호, 중단 및 롤백 조건>
     ```
   - 긴 체크리스트나 스크립트는 `references/`, `scripts/`, `assets/` 디렉토리로 분리하고 상대 경로로 참조하십시오.
4. **산출물 제공 및 배치**:
   - **기본 모드**: 완성된 `SKILL.md`를 다운로드 가능한 파일(Artifact 및 로컬 파일 링크) 형태로 제공하십시오. (배치 안내: `.agents/skills/<skill-name>/SKILL.md`)
   - **`asr-cli` 요청 시**:
     - 명령 실행: `asr-cli --agent codex create skill --category <category> --name <skill-name>`
       - `<category>`: 'category는', '카테고리는' 표현으로 전달된 값 (미지정 시 자동 도출값)
       - `<skill-name>`: 'name은', '이름은', '파일명은', '파일이름은', '스킬이름은', '스킬명은' 표현으로 전달된 값 (미지정 시 자동 도출값)
     - 스캐폴딩 경로: `${AI_AGENT_CUSTOMIZATION_HOME}/codex/skills/skill-${CATEGORY}/.agents/skills/${NAME}/`
     - 생성된 디렉토리 내의 `SKILL.md`, `agents/openai.yaml` 및 보조 디렉토리에 내용을 반영하십시오.

---

### B. Codex Rule 파일(`AGENTS.md`) 생성 절차
> **실행 조건**: `"주어진/아래/첨부파일 내용을 이용해서"` + `"codex rule 파일을 생성해 줘"`

1. **규칙 대상 및 적용 범위 분석**:
   - 저장소 전체 공통 규칙: 저장소 루트의 **`AGENTS.md`**로 생성.
   - 특정 서브모듈/경로별 규칙: 대상 디렉토리 하위의 **`<path>/AGENTS.md`**로 생성 (예: `backend/AGENTS.md`).
   - **이름 및 카테고리 결정**: 사용자 요청에 'name은/이름은/파일명은/규칙이름은/규칙명은' 표현이 있으면 해당 값을 이름으로, 'category는/카테고리는' 표현이 있으면 해당 값을 카테고리로 매핑하십시오.
2. **Markdown 본문 작성 (Frontmatter 없음)**:
   - **Codex Rule은 YAML Frontmatter가 불필요**합니다. 최상단 제목(#)부터 순수 마크다운으로 시작하십시오.
   - ⚠️ `trigger: always_on`, `globs: "..."`, `paths:` 등 타 플랫폼 속성을 절대 넣지 마십시오.
3. **본문 섹션 구조화 (관찰 가능한 핵심 원칙 중심)**:
   - 모호한 권고 대신 점검 가능한 조건과 명확한 금지/대체 규칙으로 구성하십시오:
     ```markdown
     # <Repository / Component Instructions>

     ## Project Identity & Context
     - <프로젝트/컴포넌트 개요, 소스 정본 위치, 기술 스택 요약>

     ## Core Constraints & Conventions
     - <반드시 지켜야 할 불변 조건 및 코딩 컨벤션>
     - <금지 사항 및 금지 시 대안>

     ## Security & Safety
     - <비밀정보(토큰, 비밀번호) 커밋 금지, 권한 경계 준수>
     - <파괴적 작업, 데이터 삭제 시 사전 승인 요구 조건>

     ## Verification & Testing
     - <수정 범위에 따른 필수 테스트 실행 명령 및 검증 방법>
     - <검증되지 않은 성공 보고 금지>

     ## Deliverables & Reporting
     - <변경 파일 목록, 테스트 결과 증거, 남은 위험 요약 양식>
     ```
4. **산출물 제공 및 배치**:
   - **기본 모드**: 완성된 `AGENTS.md` 파일을 다운로드 가능한 파일(Artifact 및 로컬 파일 링크) 형태로 제공하십시오. (배치 안내: 프로젝트 루트의 `AGENTS.md` 또는 서브디렉토리의 `<path>/AGENTS.md`)
   - **`asr-cli` 요청 시**:
     - 명령 실행: `asr-cli --agent codex create rule --category <category> --name <rule-name>`
       - `<category>`: 'category는', '카테고리는' 표현으로 전달된 값 (미지정 시 자동 도출값)
       - `<rule-name>`: 'name은', '이름은', '파일명은', '파일이름은', '규칙이름은', '규칙명은' 표현으로 전달된 값 (미지정 시 자동 도출값)
     - 스캐폴딩 경로: `${AI_AGENT_CUSTOMIZATION_HOME}/codex/rules/rule-${CATEGORY}/${NAME}/AGENTS.md` (및 보조 디렉토리 `${NAME}/{references/,scripts/,assets/}`)
     - 생성된 `AGENTS.md` 파일에 분석된 규칙 내용을 반영하십시오.

## 5. 참조 자료 및 스크립트 (References / Scripts)
- **`references/`**: 상세 기준표, 체크리스트, 호환성 매트릭스 등 본문을 비대하게 만들지 않기 위한 보조 문서 저장.
- **`scripts/`**: 반복 검사, 정적 분석, 체크섬 계산 등 결정적 실행 스크립트 저장 (`set -euo pipefail` 및 안전 인용 준수).
- **`assets/`**: 출력 보고서 서식, 템플릿 파일 저장.
- **`agents/openai.yaml`**: Codex Skill 생성 시 인터페이스 메타데이터가 필요한 경우 선택적 작성.

## 6. 검증 기준 (Validation)
산출물 제공 전에 다음 사항을 자체 검증하십시오:
1. **Codex Skill 검증**:
   - [ ] Frontmatter에 `name`(kebab-case)과 `description`(행위, 대상, 트리거, 제외조건)만 정확히 포함되었는가?
   - [ ] 본문이 Codex 표준 섹션(When to use, Preconditions, Inputs, Procedure, Validation, Outputs, Safety)을 충실히 갖추었는가?
2. **Codex Rule 검증**:
   - [ ] 파일명이 `AGENTS.md`이며 불필요한 YAML Frontmatter(`trigger`, `paths` 등)가 완전히 배제되었는가?
   - [ ] 모호한 수식어 없이 관찰 가능하고 테스트 가능한 단정형/명령형 문장으로 기술되었는가?
3. **`asr-cli` 연동 검증**:
   - [ ] `"asr-cli를 이용해서"` 요청이 있을 때만 CLI를 호출하고, 반드시 `--agent codex` 옵션을 지정하였는가?
   - [ ] 사용자 요청에 지정된 카테고리('category는', '카테고리는') 및 이름('name은', '이름은', '파일명은' 등)이 `--category`, `--name` 옵션값으로 정확히 연결되었는가?
   - [ ] CLI 요청이 없을 때는 다운로드 가능한 독립 파일로 제공하였는가?

## 7. 산출물 규격 (Outputs)
- **Skill 산출물**: `SKILL.md` (배치 경로: `.agents/skills/<name>/SKILL.md`)
- **Rule 산출물**: `AGENTS.md` (배치 경로: `AGENTS.md` 또는 `<path>/AGENTS.md`)
- **결과 제공 양식**: 독립 파일 링크 및 Artifact 카드 안내 (CLI 모드 시 생성된 경로 안내)

## 8. 안전 및 중단 조건 (Safety / Stop conditions)
- **타 플랫폼 문법 혼용 금지**: Antigravity나 Claude Code 전용 속성을 삽입하면 Codex 파서 오류나 지침 무시가 발생합니다.
- **승인 없는 파괴적 작업 차단**: 데이터 삭제, 외부 배포, 권한 변경 스크립트는 사전 사용자 승인 게이트를 반드시 명시하십시오.
- **`asr-cli` 옵션 및 바인딩 준수**: `--agent codex` 옵션을 반드시 지정하고, 사용자가 지정한 카테고리와 이름을 `--category`, `--name`에 누락 없이 연결하십시오.
