## What and why

<!-- One or two lines. -->

**Lane:** fast / full <!-- full = money, logins, roles, client or personal data, RLS or migrations, secrets, file uploads, anything that sends. In doubt, full. -->

## Every change (confirm each)

- [ ] Gate green: typecheck, lint with 0 warnings, tests, build
- [ ] Full lane only: the security review ran on this pull request
- [ ] Every new action, page or API checks the role on the server and validates input; money is worked out on the server
- [ ] A new table has RLS, proved with a non-admin key; soft-deleted tables filter `deleted_at`
- [ ] A paid call or a send has a server cap and cannot run twice on a retry or double-click
- [ ] Nothing duplicated: built on the app's own piece (its kit, the room's existing control) and team-kit
- [ ] Seen on the preview at phone and desk size; a public page in both themes and EN/AR
- [ ] A migration only adds; the handbook chapter and the release note are updated
