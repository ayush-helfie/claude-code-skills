# Reading and requirements

Read at the start of Phase 2.

## What to read, in full and in parallel

- The ticket and every ticket comment.
- Its sub-tasks and linked tickets (the app work may live in a sub-task).
- The parent epic.
- The PRD and every PRD page comment.
- Each linked Confluence page and its comments.
- The designs. If the PRD says there are none, record that.
- Attachments on the ticket and images on the pages. The Jira connector does not return attachment content, and Figma may not be reachable: list each file you could not open and ask the user to drop it into `evidence/<KEY>/`. Do not proceed as if you had seen it.

Product answers also arrive as edits to a page's body, not only as comments. Note each page's version and last editor, and re-check both before each later gate.

Confluence page comments are not returned with the page. Search for them (`type = comment AND container = <pageId>`), then read each long one in full. Zero comments is a finding; state it.

## Requirements sheet

1. **Acceptance criteria**, numbered, each with its source. The ticket's own ACs set the scope. When the PRD covers several stories, the other stories are context and blast radius, not work for this ticket.
2. **Reconciliations.** Where the ticket's context and its ACs disagree, the AC wins. Where a later comment from the ticket owner or design changes the PRD body, the comment wins. Where the epic and the ticket disagree on scope, the ticket's ACs win; list it, and include it in the product question if the epic calls the work out of scope. List each one with what changed.
3. **Open product points.** Anything the documents do not answer, including placeholders left in the PRD and ACs that only hold if the backend sends something. These are never yours to decide, not even as "default unless you object".
4. **One platform already complies.** Check both apps on `origin/main` against each AC. A platform that already meets them gets QA cases and evidence but no code change and no PR; say so in the plan.
