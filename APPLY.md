# Applying the settings

Nothing here has been applied yet. The organization is empty, on the Free plan, and today has only the GitHub
defaults (no 2FA requirement, base permission *read*, members may create repositories, no teams). This page is the
order to apply everything in, the exact commands, and what only the owner can click.

Survey of the Kokeb Labs standard this follows: `/mnt/build/org-survey/SURVEY.md` on the dev host.

## 1. Decisions for the owner first

| # | Decision | Options | Suggested |
| --- | --- | --- | --- |
| 1 | **Plan and visibility** | (a) Free, private: teams, base permission none, 2FA, Actions policy and Dependabot work; **no rulesets**, no secret scanning, push protection, private vulnerability reporting, code owners or auto-merge on private repositories. Anyone in `hil-devs` (write) can push straight to the default branch. (b) Team plan (per member per month): rulesets, code owners, auto-merge on private repositories; secret scanning still needs the Secret Protection add-on. (c) Public: everything free, but publishes the station code, the tailnet policy (it holds a tailnet address), `docs/security/` findings and depot entries | (a) while you are the only member; (b) before the first `hil-devs` member joins. Not (c) without a review of what each repository exposes |
| 2 | `.github` visibility | Public: the profile and community files show to everyone and apply to every repository. Private: no profile and no inherited files | Public (written to hold no addresses, names of people or findings) |
| 3 | Verified creators in the Actions policy | The brief said "as kokeb-labs does"; kokeb-labs keeps them **off** and names every third-party action | Off (as written in `org/actions-allowlist.json`) |
| 4 | DCO sign-off | The Kokeb Labs standard requires `Signed-off-by:` and web sign-off; no HIL commit has one today | Adopt with the move: `policy.json` turns web sign-off on; add the DCO job to each repository's CI later |
| 5 | Default branch name | `hil-infrastructure` and `hil-depot` use `master`, `hil-deck` and `.github` use `main`. The rulesets use `~DEFAULT_BRANCH`, so either works | Leave as is; renaming `master` touches the depot publisher, docs and CI triggers |
| 6 | `N3b3x/mcc-usb-erb24` | Stays in your account, moves here, or moves to `kokeb-labs-drivers` | Decide separately; nothing below depends on it |

## 2. Before anything is applied

