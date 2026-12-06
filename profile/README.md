<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/mark/mark-dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/mark/mark.svg" alt="" width="96" height="96">
</picture>

# Kokeb Labs HIL

Hardware-in-the-loop for Kokeb Labs. A HIL station is a small computer wired to real boards: it can switch their
power, reset them, set boot pins, read their serial console and watch them with a camera. Engineers and AI agents
use the stations to flash and test firmware on real hardware, through one controlled layer that leases each board
to one user at a time, checks every action against the board's limits and records it in a journal.

*Part of [Kokeb Labs](https://github.com/kokeb-labs). Kokeb (ኮከብ) means "star" in Amharic.*

## What is here

| Repository | What it is |
| --- | --- |
| [`hil-infrastructure`](https://github.com/kokeb-labs-hil/hil-infrastructure) | The station software: the daemon that alone touches hardware, the CLI, the MCP server for agents, the station dashboard, manifests and routines, the signed update path, the station image and installers, and `hil-hub` (the Deck's backend on the ops station) |
| [`hil-depot`](https://github.com/kokeb-labs-hil/hil-depot) | The tool catalogue: one reviewed entry per tool version (where it came from, its licence, its hash). A merged, approved pull request is how a tool reaches every station; the lab signs it, nobody signs by hand |
| [`hil-deck`](https://github.com/kokeb-labs-hil/hil-deck) | HIL Deck, the app for people: fleet board, each station's boards, decisions waiting on a person, who may do what. Desktop (Linux, macOS, Windows) or browser; it talks to the hub, and updates come from the lab, not from GitHub |
| [`.github`](https://github.com/kokeb-labs-hil/.github) | This page, the community files every repository inherits, and the organisation's settings as code |

The repositories are private. Members of the organisation can open them.

## How the pieces fit

```text
 people (HIL Deck, dashboard)        agents (MCP)
            │                             │
            ▼                             ▼
        hil-hub ──────────────►  station gateway  ──►  hild  ──►  relays, GPIO, serial, cameras  ──►  boards
     (ops station)                (lease, role,        (limits,
                                   approval)            journal)
                                                         ▲
                       hil-depot ── signed tools ────────┘
```

- **Stations** run `hild`, the only process that drives hardware. Every request passes the gateway, a lease, the
  board's safety gates and the provider, and each step is journaled.
- **Agents** get one leased board at a time as tools over MCP. They can only do what the board's manifest marks as
  verified, inside its limits.
- **The depot** delivers vendor tools and drivers to stations. Each entry is reviewed in a pull request, then signed
  by the lab's publisher; stations refuse anything whose hash or signature does not match.
- **The Deck** is where a person sees the fleet, approves what needs a person, and manages their own devices and
  keys.

## Get access

1. Ask a lab admin. You need a GitHub account with two-factor authentication turned on.
2. The admin invites you to this organisation and adds you to one team. Teams match the lab's tailnet groups:

   | Team | Can | Tailnet group |
   | --- | --- | --- |
   | `hil-devs` | Write on the HIL repositories: branches, pull requests, reviews | `group:hil-devs` |
   | `hil-maintainers` | Also merge, manage issues and releases | `group:hil-maintainers` |
   | `hil-admins` | Admin on the repositories | lab admins (Owner and Admin roles) |

3. Station and depot access on the tailnet is a separate step; `hil-infrastructure/docs/team-access.md` has the
   join and leave checklists.

## Get involved

| You want to | Go to |
| --- | --- |
| Report a bug | An issue in the affected repository, with the bug form |
| Report a station or hardware problem | The **Station or hardware problem** form |
| Ask for a tool on the stations | The **Tool request** form in `hil-depot` |
| Contribute a change | [Contributing](https://github.com/kokeb-labs-hil/.github/blob/main/CONTRIBUTING.md) |
| Report a vulnerability | Privately, as the [security policy](https://github.com/kokeb-labs-hil/.github/blob/main/SECURITY.md) says |

Never report a vulnerability in a public issue.
