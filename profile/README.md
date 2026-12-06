<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/mark/mark-dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/mark/mark.svg" alt="" width="96" height="96">
</picture>

# Kokeb Labs HIL

Hardware-in-the-loop for Kokeb Labs. A HIL station is a small computer wired to real boards: it can switch their
power, reset them, set boot pins, read their serial console and watch them with a camera. Engineers and AI agents
use the stations to flash and test firmware on real hardware, through one controlled layer that leases each board
to one user at a time, checks every action against the board's limits and records it in a journal.

![Access: members only](https://img.shields.io/badge/access-members%20only-lightgrey)
![Interface: MCP](https://img.shields.io/badge/agents-MCP-informational)

[Station software](https://github.com/kokeb-labs-hil/hil-infrastructure) ·
[Tool depot](https://github.com/kokeb-labs-hil/hil-depot) · [HIL Deck](https://github.com/kokeb-labs-hil/hil-deck) ·
[Portal](https://kokeb-labs.github.io/)

*Kokeb Labs HIL is the hardware-in-the-loop product line of [Kokeb Labs](https://github.com/kokeb-labs). Kokeb (ኮከብ)
means "star" in Amharic.*

## The Kokeb Labs family

| Organisation | What it holds |
| --- | --- |
| [Kokeb Labs Platform](https://github.com/kokeb-labs) | Handbook, CI, templates and the portal; the engineering standard these repositories follow |
| [Kokeb Labs Drivers](https://github.com/kokeb-labs-drivers) | Chip drivers and MCU ports: the firmware the stations test |
| [Kokeb Labs Open Boards](https://github.com/kokeb-labs-open-boards) | Open boards and KiCad libraries: the hardware the stations hold |
| **Kokeb Labs HIL** | You are here: stations, the Deck app and the tool depot |

## What is here

| Repository | What it is |
| --- | --- |
| [`hil-infrastructure`](https://github.com/kokeb-labs-hil/hil-infrastructure) | The station software: the daemon that alone touches hardware, the CLI, the MCP server for agents, the station dashboard, manifests and routines, the signed update path, the station image and installers, and `hil-hub` (the Deck's backend on the ops station) |
| [`hil-depot`](https://github.com/kokeb-labs-hil/hil-depot) | The tool catalogue: one reviewed entry per tool version (where it came from, its licence, its hash). A merged, approved pull request is how a tool reaches every station; the lab signs it, nobody signs by hand |
| [`hil-deck`](https://github.com/kokeb-labs-hil/hil-deck) | HIL Deck, the app for people: fleet board, each station's boards, decisions waiting on a person, who may do what. Desktop (Linux, macOS, Windows) or browser; it talks to the hub, and updates come from the lab, not from GitHub |
| [`.github`](https://github.com/kokeb-labs-hil/.github) | This page, the community files every repository inherits, and the organisation's settings as code |

The repositories are private: the links open for members of the organisation and show a not-found page to everyone
else.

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
2. The admin invites you to this organisation and adds you to one team:

   | Team | Can |
   | --- | --- |
   | `hil-devs` | Write on the HIL repositories: branches, pull requests, reviews |
   | `hil-maintainers` | Also merge, manage issues and releases |
   | `hil-admins` | Admin on the repositories |

3. Access to the stations and the depot is a separate step the admin walks you through; the join and leave
   checklists are in the `hil-infrastructure` repository.

## Get involved

| You want to | Go to |
| --- | --- |
| Report a bug | An issue in the affected repository, with the bug form |
| Report a station or hardware problem | The **Station or hardware problem** form |
| Ask for a tool on the stations | The **Tool request** form in `hil-depot` |
| Contribute a change | [Contributing](https://github.com/kokeb-labs-hil/.github/blob/main/CONTRIBUTING.md) |

## Security

Report a vulnerability privately, as the [security policy](https://github.com/kokeb-labs-hil/.github/blob/main/SECURITY.md)
says. Never report one in a public issue. Station access is by invitation and every action on a station is
journaled.
