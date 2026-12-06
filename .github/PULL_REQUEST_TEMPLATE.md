## Summary

<!-- What changes, in one or two sentences. -->

## Why

<!-- The problem this solves. Link the issue. -->

## How verified

- [ ] CI green
- [ ] Ran locally: <!-- tests, lint; or "n/a" -->
- [ ] On hardware: <!-- station, board, what was run and observed; or "not verified on hardware" plus the steps -->

## Safety and security

- [ ] Does not change hardware limits, leases, approvals, signing or the update path; or the owner has approved it
      below
- [ ] No secrets, keys, tokens, tailnet addresses or vendor files committed

## Checklist

- [ ] Every commit is signed off (`git commit -s`)
- [ ] The title is an imperative commit subject (it becomes the squash commit)
- [ ] One logical change; no unrelated edits
- [ ] README and `docs/` updated for any behaviour change
- [ ] `CHANGELOG.md` entry under `## [Unreleased]`
- [ ] Tests added or updated, including failure paths
