# vinni-security-skills

Cross-agent security skill bundle usable across **Pi**, **Claude Code**, **Codex**, and **Antigravity**.

## Included Skills (17)

### Router
- **`security-router`** — Trigger-table skill modeled on [`poteto-mode`](https://github.com/cursor/plugins/tree/main/pstack/skills/poteto-mode) that routes security tasks to the right skill in this bundle (no hardcoded model pins or harness lock-ins).

### Code Security, OWASP & Audits
- **`security-audit`** ([`cloudflare/security-audit-skill`](https://github.com/cloudflare/security-audit-skill)) — Agent-neutral guidance mode and 6-phase defensive security audit with coverage ledger and JSON report validation.
- **`owasp-security`** ([`agamm/claude-code-owasp`](https://github.com/agamm/claude-code-owasp)) — OWASP Top 10:2025, ASVS 5.0, and OWASP LLM/Agentic Top 10 (2026) checklists plus 20+ language reference guides.
- **`pya`** ([`AgriciDaniel/pya`](https://github.com/AgriciDaniel/pya)) — Read-only scored static audit (`0–100`, grade `A–F`) with deterministic Python inventory, threat-feed & IoC matching, IaC/CI scanning, and 10 specialist prompts.
- **`ghost-scan-code`** + **`ghost-repo-context`** ([`ghostsecurity/skills`](https://github.com/ghostsecurity/skills)) — Vector-driven SAST scanner for backend/frontend/mobile/library code backed by cached `repo.md` context.

### Bug Hunter Pipeline ([`codexstar69/bug-hunter`](https://github.com/codexstar69/bug-hunter), all 11 skills)
- **`bug-hunter`** — Precision-first adversarial bug-hunting orchestrator (`Hunter -> Skeptic -> Referee`, optional `Fixer`, deterministic triage + schema-validated artifacts).
- **Pipeline roles:** `recon`, `hunter`, `skeptic`, `referee`, `fixer`, `doc-lookup`.
- **Security workflows:** `security-review`, `commit-security-scan`, `threat-model-generation`, `vulnerability-validation`.

## Portability Adaptations

- **No hardcoded model overrides:** Removed `model: sonnet` from `pya/agents/*.md` and avoided Cursor/Opus model pins (`claude-opus-*`, `poteto-agent`, etc.) so every harness uses your active model.
- **Relative skill paths:** Replaced `${CLAUDE_SKILL_DIR}` and `pya:<agent>` references in `pya` with relative `SKILL_DIR` paths; bundled `pya/agents/` inside `skills/pya/agents/`.
- **Ghost cross-agent execution:** Added `ghost-repo-context` beside `ghost-scan-code` and documented running `prompts/*.md` natively via your active harness when `claude -p` (`scripts/loop.sh`) is unavailable.
- **Bug Hunter sibling resolution:** Updated `run-bug-hunter.cjs` and `payload-guard.cjs` so `bug-hunter` resolves sibling role skills under `../<role>/SKILL.md` while keeping `skills/` flat for all 4 harnesses.

## Installation

### Antigravity (`agy`)
```bash
agy plugin install https://github.com/vinnipukh/vinni-security-skills
# or from a local clone:
agy plugin validate E:/Projects/vinni-security-skills
agy plugin install E:/Projects/vinni-security-skills
```
Or point `.agents/skills.json` at `E:/Projects/vinni-security-skills/skills`.

### Pi (`pi`)
```bash
pi install git:github.com/vinnipukh/vinni-security-skills
# or from a local clone:
pi install E:/Projects/vinni-security-skills
```
(Reads `package.json` `"pi": { "skills": ["./skills"] }`.)

### Claude Code
Use `--plugin-dir E:/Projects/vinni-security-skills`, or add the repo via `.claude-plugin/marketplace.json`.

### Codex / `skills` CLI
```bash
npx skills add vinnipukh/vinni-security-skills
```
Or load via `.codex-plugin/plugin.json` / `.agents/plugins/marketplace.json`, or symlink/copy `skills/*` into `~/.agents/skills/`.

## References

- **Inspiration video:** [“Abi AI Kontrol Etti, Güvenli” Diyorsan Bu Video Sana! — Can Deger](https://www.youtube.com/watch?v=HjpOjMdxCyU)
- **Upstream skills & repositories:**
  - [`cloudflare/security-audit-skill`](https://github.com/cloudflare/security-audit-skill) (`security-audit`, MIT)
  - [`agamm/claude-code-owasp`](https://github.com/agamm/claude-code-owasp) (`owasp-security`, MIT)
  - [`ghostsecurity/skills`](https://github.com/ghostsecurity/skills) (`ghost-scan-code` & `ghost-repo-context`, Apache-2.0)
  - [`codexstar69/bug-hunter`](https://github.com/codexstar69/bug-hunter) (`bug-hunter` + 10 sibling role/security skills, MIT)
  - [`AgriciDaniel/pya`](https://github.com/AgriciDaniel/pya) (`pya`, MIT)
  - [`cursor/plugins` — `poteto-mode`](https://github.com/cursor/plugins/tree/main/pstack/skills/poteto-mode) (routing inspiration for `security-router`)
- See [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md) for license and modification details.
