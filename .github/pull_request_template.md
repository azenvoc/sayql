## What changes

<!-- What is different for the person using SayQL, and why? Link the issue, e.g. "Fixes #12". -->

## How I checked it

<!-- What you ran or tried. UI changes: a screenshot or short video. -->

- [ ] I commented on the issue to claim it, and checked the open pull requests first
- [ ] `pnpm check` passes, and the change follows [AGENTS.md](../AGENTS.md)
- [ ] Tests added or updated (a bug fix has a test that fails without it)
- [ ] No new lint exceptions, or each one is `#[expect(..., reason = "...")]` / `-- reason` and explained here
- [ ] Read-only safety, never-send columns, masking, keychain storage and "no table rows to the AI" are unaffected, or the change has tests showing the old refusals still refuse
- [ ] Docs updated if behaviour changed (`docs-site/pages`, `docs/ARCHITECTURE.md`)
- [ ] No real passwords, keys, hostnames or personal data in code, tests or screenshots
