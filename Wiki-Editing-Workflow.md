# Wiki Editing Workflow

Use this workflow to keep wiki history clean and onboarding-friendly.

## Goals

- One logical topic per commit
- No mixed refactor + content + rename in one commit
- Keep page names stable and descriptive

## Recommended Flow

1. Sync wiki repo (`git pull --ff-only`)
2. Create a branch for one topic
3. Edit only related pages
4. Run quick link/content sanity check
5. Commit with `docs(wiki): ...`
6. Open PR and squash-merge

## Commit Hygiene Rules

- Prefer small commits (single intent)
- If page is renamed, commit rename separately
- Avoid mass formatting-only changes mixed with semantic edits
- Keep navigation updates (`_Sidebar`, `Home`) in same PR as new page

## Suggested PR Checklist

- [ ] examples/ports/paths match current code
- [ ] auth behavior matches (`REQUIRE_API_KEY`, `ALLOW_QUERY_API_KEY`)
- [ ] API fields match current contract
- [ ] new page linked from `Home` and `_Sidebar` if relevant
