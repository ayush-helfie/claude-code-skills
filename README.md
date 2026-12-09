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

## Getting updates automatically

Auto-update is off by default for third-party marketplaces. Turn it on once: run `/plugin`, open **Marketplaces**, select `claude-code-skills`, and enable auto-update. Claude Code then picks up each new plugin version automatically.

To update by hand instead, run both commands, then restart Claude Code. The first one only refreshes the marketplace's list of plugins; the second one updates your installed copy:

```
claude plugin marketplace update claude-code-skills
claude plugin update <plugin-name>@claude-code-skills
```

## Available skills

| Plugin | Skill | Description |
| --- | --- | --- |
| `mobile-ticket-workflows` | `shipping-tickets` | Activates when you send a Jira key or link for a feature or bug ticket in the mobile apps. Features: full ticket and PRD read, brainstormed plan with QA test plan, parallel build on iOS and Android. Bugs: reproduce on a matched device with logs, root cause, fix plan, before/after evidence on the affected platform. Both: Opus code review, Maestro device QA on a locked simulator and emulator, evidence page for approval, then draft PRs and the Jira evidence comment. |

This table is populated as plugins are added under `plugins/`. See [CLAUDE.md](./CLAUDE.md) for the conventions to follow when adding or updating a plugin/skill.
