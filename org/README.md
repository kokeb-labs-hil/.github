# Settings as code

`kokeb-labs-hil` holds everything HIL: the station software, the tool depot and HIL Deck. Its organization
settings, teams, repository settings, security features, Actions policy, rulesets and labels are declared here and
applied by one script, so a new repository is set up the same way as the first one and drift shows up in a dry run.

The files and the script follow
[`kokeb-labs/.github/org/`](https://github.com/kokeb-labs/.github/blob/main/org/README.md) (same format, same
behaviour). This organization keeps its own copy because it differs in three ways:

- **Base permission is none.** A member sees only what their team gives them ([`teams.json`](teams.json)).
- **Teams.** `hil-admins`, `hil-maintainers` and `hil-devs` mirror the lab's tailnet groups.
- **Its own Actions allow-list** with the four third-party actions the HIL repositories use.

| File | Declares |
| --- | --- |
| [`policy.json`](policy.json) | Member privileges, the default code security configuration, repository settings, the review mode, the default required check, the Actions token policy |
| [`repos.json`](repos.json) | The organization's profile, the Actions patterns it allows besides its own repositories, and one entry per repository (kind, description, topics, required checks) |
| [`teams.json`](teams.json) | The teams, which tailnet group each mirrors, and its role on every repository |
| [`labels.json`](labels.json) | The label set |
| [`rulesets/`](rulesets) | Branch and tag rulesets |
| [`actions-allowlist.json`](actions-allowlist.json) | Which third-party actions may run, and SHA pinning |
| [`ORG-SETTINGS.md`](ORG-SETTINGS.md) | Settings the API can't set, done once by an owner in the GitHub UI |

## Running it

Requires `gh` authenticated as an organization owner with the `admin:org` scope (for the Actions and code security
sections), and Python 3.9 or newer.

```bash
python3 org/hil_org.py                            # plan (writes nothing)
python3 org/hil_org.py --apply                    # write the changes
python3 org/hil_org.py --repo hil-deck            # one repository
python3 org/hil_org.py --section teams            # one section: settings, teams, security, actions, rulesets, labels
python3 org/hil_org.py --check                    # exit 1 on any drift
```

It compares before it writes, so re-running is safe. Teams, labels and rulesets that aren't declared here are
reported and left alone. Team membership is not kept here, because it names people: an owner adds people (see
`hil-infrastructure/docs/team-access.md`).

## Adding a repository

1. Create it (an owner; members can't create repositories).
2. Add its entry in `repos.json`, in a pull request. A repository whose CI has no `gate` job yet gets
   `"required_checks": []` until it does.
3. After the merge, an owner runs `python3 org/hil_org.py --repo <name> --apply`.

## Trying out a new action

Actions may only come from GitHub, from `kokeb-labs-hil` itself, or from the third-party actions in
[`actions-allowlist.json`](actions-allowlist.json), and every one must be pinned to a full commit SHA. A pull
request that adds an action answers the five questions of the
[Kokeb Labs checklist](https://github.com/kokeb-labs/.github/blob/main/org/README.md#trying-out-a-new-action):
who maintains it, is the SHA on a release tag, what does it run, what can it touch, who keeps it current. After the
merge an owner runs `python3 org/hil_org.py --section actions --apply`.

To call `kokeb-labs/ci-tools` reusable workflows, add `"kokeb-labs/*"` to `actions_patterns` in `repos.json`, as
the drivers' organization does.

## What every repository gets

| Section | Setting |
| --- | --- |
| Merging | Squash only; the PR title and body become the commit; head branches deleted on merge; auto-merge allowed (public, or any repository on a paid plan); "update branch" offered |
| Web edits | Sign-off required |
| Features | Issues on; wiki and classic projects off; Discussions only on `.github` |
| Teams | `hil-admins` admin, `hil-maintainers` maintain, `hil-devs` write (triage on `.github`) |
| Security (public repositories) | Secret scanning, push protection, Dependabot alerts, Dependabot security updates, private vulnerability reporting, CodeQL default setup |
| Security (private repositories) | Dependabot alerts and security updates; the rest needs a paid plan on private repositories |
| Actions | Workflow token read-only by default; workflows can't approve pull requests; runs from outside contributors' forks wait for approval |

## Rulesets

| Ruleset | Applies to | Rules | Bypass |
| --- | --- | --- | --- |
| `main-integrity` | default branch | no deletion, no force push, linear history, signed commits | none |
| `main-review` | default branch | changes only through a pull request, conversations resolved, squash only; reviews per the review mode | none in solo mode; owners through a pull request in team mode |
| `main-checks` | default branch | the required checks pass (default `gate`), reported by GitHub Actions only | none |
| `release-tags` | `v*.*.*` and `deck-v*.*.*` tags | once created, nobody moves or deletes them | owners, to fix a mistake |

The rulesets target `~DEFAULT_BRANCH`, so they hold for `master` (`hil-infrastructure`, `hil-depot`) and `main`
(`hil-deck`, `.github`) alike. Signed commits cost nothing: GitHub signs every squash merge.

**GitHub Free** enforces rulesets on public repositories only, and has no organization rulesets. The script
applies a copy to each public repository and says which private ones it can't protect. `hil-depot` does not depend
on them: its publisher checks the approval rules itself through the API.

## Review mode

`policy.json` has `"review_mode": "solo"` while one person maintains the repositories: a pull request is required,
no approval. When a second maintainer joins:

1. Add them to `hil-maintainers`.
2. Change every `.github/CODEOWNERS` to `* @kokeb-labs-hil/hil-maintainers`.
3. Set `"review_mode": "team"` and run `--apply`. Pull requests then need one approving review from a code owner,
   after the last push.
