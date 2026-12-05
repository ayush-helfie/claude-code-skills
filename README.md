# claude-code-skills

A [Claude Code](https://claude.com/claude-code) plugin marketplace: a collection of installable plugins, each providing one or more skills.

## Adding this marketplace

```
/plugin marketplace add ayush-helfie/claude-code-skills
```

## Installing a plugin

```
/plugin install <plugin-name>@claude-code-skills
```

## Available skills

| Plugin | Skill | Description |
| --- | --- | --- |
| `mobile-ticket-workflows` | `shipping-feature-tickets` | Activates when you send a Jira key or link for a new-feature ticket. Takes it through both iOS and Android: full ticket and PRD read, brainstormed plan with QA test plan, parallel build, Opus code review, Maestro device QA on a locked simulator and emulator, evidence page for approval, then draft PRs and the Jira evidence comment. |

This table is populated as plugins are added under `plugins/`. See [CLAUDE.md](./CLAUDE.md) for the conventions to follow when adding or updating a plugin/skill.
