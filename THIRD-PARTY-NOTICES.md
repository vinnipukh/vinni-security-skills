# Third-Party Notices

This bundle incorporates and adapts skills from the following open-source repositories.
Original copyright notices and licenses are preserved for each component.

---

## 1. `security-audit` — cloudflare/security-audit-skill
- Source: https://github.com/cloudflare/security-audit-skill
- License: MIT License (`Copyright (c) 2025-2026 Cloudflare, Inc.`)

## 2. `owasp-security` — agamm/claude-code-owasp
- Source: https://github.com/agamm/claude-code-owasp
- License: MIT License (`Copyright (c) 2026`)

## 3. `bug-hunter` (and its 10 sibling role/security skills) — codexstar69/bug-hunter
- Source: https://github.com/codexstar69/bug-hunter
- License: MIT License (`Copyright (c) 2026 codexstar69`)
- Modifications: Sibling role/security skills are exposed at top-level `skills/<role>/` for
  multi-harness discovery, with path-resolution fallbacks in `skills/bug-hunter/scripts/`.

## 4. `ghost-scan-code` & `ghost-repo-context` — ghostsecurity/skills
- Source: https://github.com/ghostsecurity/skills
- License: Apache License, Version 2.0
- Modifications: Updated `ghost-repo-context` path discovery for sibling layout and added
  cross-agent execution guidance in `ghost-scan-code/SKILL.md` when `claude -p` is not used.

## 5. `pya` — AgriciDaniel/pya
- Source: https://github.com/AgriciDaniel/pya
- License: MIT License (`Copyright (c) 2026 AgriciDaniel`)
- Modifications: Bundled `agents/` inside `skills/pya/agents/`, stripped hardcoded
  `model: sonnet` pins so each harness uses its active model, and replaced
  `${CLAUDE_SKILL_DIR}` / `pya:<agent>` with relative `SKILL_DIR` paths.

## 6. `security-router`
- Trigger-table routing pattern inspired by `poteto-mode` (`cursor/plugins`,
  `pstack/skills/poteto-mode`), authored cleanly without Cursor-specific tools or model pins.
