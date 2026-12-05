# Reading and requirements

Read at the start of Phase 2.

## What to read, in full and in parallel

- The ticket and every ticket comment.
- The parent epic.
- The PRD and every PRD page comment.
- Each linked Confluence page and its comments.
- The designs. If the PRD says there are none, record that.

Confluence page comments are not returned with the page. Search for them (`type = comment AND container = <pageId>`), then read each long one in full. Zero comments is a finding; state it.

## Requirements sheet

1. **Acceptance criteria**, numbered, each with its source. The ticket's own ACs set the scope. When the PRD covers several stories, the other stories are context and blast radius, not work for this ticket.
2. **Reconciliations.** Where the ticket's context and its ACs disagree, the AC wins. Where a later comment from the ticket owner or design changes the PRD body, the comment wins. List each one with what changed.
3. **Open product points.** Anything the documents do not answer, including placeholders left in the PRD and ACs that only hold if the backend sends something. These are never yours to decide, not even as "default unless you object".
