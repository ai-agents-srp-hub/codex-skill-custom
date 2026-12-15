# codex-skill-custom

> **OpenAI Codex Skill 묶음** — `ai-agents-srp-hub` 독립 저장소

## 개요

OpenAI Codex 표준 규격에 맞추어 Skill(.agents/skills/<name>/SKILL.md) 및 Rule(AGENTS.md) 파일을 자동 생성하는 메타 스킬 세트입니다.

## 포함 스킬

- `.agents/skills/codex-custom-create-skill-rule/SKILL.md`

## 설치 및 연결

```bash
git clone git@github.com:ai-agents-srp-hub/codex-skill-custom.git
```

- 저장소 주소: `https://github.com/ai-agents-srp-hub/codex-skill-custom`

## 검증

PR 및 `main` 브랜치 푸시 시 `.github/workflows/validate-srp.yml` 워크플로우가 매니페스트 JSON 문법 및 스킬 디렉토리/프론트매터 이름 정합성을 자동 검증합니다.

## 라이선스

Apache License 2.0 ([LICENSE](./LICENSE))
