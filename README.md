# skills

Agent skills for Claude Code and other agents.

| Skill | What it does |
|---|---|
| [payload-vercel-auth](.claude/skills/payload-vercel-auth/SKILL.md) | Auth for Payload CMS 3 on Vercel: users and roles, secrets, csrf for preview deployments, email, API keys |

## Install

```bash
npx skills add nomonkeywork/skills --skill payload-vercel-auth      # into the current project
npx skills add nomonkeywork/skills --skill payload-vercel-auth -g   # global
```

Or clone and symlink:

```bash
git clone https://github.com/nomonkeywork/skills.git ~/nomonkey-skills
ln -s ~/nomonkey-skills/.claude/skills/payload-vercel-auth ~/.claude/skills/payload-vercel-auth
```
