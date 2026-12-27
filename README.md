# Open-Source Claude 5.6 & Claude Code Tooling Hub (MIT)

Zero-dependency CLIs, offline browser utilities, deterministic `PreToolUse` safety hooks, and Chinese-localized engineering skills for **Claude Opus 5.6**, **Claude Sonnet 5.6**, **Claude Code `2.1.358+`**, and **Claude Desktop `20.x`**.

Every repository below is **MIT-licensed**, **100% local/offline** (no telemetry, no account required), and ships a live **GitHub Pages** interactive app.

---

## Flagship Claude 5.6 & Claude Code Tools

| Project | What It Solves | Live Browser App |
| --- | --- | --- |
| [**`claude-5-6-toolkit`**](https://github.com/m8500321/claude-5-6-toolkit) | Breaking-change linter & auto-migrator (`HTTP 400/403`), local `~/.claude/projects/**/*.jsonl` cost & cache-hit auditor, 3-theme 512-token cache statusLine, and deterministic `PreToolUse` safety-net hook | [Web Studio](https://m8500321.github.io/claude-5-6-toolkit/) |
| [**`agent-skills-zh`**](https://github.com/m8500321/agent-skills-zh) | Chinese & Claude 5.6 adaptation of `addyosmani/agent-skills` (26 production engineering skills, 10 slash commands, interactive Chinese `CLAUDE.md` combiner) | [Skill Explorer](https://m8500321.github.io/agent-skills-zh/) |
| [**`ponytail-claude56-zh`**](https://github.com/m8500321/ponytail-claude56-zh) | Chinese & Claude 5.6 adaptation of `DietrichGebert/ponytail` (minimal-code agent rules paired with 5.6 95% cache-read savings) | [Cost Simulator](https://m8500321.github.io/ponytail-claude56-zh/) |
| [**`ui-ux-pro-max-claude56-zh`**](https://github.com/m8500321/ui-ux-pro-max-claude56-zh) | Chinese & Claude Opus 5.6 visual adaptation of `nextlevelbuilder/ui-ux-pro-max-skill` (80 UI styles, 194 design rules, anti-slop prompt builder) | [Style Builder](https://m8500321.github.io/ui-ux-pro-max-claude56-zh/) |

## Desktop Diagnostics, MCP Security & Exact Billing

| Project | What It Solves | Live Browser App |
| --- | --- | --- |
| [**`claude-desktop-cn-toolkit`**](https://github.com/m8500321/claude-desktop-cn-toolkit) | Read-only Windows/macOS diagnostics (`claude-desktop-doctor`), official signature & `>= 2.1.354` gate check, 5.6 error & KYC/appeal generator | [Diagnostics Desk](https://m8500321.github.io/claude-desktop-cn-toolkit/) |
| [**`claude-desktop-mcp-templates`**](https://github.com/m8500321/claude-desktop-mcp-templates) | 7 least-privilege `claude_desktop_config.json` templates, secret-guard hooks, and offline BOM/backslash/secret linter | [Config Validator](https://m8500321.github.io/claude-desktop-mcp-templates/) |
| [**`claude-cowork-cn-workflows`**](https://github.com/m8500321/claude-cowork-cn-workflows) | 10 structured Cowork workflow blueprints (research, finance, migration, visual 3D) & 5 installable `SKILL.md` templates | [Workflow Customizer](https://m8500321.github.io/claude-cowork-cn-workflows/) |
| [**`claude-cost-benchmark-2026`**](https://github.com/m8500321/claude-cost-benchmark-2026) | Exact integer micro-USD unit-task benchmarks & 20-turn Prompt Caching ROI simulator (Opus/Sonnet 5.6 & 5.5) | [ROI Lab](https://m8500321.github.io/claude-cost-benchmark-2026/) |
| [**`token-bill-check`**](https://github.com/m8500321/token-bill-check) | Single-HTML BigInt four-part token billing reconciler & native API usage normalizer | [Bill Calculator](https://m8500321.github.io/token-bill-check/) |
| [**`delivery-evidence-check`**](https://github.com/m8500321/delivery-evidence-check) | Offline claim-to-source verification desk & practice kits for long-context AI deliverables | [Evidence Checker](https://m8500321.github.io/delivery-evidence-check/) |

---

## Reference Benchmarks & Cheat Sheets

- **Claude 5.6 Migration Cheat Sheet (Gist)**: [7 Breaking HTTP 400/403 Fixes & 512-Token Cache Rules](https://gist.github.com/m8500321/dbcf5aaf68a98535e53b5691a9116166)
- **Opus 5.6 & Sonnet 5.6 Engineering Notes & Benchmarks**: [cchello.com/docs/claude-opus-5-6-sonnet-5-6](https://cchello.com/docs/claude-opus-5-6-sonnet-5-6?utm_source=github&utm_medium=profile&utm_campaign=m8500321_hub)
