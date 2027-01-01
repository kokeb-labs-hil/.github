# Contributing to Kokeb Labs HIL

This applies to every repository in `kokeb-labs-hil` unless the repository has its own `CONTRIBUTING.md` (HIL Deck
has one). The full rules are the Kokeb Labs [engineering standard](https://kokeb-labs.github.io/handbook/); this
page is the short version. Where they differ, the standard wins.

## Before you start

- For anything larger than a small fix, open an issue first so we can agree on the approach.
- A change that touches hardware limits, signing, updates, leases or approvals needs the owner's approval in the
  pull request.
- A new tool for the stations is a depot entry, not a code change: see `hil-depot`'s README.

## Branches and pull requests

- The default branch is the only long-lived branch and only changes through pull requests.
- Branch as `feat/<topic>`, `fix/<topic>`, `docs/<topic>`, `ci/<topic>` or `chore/<topic>`.
- One change per pull request; prefer under about 400 changed lines and split larger work into a series.
- Fill in the pull request template: what changed, why, how you verified it.
- Pull requests are squash-merged. The title becomes the commit subject, so write it as one.
- Add an entry under `## [Unreleased]` in `CHANGELOG.md` for anything a user, a station or the hub would notice.
- A change that needs both the hub and the Deck is two pull requests, the hub's first (`hil-infrastructure`).

## Commit messages

- Subject in the imperative mood, under about 72 characters, no trailing period.
- An optional body after a blank line says why, not what.
- No attribution lines other than the sign-off below: no co-author lines for tools, no "generated with" footers.

## Sign-off (DCO)

If you contribute from outside the Kokeb Labs organisation, every commit carries a `Signed-off-by:` line certifying
the [Developer Certificate of Origin](https://developercertificate.org/): you wrote the change or have the right to
submit it. Add it with `git commit -s`. The name and email match the commit author; use your GitHub noreply address.
CI checks it; a pull request with an unsigned commit can't merge. Edits made in the GitHub web editor are signed off
automatically. Owners and members of the organisation need no sign-off on their own commits; a commit by anyone else
in their pull request still needs one.

To fix a missing sign-off on your branch: `git rebase --signoff <default branch>`, then force-push your branch.

Genuine commits of the bots listed in
[`ci-tools`](https://github.com/kokeb-labs/ci-tools/blob/main/tools/trusted_bots/bots.json) (Dependabot) need no
sign-off on the pull requests those bots open.

## CI

Every pull request must pass its repository's CI. Don't merge on red; fix the cause, or fix the check and say why.

## Hardware

If a change affects what a station does to hardware, say in the pull request which station and board you ran it on
and what you observed, or write "not verified on hardware" with the steps someone should run. Never raise a limit
or mark a signal `verified` without a measurement.

## Conduct and security

By taking part you agree to the [code of conduct](CODE_OF_CONDUCT.md). Report vulnerabilities privately as
[SECURITY.md](SECURITY.md) describes, never in an issue.
