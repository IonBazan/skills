# Skills

My [Agent Skills](https://agentskills.io) for Claude Code, Codex and other coding agents.

## Skills

- [performance-optimizer](skills/performance-optimizer/SKILL.md) - makes slow or memory-heavy code faster and proves it still behaves the same
- [repo-audit](skills/repo-audit/SKILL.md) - finds bugs and performance issues in a repository and creates a report you can filter
- [revisit-branches](skills/revisit-branches/SKILL.md) - lists the branches on your fork and suggests which to delete, rebase or open a PR for

## Installation

### Any agent

```bash
npx skills add IonBazan/skills
```

Add `-g` to install them for all projects. Without it, they're added to the current one. Commit them there if you want cloud sessions for that project to use them too.

### chezmoi

I manage mine with [chezmoi](https://chezmoi.io) in my [dotfiles](https://github.com/IonBazan/dotfiles). It clones this repository once and links it for all agents:

- `~/.agents/skills/ion` for Codex
- `~/.gemini/skills` for Gemini CLI
- `~/.claude/skills/ion` for Claude Code, which loads it as a plugin, so skills are named like `/ion:repo-audit`

### Claude on web, mobile and cloud

1. Open [Plugins](https://claude.ai/customize/plugins) on claude.ai.
2. Select **Add > Add marketplace** and enter `IonBazan/skills`.
3. Add the `ion` plugin.

The skills are then available in chats on web, desktop and mobile, and in Claude Code cloud sessions. They update automatically. Claude Code on your computer gets them too when you're signed in with the same account.

### ChatGPT and Codex on web, mobile and cloud

Skills installed on your computer aren't synced to the cloud, so add them to your account as a plugin.

For a personal account:

1. Download the [ZIP file](https://github.com/IonBazan/skills/archive/refs/heads/main.zip) from GitHub.
2. Open [Plugins](https://chatgpt.com/plugins) in ChatGPT on the web.
3. Select **Add ZIP file** and choose the file.

If ChatGPT rejects it, unpack it and zip the contents of `skills-main` without the folder itself. The upload is a copy, so repeat these steps to get updates. The option may not be available on every plan.

Workspace admins can go to **Admin > Plugins**, select **Add > Import marketplace** and enter `https://github.com/IonBazan/skills` instead. It syncs daily.

### Codex CLI

```bash
codex plugin marketplace add IonBazan/skills
codex plugin add ion@ionbazan
```
