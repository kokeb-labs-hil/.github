# Governance

## Roles

| Role | Who | Can |
| --- | --- | --- |
| Owner | Organization owners | Everything, including settings, rulesets, keys and releases |
| Admin | `hil-admins` team (lab admins) | Admin on every HIL repository |
| Maintainer | `hil-maintainers` team | Review and merge pull requests, triage issues, cut releases |
| Developer | `hil-devs` team | Branches, pull requests and reviews |

The teams mirror the lab's tailnet groups (`hil-infrastructure/deploy/tailnet/policy.hujson`): joining or leaving
the lab changes both, in the same checklist (`hil-infrastructure/docs/team-access.md`).

## How decisions are made

- **Day to day:** in pull requests. A maintainer merges when CI passes and the change follows the
  [engineering standard](https://kokeb-labs.github.io/handbook/).
- **Design:** a decision record in the repository it affects, proposed in a pull request.
- **Hardware safety and keys:** the owner decides. Changes to limits, signing, update or approval paths need the
  owner's approval in the pull request.
- **Disagreements:** discussed in the pull request. If maintainers still disagree, the owners decide and record why.

## Settings

The organization's settings, teams, rulesets, Actions policy and labels are kept as code in [`org/`](org/README.md)
and changed by pull request here.

## Contributions and licence

Contributions are accepted under the repository's licence with a Developer Certificate of Origin sign-off on every
commit; see [CONTRIBUTING.md](CONTRIBUTING.md#sign-off-dco). There is no contributor licence agreement.
