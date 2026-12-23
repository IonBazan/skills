# AGENTS.md

Personal agent skills, shared publicly. Each skill lives in `skills/<name>/SKILL.md`.

## Writing skills

- Keep a skill to a single `SKILL.md`. Don't add scripts, templates or reference files unless explicitly asked.
- Use a short, lowercase, hyphenated name that matches the directory.
- Use only `name` and `description` in the frontmatter, so the skill works in every agent.
- In the description, say what the skill does, when to use it, and when not to.
- Describe the goal, the rules and the expected result. Let the agent work out the rest.
- Include only what an agent wouldn't do by default. Explain a rule when the reason isn't obvious.
- Base skills on real workflows and past corrections, not on guesses.
- Don't tie a skill to one agent, language or project unless that's the point of it.
- Keep out private and work-related details, such as internal URLs, names and credentials.

## Before committing

- Run `claude plugin validate skills`.
- Try the skill on a real task when possible.
- Add new skills to the list in `README.md`.
- Keep one skill per commit, such as `add repo-audit skill`.
