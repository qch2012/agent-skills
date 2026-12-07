# Agent skills

Skills for AI coding agents, in the `SKILL.md` format used by Claude Code, Codex, and pi.

## Skills

- [`socratic-tutor`](socratic-tutor/SKILL.md): Socratic tutoring to mastery. It places you with a short diagnostic, keeps a skill map (levels 0–5), and schedules spaced reviews by date. It can teach from your own sources (PDFs, web pages, websites), keeps notes and a log of your mistakes for each topic, and ends with a final assessment.
  An enhanced version of the original `socratic-tutor` skill from Jane Street.

## Install

Copy a skill's folder into your agent's skills directory. For Claude Code:

```sh
cp -r socratic-tutor ~/.claude/skills/        # all projects
cp -r socratic-tutor <project>/.claude/skills/ # one project
```
