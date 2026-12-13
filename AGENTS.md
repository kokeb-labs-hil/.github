# AGENTS.md

`kokeb-labs-hil/.github` holds the organization profile, the community files every HIL repository inherits and the
`org/` settings as code. Agents working here or in any HIL repository follow the Kokeb Labs handbook's
[agents page](https://kokeb-labs.github.io/handbook/standards/agents/) and the repository's own `AGENTS.md`.

## This repository

- `org/`: settings, teams, security, Actions policy, rulesets and labels for `kokeb-labs-hil`. Agents may run
  `python3 org/hil_org.py` without `--apply` to show the plan; only an organization owner runs it with `--apply`.
- `profile/README.md`: the organization page. It is public: no addresses, host names, keys or findings.

## Checks before pushing

- Markdown: markdownlint with line length 120 (tables and code blocks exempt).
- Python: `python3 -m py_compile org/hil_org.py`.
- JSON and YAML: `python3 -m json.tool` on `org/*.json` and `org/rulesets/*.json`; yamllint on `.github/`.
- Commits from outside contributors are signed off (`git commit -s`); members' own commits need none. No
  attribution lines other than that sign-off.