Fix in `hil-infrastructure` (another agent's repository; not edited here):

- `.github/workflows/build-pi-image.yml` lines 18 and 30 use `actions/checkout@v4` and `actions/upload-artifact@v4`,
  not full SHAs. With **SHA pinning required** that workflow stops starting. Pin them (the other workflows already
  use `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1`).

Should be fixed in `hil-deck`, not blocking:

- `release.yml` line 85 pins `dtolnay/rust-toolchain` to a branch head, not a release tag, which fails question 2
  of the Kokeb Labs action checklist. Replace it with a `run:` step (`rustup toolchain install stable --profile
  minimal`) or pin a tagged commit.

## 3. Order

| Step | Who | What |
| --- | --- | --- |
| 1 | Owner, **UI** | Require 2FA (4.1). Today the organization has 1 member and 0 members without 2FA, so nobody is removed |
| 2 | Owner, terminal | Give `gh` the `admin:org` scope: `gh auth refresh -h github.com -s admin:org` |
| 3 | Owner | Create and push `.github` (4.2) |
| 4 | Owner | Plan, then apply the organization part (4.3) |
| 5 | Owner, **UI** | The UI-only items (5) |
| 6 | Owner | Transfer the three repositories (6), one at a time, each followed by its follow-ups |
| 7 | Owner | Apply the repository part for each moved repository (4.3), add people to teams (4.4) |
| 8 | Agents, by PR | Update references in the moved repositories (7) |
| 9 | Owner | `python3 org/hil_org.py --check` ends with `0 change(s) pending` |

## 4. Commands

### 4.1 Two-factor authentication (UI only)

Settings > Authentication security > *Require two-factor authentication for everyone in the kokeb-labs-hil
organization*. No API can set it. Check afterwards:

```bash
gh api orgs/kokeb-labs-hil --jq .two_factor_requirement_enabled    # true
```

### 4.2 The `.github` repository

```bash
cd /home/desk-reserver/kokeb-labs-hil-github
gh repo create kokeb-labs-hil/.github --public --source . --push \
  --description "Kokeb Labs HIL organization profile, community files, issue and pull request templates, and settings as code."
```

Needs the `repo` scope only.

### 4.3 The settings script

`org/hil_org.py` is `kokeb-labs/.github/org/kokeb_org.py` with a `teams` section added. It does a dry run unless
given `--apply`.

```bash
python3 org/hil_org.py                                   # read every line of the plan
python3 org/hil_org.py --apply                           # organization and every repository that exists
python3 org/hil_org.py --repo hil-deck --apply           # after a transfer, one repository
python3 org/hil_org.py --check                           # 0 change(s) pending
```

A dry run with today's token (no `admin:org`) already works for the `settings`, `teams`, `security` and `labels`
sections; it shows 4 organization changes (member privileges and profile, three teams) and 1 security change.
The `actions` section stops with HTTP 403 until step 2 of the order.

| Section | Scope needed | What it does |
| --- | --- | --- |
| `settings` | `admin:org` for the organization, `repo` for repositories | Profile, base permission none, owners-only repository creation, no Pages, no private forks, web sign-off; squash-only merge settings per repository |
| `teams` | `admin:org` | Creates `hil-admins`, `hil-maintainers`, `hil-devs`; gives each its role on every repository |
| `security` | `admin:org` for the default configuration, `repo` for repositories | "GitHub recommended" as default for new public repositories; per repository Dependabot alerts and security updates, and on public ones secret scanning, push protection, private vulnerability reporting, CodeQL |
| `actions` | `admin:org` | Selected actions: GitHub-owned, `kokeb-labs-hil/*`, the four allow-listed actions; SHA pinning required; read-only workflow token; no PR approval by workflows; fork runs need approval |
| `rulesets` | `repo` | `main-integrity`, `main-review`, `main-checks`, `release-tags` on each **public** repository; skipped on private ones on Free |
| `labels` | `repo` | The 25 labels in `org/labels.json` |

### 4.4 The same settings as raw calls

For review, or to apply by hand. All are writes; run them only as the owner.

```bash
ORG=kokeb-labs-hil

# Organization (admin:org)
gh api -X PATCH orgs/$ORG --input - <<'JSON'
{"name": "Kokeb Labs HIL",
 "description": "Hardware-in-the-loop stations, their software, the tool depot and the HIL Deck app.",
 "blog": "https://kokeb-labs.github.io",
 "default_repository_permission": "none",
 "members_can_create_repositories": false, "members_can_create_public_repositories": false,
 "members_can_create_private_repositories": false,
 "members_can_create_pages": false, "members_can_create_public_pages": false, "members_can_create_private_pages": false,
 "members_can_fork_private_repositories": false, "web_commit_signoff_required": true,
 "deploy_keys_enabled_for_repositories": false}
JSON

# Teams (admin:org)
for t in hil-admins hil-maintainers hil-devs; do
  gh api -X POST orgs/$ORG/teams -f name=$t -f privacy=closed \
    -f description="$(jq -r --arg t $t '.teams[$t].description' org/teams.json)"
done
# Team roles, per repository once it is in the organization (API names: push = write, pull = read)
for r in hil-infrastructure hil-depot hil-deck; do
  gh api -X PUT orgs/$ORG/teams/hil-admins/repos/$ORG/$r      -f permission=admin
  gh api -X PUT orgs/$ORG/teams/hil-maintainers/repos/$ORG/$r -f permission=maintain
  gh api -X PUT orgs/$ORG/teams/hil-devs/repos/$ORG/$r        -f permission=push
done
gh api -X PUT orgs/$ORG/teams/hil-admins/repos/$ORG/.github      -f permission=admin
gh api -X PUT orgs/$ORG/teams/hil-maintainers/repos/$ORG/.github -f permission=maintain
gh api -X PUT orgs/$ORG/teams/hil-devs/repos/$ORG/.github        -f permission=triage
# People: invites them to the organization if they are not members yet
gh api -X PUT orgs/$ORG/teams/hil-devs/memberships/<login> -f role=member

# Actions (admin:org)
gh api -X PUT orgs/$ORG/actions/permissions --input - <<'JSON'
{"enabled_repositories": "all", "allowed_actions": "selected", "sha_pinning_required": true}
JSON
gh api -X PUT orgs/$ORG/actions/permissions/selected-actions --input - <<'JSON'
{"github_owned_allowed": true, "verified_allowed": false,
 "patterns_allowed": ["Swatinem/rust-cache@*", "astral-sh/setup-uv@*", "dtolnay/rust-toolchain@*",
                      "kokeb-labs-hil/*", "tauri-apps/tauri-action@*"]}
JSON
gh api -X PUT orgs/$ORG/actions/permissions/workflow --input - <<'JSON'
{"default_workflow_permissions": "read", "can_approve_pull_request_reviews": false}
JSON
gh api -X PUT orgs/$ORG/actions/permissions/fork-pr-contributor-approval -f approval_policy=all_external_contributors

# Default code security configuration for new public repositories (admin:org)
ID=$(gh api orgs/$ORG/code-security/configurations --jq '.[] | select(.name=="GitHub recommended") | .id')
gh api -X PUT orgs/$ORG/code-security/configurations/$ID/defaults -f default_for_new_repos=public

# Per repository (repo scope)
R=$ORG/hil-deck
gh api -X PATCH repos/$R --input - <<'JSON'
{"has_issues": true, "has_wiki": false, "has_projects": false,
 "allow_squash_merge": true, "allow_merge_commit": false, "allow_rebase_merge": false,
 "squash_merge_commit_title": "PR_TITLE", "squash_merge_commit_message": "PR_BODY",
 "delete_branch_on_merge": true, "allow_update_branch": true, "web_commit_signoff_required": true}
JSON
gh api -X PUT repos/$R/vulnerability-alerts
gh api -X PUT repos/$R/automated-security-fixes
gh api -X PUT repos/$R/actions/permissions/workflow -f default_workflow_permissions=read -F can_approve_pull_request_reviews=false
# Public repositories only (Free plan):
gh api -X PATCH repos/$R --input - <<'JSON'
{"security_and_analysis": {"secret_scanning": {"status": "enabled"}, "secret_scanning_push_protection": {"status": "enabled"}}}
JSON
gh api -X PUT repos/$R/private-vulnerability-reporting
for f in main-integrity main-review.solo release-tags; do gh api -X POST repos/$R/rulesets --input org/rulesets/$f.json; done
# main-checks: replace "@REQUIRED_CHECKS@" with [{"context": "gate", "integration_id": 15368}] first
# Labels
jq -c '.[]' org/labels.json | while read -r l; do echo "$l" | gh api -X POST repos/$R/labels --input - ; done
```

## 5. UI-only items (owner)

At `https://github.com/organizations/kokeb-labs-hil/settings`:

- [ ] **Authentication security:** require two-factor authentication (4.1).
- [ ] **Member privileges:** admin repository permissions: only owners change visibility, delete or transfer;
      issue deletion and transfer: owners only; team creation: owners only; members can create discussions: on.
- [ ] **Code security > Global settings:** private vulnerability reporting on for new public repositories;
      Dependabot alerts on for new repositories (private ones included).
- [ ] **Third-party access:** OAuth app access restricted (approve the GitHub CLI only); personal access tokens:
      fine-grained with approval, classic blocked; GitHub Apps only on chosen repositories.
- [ ] **Discussions:** organization discussions on, source repository `.github`.
- [ ] **Profile:** avatar from `kokeb-labs/.github` `brand/mark/avatar-500.png`. Leave the public email empty.
- [ ] **Billing:** decision 1. Free includes 2,000 Actions minutes a month for private repositories; macOS minutes
      count 10 times and Windows 2 times, so one `hil-deck` release (Linux, macOS, Windows) uses a visible share.
      Public repositories use no minutes.
- [ ] **Runners:** keep GitHub-hosted only. `build-pi-image.yml` uses `ubuntu-24.04-arm`, which private
      repositories on Free can use within the minutes above.

## 6. Repository transfers

All three exist and are private (checked with `gh repo view`, 2026-12-05):

| Repository | Default branch | Open PRs | Secrets, variables, deploy keys, webhooks, releases |
| --- | --- | --- | --- |
| `N3b3x/hil-infrastructure` | `master` | 0 | none |
| `kokeb-labs/hil-depot` | `master` | 1 (#1, waiting for licences) | none |
| `kokeb-labs/hil-deck` | `main` | 0 | none |

The commands (writes, owner only, `repo` scope; you are admin on each source and owner of the target):

```bash
gh api -X POST repos/kokeb-labs/hil-deck/transfer          -f new_owner=kokeb-labs-hil
gh api -X POST repos/N3b3x/hil-infrastructure/transfer     -f new_owner=kokeb-labs-hil
gh api -X POST repos/kokeb-labs/hil-depot/transfer         -f new_owner=kokeb-labs-hil   # last, see below
```

What a transfer keeps and what it does not:

- Issues, pull requests (with reviews), history, stars and Actions history move. GitHub redirects the old web and
  git URLs until someone creates a repository with the old name in the old place; never do that.
- Team access does not move: run `python3 org/hil_org.py --repo <name> --apply` right after each transfer.
- Settings applied per repository (merge settings, Dependabot) move; rulesets stay off while private on Free.
- `kokeb-labs/.github/org/repos.json` does not list `hil-depot` or `hil-deck`, so nothing has to be removed there.

Follow-ups per repository:

| Repository | After the transfer |
| --- | --- |
| `hil-deck` | Update the clone's remote; no GitHub releases or attestations exist yet, so no old signer identity to keep. `scripts/pull-release.sh` defaults to `kokeb-labs/hil-deck` (`HIL_DECK_REPO`): change it before the first GitHub release |
| `hil-infrastructure` | Update remotes on the dev host and on every station or ops checkout that pulls from GitHub. Fix `build-pi-image.yml` pinning first (section 2) |
| `hil-depot` | **The publisher stops until reinstalled.** A fine-grained token belongs to one owner (`kokeb-labs`), so it loses access after the move. Make a new fine-grained token with resource owner `kokeb-labs-hil`, only `hil-depot`, Contents read, Pull requests read, Commit statuses write (as in `hil-infrastructure/docs/team-access.md`), then on the ops station: `sudo deploy/depot-publisher/install.sh kokeb-labs-hil/hil-depot N3b3x`. Check the `hil-depot/publish` status appears on PR #1. Do this one last and when no tool publish is pending |

For every checkout:

```bash
git remote set-url origin https://github.com/kokeb-labs-hil/<repo>.git   # or git@github.com:kokeb-labs-hil/<repo>.git
```

## 7. References to change after the transfers

From `git grep` (tracked and untracked files, `.claude/worktrees` left out) in `/home/desk-reserver/hil-infrastructure`,
`/home/desk-reserver/hil-depot` and `/home/desk-reserver/hil-deck` on 2026-12-05. Not edited here: other agents are
working in those repositories. New path for each: `kokeb-labs-hil/<repo>`. Note `kokeb-labs/hil-infrastructure`
never existed (the repository is `N3b3x/hil-infrastructure`); those links are broken today and become right after
the move.

### Must change

| File | Line | Reference |
| --- | --- | --- |
| `hil-deck/.github/workflows/ci.yml` | 23 | org name only: comment: the kokeb-labs organisation allows GitHub's own actions plus a short list |
| `hil-deck/CHANGELOG.md` | 12 | kokeb-labs/hil-deck, kokeb-labs/hil-infrastructure |
| `hil-deck/CHANGELOG.md` | 14 | kokeb-labs/hil-deck |
| `hil-deck/CHANGELOG.md` | 66 | kokeb-labs/hil-deck |
| `hil-deck/CHANGELOG.md` | 67 | kokeb-labs/hil-deck |
| `hil-deck/CHANGELOG.md` | 68 | kokeb-labs/hil-deck |
| `hil-deck/CHANGELOG.md` | 69 | kokeb-labs/hil-deck |
| `hil-deck/CONTRIBUTING.md` | 14 | kokeb-labs/hil-infrastructure |
| `hil-deck/CONTRIBUTING.md` | 15 | kokeb-labs/hil-infrastructure |
| `hil-deck/CONTRIBUTING.md` | 72 | kokeb-labs/hil-infrastructure |
| `hil-deck/README.md` | 12 | kokeb-labs/hil-deck |
| `hil-deck/README.md` | 13 | kokeb-labs/hil-infrastructure |
| `hil-deck/README.md` | 55 | kokeb-labs/hil-deck |
| `hil-deck/README.md` | 56 | kokeb-labs/hil-infrastructure |
| `hil-deck/README.md` | 108 | kokeb-labs/hil-infrastructure |
| `hil-deck/RELEASING.md` | 4 | kokeb-labs/hil-infrastructure |
| `hil-deck/RELEASING.md` | 5 | kokeb-labs/hil-infrastructure |
| `hil-deck/RELEASING.md` | 116 | kokeb-labs/hil-deck |
| `hil-deck/RELEASING.md` | 215 | kokeb-labs/hil-infrastructure |
| `hil-deck/desktop/Cargo.toml` | 13 | kokeb-labs/hil-deck |
| `hil-deck/desktop/README.md` | 3 | kokeb-labs/hil-infrastructure |
| `hil-deck/desktop/README.md` | 4 | kokeb-labs/hil-infrastructure |
| `hil-deck/desktop/core/src/links.rs` | 28 | kokeb-labs/hil-depot |
| `hil-deck/desktop/src-tauri/tauri.conf.json` | 37 | kokeb-labs/hil-deck |
| `hil-deck/scripts/lib.sh` | 25 | kokeb-labs/hil-infrastructure |
| `hil-deck/scripts/pull-release.sh` | 9 | kokeb-labs/hil-deck |
| `hil-deck/scripts/pull-release.sh` | 21 | kokeb-labs/hil-deck |
| `hil-depot/README.md` | 66 | N3b3x/hil-infrastructure |
| `hil-infrastructure/.github/workflows/hub-ci.yml` | 3 | kokeb-labs/hil-deck |
| `hil-infrastructure/deck/README.md` | 4 | kokeb-labs/hil-deck |
| `hil-infrastructure/deploy/depot-publisher/install.sh` | 4 | kokeb-labs/hil-depot |
| `hil-infrastructure/deploy/depot-publisher/install.sh` | 72 | kokeb-labs/hil-depot |
| `hil-infrastructure/deploy/pi-bench/hil-hub.service` | 5 | kokeb-labs/hil-deck |
| `hil-infrastructure/deploy/pi-bench/install-deck-ui.sh` | 15 | kokeb-labs/hil-deck |
| `hil-infrastructure/depot/README.md` | 3 | kokeb-labs/hil-depot |
| `hil-infrastructure/depot/README.md` | 104 | kokeb-labs/hil-depot |
| `hil-infrastructure/depot/repo/README.md` | 24 | kokeb-labs/hil-depot |
| `hil-infrastructure/depot/repo/README.md` | 81 | N3b3x/hil-infrastructure |
| `hil-infrastructure/docs/architecture/access-blueprint.md` | 263 | kokeb-labs/hil-deck |
| `hil-infrastructure/docs/architecture/deployment.md` | 259 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/depot-architecture.html` | 143 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/depot-architecture.html` | 233 | org name only: invite to kokeb-labs, add to team hil-devs |
| `hil-infrastructure/docs/depot-architecture.html` | 239 | org name only: Remove them from kokeb-labs |
| `hil-infrastructure/docs/depot-architecture.html` | 428 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/depot-architecture.html` | 447 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/depot-architecture.html` | 456 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/depot-architecture.html` | 458 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/hil-deck.md` | 61 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/hil-deck.md` | 252 | kokeb-labs/hil-deck |
| `hil-infrastructure/docs/hil-deck.md` | 330 | kokeb-labs/hil-deck |
| `hil-infrastructure/docs/hub-api.md` | 5 | kokeb-labs/hil-deck |
| `hil-infrastructure/docs/security/threat-model.md` | 40 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/team-access.md` | 17 | org name only: `hil-devs` team in kokeb-labs |
| `hil-infrastructure/docs/team-access.md` | 75 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/team-access.md` | 89 | org name only: GitHub org kokeb-labs. Already set: base permission Read, 2FA, forking off |
| `hil-infrastructure/docs/team-access.md` | 98 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/team-access.md` | 101 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/team-access.md` | 112 | org name only: invite them to kokeb-labs and add them to the team hil-devs |
| `hil-infrastructure/docs/team-access.md` | 115 | kokeb-labs/hil-depot |
| `hil-infrastructure/docs/team-access.md` | 124 | org name only: Remove them from kokeb-labs |
| `hil-infrastructure/firmware/libraries/HilBoard/library.properties` | 8 | N3b3x/hil-infrastructure |
| `hil-infrastructure/src/hil/hub/__init__.py` | 1 | kokeb-labs/hil-deck |
| `hil-infrastructure/src/hil/hub/app.py` | 1 | kokeb-labs/hil-deck |
| `hil-infrastructure/src/hil/hub/uidir.py` | 1 | kokeb-labs/hil-deck |

### Change with care

| File | Line | Reference |
| --- | --- | --- |
| `hil-infrastructure/schemas/arm-action.schema.json` | 3 | N3b3x/hil-infrastructure |
| `hil-infrastructure/schemas/hil-kit.schema.json` | 3 | N3b3x/hil-infrastructure |
| `hil-infrastructure/schemas/hil-report.schema.json` | 3 | N3b3x/hil-infrastructure |
| `hil-infrastructure/schemas/io-provider.schema.json` | 3 | N3b3x/hil-infrastructure |
| `hil-infrastructure/schemas/routine.schema.json` | 3 | N3b3x/hil-infrastructure |
| `hil-infrastructure/schemas/station-manifest.schema.json` | 3 | N3b3x/hil-infrastructure |
| `hil-infrastructure/src/hil/signing.py` | 35 | N3b3x/hil-infrastructure |

### Not moving (other repositories)

| File | Line | Reference |
| --- | --- | --- |
| `hil-depot/entries/mcc-erb24-stack-linux-aarch64/1.2.1+erb24.3d5fe6e.yaml` | 26 | N3b3x/mcc-usb-erb24 |
| `hil-depot/entries/mcc-erb24-stack-linux-x86_64/1.2.1+erb24.3d5fe6e.yaml` | 26 | N3b3x/mcc-usb-erb24 |
| `hil-infrastructure/docs/pi-setup.md` | 51 | N3b3x/hsp-core |
| `hil-infrastructure/docs/repo-kits.md` | 46 | N3b3x/hsp-core |
| `hil-infrastructure/docs/station-ui-and-agents.md` | 195 | N3b3x/hsp-core |
| `hil-infrastructure/manifests/providers/mcc-usb-erb24.yaml` | 5 | N3b3x/mcc-usb-erb24 |
| `hil-infrastructure/pyproject.toml` | 14 | N3b3x/mcc-usb-erb24 |
| `hil-infrastructure/src/hil/intake.py` | 7 | N3b3x/hsp-core |
| `hil-infrastructure/tools/depot-build/erb24-stack.sh` | 27 | N3b3x/mcc-usb-erb24 |
| `hil-infrastructure/tools/image_sbom.py` | 65 | N3b3x/mcc-usb-erb24 |

Notes on the tables:

- **`signing.py` line 35** is the in-toto predicate type of signed station reports, and it is checked on read
  (line 152). Changing it makes every report signed before the change fail verification. Keep it as it is (it is an
  identifier, not a link), or accept both values for a while.
- **Schema `$id` values** are identifiers. Change all six together, or leave them; nothing has to resolve them.
- **`hil-deck/CHANGELOG.md` lines 66 to 69** are compare and commit links; they keep working through the redirect
  but should be updated.
- **`hil-deck/desktop/src-tauri/tauri.conf.json` lines 36 and 41** (`publisher`, `copyright`: `kokeb-labs`) name the
  company, not the GitHub organization: leave them.
- **`N3b3x` as a login** (`deploy/depot-publisher/install.sh` solo owner argument, `intake.py` line 8
  `trusted_authors`, `tests/test_station_ui.py`) is a person, not a repository path: unchanged.
- **Depot entries** that mention `N3b3x/mcc-usb-erb24` are reviewed, published records: never edit them in place.
- **`docs/team-access.md`** also describes the GitHub side of joining and leaving (lines 17, 75, 89, 98 to 101,
  112, 115, 124): rewrite it for `kokeb-labs-hil` and its three teams, base permission none instead of read.

## 8. Gaps against the Kokeb Labs standard (later pull requests in each repository)

| Rule | `hil-infrastructure` | `hil-depot` | `hil-deck` |
| --- | --- | --- | --- |
| KB-REPO-001: README, LICENSE, CHANGELOG, `.github/CODEOWNERS` | no LICENSE, CHANGELOG, CODEOWNERS | no LICENSE, CHANGELOG, CODEOWNERS | no LICENSE, CODEOWNERS |
| `.github/dependabot.yml` for Actions | missing | missing | missing |
| One `gate` job as the required check | no (`lint`, `test`, `audit-sbom`, `container-smoke`; `hub-ci`: `hub`) | no (`entries`) | no (`tooling`, `ui`, `rust`, `desktop-linux`) |
| DCO job | no | no | no |

Until a repository has a `gate` job, its `required_checks` in `org/repos.json` stays `[]`. A private licence (no
LICENSE file) is a valid choice for private repositories; say so in each README if that is the intent.
