# academic-writing v2.1.0 — Research & Thesis Edition

A unified, lightweight, Markdown-only agent skill for academic writing, editing, and critical review—covering essays, research proposals, literature reviews, master's theses, quantitative finance empirical research, rewrites, and rubric reviews (English and Vietnamese).

No runtime dependencies, paid APIs, or external services are required.

## Highlights

- **Single unified workflow**: Routes automatically across essays, research proposals, literature reviews, theses, empirical finance papers, rewrites, and rubric reviews.
- **Citation & evidence integrity**: Enforces strict 1-to-1 APA 7 matching, zero fabricated citations/DOIs/numbers, and explicit flagging of unverified items outside submission-ready prose.
- **Quantitative finance rigor**: Separates statistical vs. economic significance, association vs. causality, in-sample vs. out-of-sample results, and audits point-in-time availability, look-ahead/survivorship bias, transaction costs, and liquidity limits.
- **Natural academic voice**: Removes AI clichés and inflated phrasing without mechanical word bans or AI-detector gaming.
- **Clean deliverables**: Keeps internal notes, logs, and placeholders strictly outside submission-ready manuscripts.

## Research & Thesis Edition

Version 2.1 adds argument auditing (claim, reason, evidence, warrant), academic conversation, reader-centered style, and OCAR scientific narrative. The skill remains a single Markdown-only package.

The single SKILL.md routes to optional references for research design, literature review, empirical analysis and thesis examination. The methodological foundation is Collis & Hussey (2014). See [sources.md](sources.md) and [CHANGELOG.md](CHANGELOG.md).

## Installation and updates

Use Git to clone the entire repository into a skill directory named academic-writing recognized by your host. Check your installed host's documentation/settings before choosing a path. Common candidate roots: Hermes ~/.hermes/skills; Claude Code ~/.claude/skills; Codex ~/.agents/skills; Antigravity workspace .agents/skills (version dependent); Orca uses the underlying agent's skill discovery. These are guidance, not tested compatibility claims.

Example (Bash, for a host using ~/.agents/skills):
```bash
git clone https://github.com/Tiger6222/academic-writing-skill.git ~/.agents/skills/academic-writing
git -C ~/.agents/skills/academic-writing pull --ff-only
```

PowerShell example (same candidate root):
```powershell
git clone https://github.com/Tiger6222/academic-writing-skill.git "$HOME/.agents/skills/academic-writing"
git -C "$HOME/.agents/skills/academic-writing" pull --ff-only
```

For existing installations only run the pull command from the actual checkout. Preserve local changes; never force reset. Restart/reload the host if needed and explicitly invoke academic-writing. Keep one upstream repository; use separate clones or supported links as appropriate. For rollback, inspect git log and check out a known prior commit in a clean checkout. No third-party runtime is required. Run [manual acceptance cases](tests/acceptance.md) on each host.

## Usage Example

> Use `academic-writing` to review my research proposal against the attached rubric, improve clarity, and verify citations without changing my findings.

## Attribution

See [sources.md](sources.md) for the inspected reference repositories, commit revisions, licenses, and adopted design principles.

## License

MIT License — see [LICENSE](LICENSE).
