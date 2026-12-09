# Reading and requirements

Phase 2 (feature).

## Read in full, in parallel
- Ticket and every comment; sub-tasks and linked tickets (app work may live in a sub-task); parent epic.
- PRD and every page comment; each linked Confluence page and its comments.
- Designs; if the PRD says none, record that.
- Attachments and page images. The Jira connector returns no attachment content and Figma may be unreachable: list what you couldn't open, ask the user to drop it in `evidence/<KEY>/`, and don't act as if you'd seen it.
- Confluence comments aren't returned with the page: search `type = comment AND container = <pageId>` and read long ones in full. Zero comments is a finding; state it.
- Answers also arrive as page-body edits: note each page's version and last editor, re-check before each later gate.

## Requirements sheet
1. **Acceptance criteria**, numbered, with sources. The ticket's ACs set scope; other PRD stories are context and blast radius.
2. **Reconciliations**, each with what changed: AC beats ticket context; a later owner or design comment beats the PRD body; ticket ACs beat the epic on scope (if the epic calls it out of scope, add that to the product question).
3. **Open product points**: anything unanswered, PRD placeholders, ACs that depend on the backend. Never yours to decide, not even "default unless you object".
4. **Already compliant platform**: check both apps on `origin/main` per AC. A compliant platform gets QA cases and evidence, no code and no PR; say so in the plan.
