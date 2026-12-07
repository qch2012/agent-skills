# Agent skills

Skills for AI coding agents, in the `SKILL.md` format used by Claude Code, Codex, and pi.

## Skills

- [`socratic-tutor`](socratic-tutor/SKILL.md): Socratic tutoring to mastery. It places you with a short diagnostic, keeps a skill map (levels 0–5), and schedules spaced reviews by date. It can teach from your own sources (PDFs, web pages, websites), keeps notes and a log of your mistakes for each topic, and ends with a final assessment.
  An enhanced version of the original `socratic-tutor` skill from Jane Street.

## Install

### Claude Code (plugin, updates from GitHub)

```
/plugin marketplace add qch2012/agent-skills
/plugin install qch2012-skills@qch2012-skills
```

The skill then appears as `qch2012-skills:socratic-tutor`. To get new versions automatically, open `/plugin`, go to **Marketplaces**, select `qch2012-skills`, and turn on auto-update. Otherwise run `/plugin marketplace update qch2012-skills`.

### Any agent (copy the folder)

Copy a skill's folder into your agent's skills directory. For Claude Code:

```sh
cp -r socratic-tutor ~/.claude/skills/        # all projects
cp -r socratic-tutor <project>/.claude/skills/ # one project
```
