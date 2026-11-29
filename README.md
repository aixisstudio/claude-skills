**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

# Claude Skills

Real, usable **Agent Skills**: folders you drop into a skills directory so an AI coding agent loads the right procedure at the right time. Each skill is a `SKILL.md` with frontmatter plus step-by-step instructions.

## What a skill is

```
skills/
  security-review/
    SKILL.md        <- frontmatter (name, description) + instructions
```

The agent reads only the **name and description** up front. When a task matches the description, it loads the full instructions. That keeps context small and behavior consistent.

```markdown
---
name: security-review
description: Reviews code changes for security flaws. Use when asked for a security review...
---

# Security review
(instructions the agent follows)
```

## The skills in this repo

| Skill | What it does |
|-------|--------------|
| [`commit-message-writer`](skills/commit-message-writer/SKILL.md) | Writes clear Conventional Commit messages from a staged diff |
| [`security-review`](skills/security-review/SKILL.md) | Reviews code changes for security flaws (injection, authz, secrets, unsafe deserialization, SSRF) |
| [`test-writer`](skills/test-writer/SKILL.md) | Designs and writes focused unit tests for a function or module |
| [`readme-improver`](skills/readme-improver/SKILL.md) | Rewrites a project README so a stranger understands, installs and uses the project in five minutes |
| [`api-design-review`](skills/api-design-review/SKILL.md) | Reviews REST/JSON API designs for consistency, safety and evolvability |
| [`dependency-audit`](skills/dependency-audit/SKILL.md) | Audits project dependencies for vulnerabilities, abandonment and unnecessary weight |

## Install

Copy the skill folders you want into your agent's skills directory. For Claude Code that is `~/.claude/skills/` (global) or `.claude/skills/` (per project); other agents that support the format use their own directory (check your tool's docs).

```
git clone https://github.com/aixisstudio/claude-skills
cp -r claude-skills/skills/security-review ~/.claude/skills/
```

## Writing a good skill

1. **The description is the trigger.** Say what it does AND when to use it, in concrete terms. Vague descriptions never fire; greedy ones fire constantly.
2. **Procedure, not prose.** Numbered steps an agent can follow.
3. **State the output format.** Reviewers and users both benefit.
4. **Add negative rules** ("do not invent findings", "never claim tests pass unless run"). They prevent the most common failure modes.
5. **One skill, one job.** Split broad skills.
6. **Test it:** run the skill on a real task and watch where the agent drifts, then tighten the wording.

## Safety

A skill is instructions the agent follows with your permissions. Read third-party skills before installing, especially any that run commands or fetch URLs. Skills bundled with scripts can execute code.

## Related

[ai-coding-rules](https://github.com/aixisstudio/ai-coding-rules) | [system-prompts](https://github.com/aixisstudio/system-prompts) | [awesome-mcp-servers](https://github.com/aixisstudio/awesome-mcp-servers) | **[Wiretap](https://github.com/aixisstudio/Wiretap)**
