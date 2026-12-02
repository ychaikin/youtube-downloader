# GitHub Issues

Track issues and specs in `ychaikin/youtube-downloader`. Use `gh` from
this checkout. Before creating the first issue in a session, run
`gh repo view --json nameWithOwner` and verify the repository name.

- Publish a spec or ticket with `gh issue create --title "..." --body-file <file>`.
- Read a ticket and its discussion with `gh issue view <number> --comments`.
- List open tickets with `gh issue list --state open`. Use `--label` to filter by triage state.
- Link a child ticket to its parent with `gh issue edit <parent> --add-sub-issue <child>`.
- Record a dependency with `gh issue edit <child> --add-blocked-by <blocker>`.
  A ticket is ready to start when all its blockers are closed.
- Change triage labels with `gh issue edit <number> --add-label <label>` or `--remove-label <label>`.
- To close a ticket, post the reason with `gh issue comment <number> --body-file <file>`,
  then run `gh issue close <number>`.

PRs as a request surface: no.

## Wayfinding

Use one issue labeled `wayfinder:map` for the map. Link each ticket as a
sub-issue and label it `wayfinder:research`, `wayfinder:prototype`,
`wayfinder:grilling`, or `wayfinder:task`. Claim the first open,
unassigned ticket in map order whose blockers are closed. Assign it to
yourself before starting. When finished, comment with the result, close
the ticket, and add a short summary and link to the map.
