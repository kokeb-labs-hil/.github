# kokeb-labs-hil/.github

The front door and rulebook of the Kokeb Labs HIL organization.

| Path | What it is |
| --- | --- |
| [`profile/README.md`](profile/README.md) | The page shown at <https://github.com/kokeb-labs-hil> |
| [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), [`SECURITY.md`](SECURITY.md), [`SUPPORT.md`](SUPPORT.md), [`GOVERNANCE.md`](GOVERNANCE.md) | Community files. GitHub shows them in every repository that has none of its own |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE), [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Default issue forms and PR template for every repository |
| [`org/`](org/README.md) | Organization and repository settings, teams, security, Actions policy, rulesets and labels as code, with the script that applies them |
| [`APPLY.md`](APPLY.md) | How the settings are applied the first time, what the owner clicks, and the repository transfers |
| [`TRADEMARKS.md`](TRADEMARKS.md) | How the name and logo may be used |

The engineering standard is the Kokeb Labs [handbook](https://kokeb-labs.github.io/handbook/); the brand files are in
[`kokeb-labs/.github`](https://github.com/kokeb-labs/.github/tree/main/brand). This organization keeps its own `org/`
because it differs from the other three in two ways: base permission is *none* (access comes from teams that
mirror the lab's tailnet groups), and it allows the third-party actions the HIL repositories use.

Changes go through a pull request like any other repository.

## Licence

[MIT](LICENSE) for the contents of this repository. The Kokeb Labs name and logo are not covered by it; see
[TRADEMARKS.md](TRADEMARKS.md).
