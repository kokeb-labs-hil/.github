# Organization settings

At `https://github.com/organizations/kokeb-labs-hil/settings`. `hil_org.py` sets what the API allows: profile,
base permission, repository and Pages creation, forking, web sign-off, teams, the default code security
configuration and the Actions policy. The rest is done once by an owner in the UI and is marked **UI**. Same list
as [kokeb-labs' ORG-SETTINGS.md](https://github.com/kokeb-labs/.github/blob/main/org/ORG-SETTINGS.md), with the HIL
differences. Recheck once a year, and whenever an owner, admin or maintainer joins or leaves.

## The owner account

- [ ] Two-factor authentication with a passkey or hardware key, an authenticator app as backup; recovery codes
      offline.
- [ ] A signing key on the account; no classic personal access tokens.
- [ ] A **second owner** as soon as there is someone you trust.
- [ ] Email privacy on; commits use the GitHub noreply address.

## Profile

- [ ] Name, description, website: from `repos.json`. No public email: the contact route is the security policy.
- [ ] **UI:** avatar `kokeb-labs/.github` `brand/mark/avatar-500.png`.

## Authentication security

- [ ] **UI:** **Require two-factor authentication** for everyone in the organization.

## Member privileges

| Setting | Value | Why |
| --- | --- | --- |
| Base permissions | **No permission** | Access comes from teams; a member in no team sees nothing |
| Repository creation | Owners only | Every repository goes through `repos.json` |
| Repository forking | Don't allow forks of private repositories | Station code, tailnet policy and keys' handling stay inside |
| Pages creation | Off | Nothing HIL is published as a site |
| Admin repository permissions (**UI**) | Owners only can change visibility, delete or transfer repositories | Hard to undo |
| Delete or transfer issues (**UI**) | Owners only | |
| Team creation (**UI**) | Owners only | Teams mirror the tailnet groups |
| Members can create discussions (**UI**) | Yes | |

## Actions

| Setting | Value |
| --- | --- |
| Policies | `kokeb-labs-hil` actions and reusable workflows, GitHub-owned actions, and the actions in `actions-allowlist.json`. Verified creators off |
| Require actions to be pinned to a full commit SHA | On |
| Fork pull request workflows | Require approval for all outside collaborators |
| Workflow permissions | Read repository contents only; don't allow GitHub Actions to create or approve pull requests |
| Runners | GitHub-hosted only. No self-hosted runners until a station is meant to be one (then a runner group limited to the repository that needs it) |

## Code security

- [ ] **Code security > Configurations:** **GitHub recommended** is the default for new public repositories (the
      script sets it).
- [ ] **UI:** **Private vulnerability reporting** on for all new public repositories.
- [ ] **UI:** Dependabot alerts on for all new repositories, private ones included (Free allows it on private).

## Third-party access

- [ ] **OAuth app policy:** access restricted. Approve only what you use (the GitHub CLI).
- [ ] **Personal access tokens:** fine-grained only, approval required; block classic tokens. The depot publisher's
      token is fine-grained, for `hil-depot` only.
- [ ] **GitHub Apps:** only on the repositories that need them.

## Discussions

- [ ] **UI:** organization discussions on, source repository `.github`.

## Scaling up

- **Team plan:** rulesets and branch protection, code owners, draft pull requests and auto-merge on private
  repositories, and organization rulesets.
- **Add-ons on top of Team:** GitHub Secret Protection (secret scanning and push protection on private
  repositories) and GitHub Code Security (CodeQL on private repositories), each paid per active committer.
- **Private vulnerability reporting** only exists on public repositories, on any plan.
