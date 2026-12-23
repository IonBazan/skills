# Skills

My [Agent Skills](https://agentskills.io) for Claude Code, Codex and other coding agents.

## Skills

- [repo-audit](skills/repo-audit/SKILL.md) - finds bugs and performance issues in a repository and creates a report you can filter

## Installation

```bash
npx skills add IonBazan/skills
```

I manage mine with [chezmoi](https://chezmoi.io) in my [dotfiles](https://github.com/IonBazan/dotfiles). It clones this repository once and links it for all agents:

- `~/.agents/skills/ionbazan` for Codex
- `~/.gemini/skills` for Gemini CLI
- `~/.claude/skills/ionbazan` for Claude Code, which loads it as a plugin, so skills are named like `/ionbazan:repo-audit`
