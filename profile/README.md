<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/banner-kokeb-labs-hil.dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/banner-kokeb-labs-hil.svg"
    width="100%" alt="Kokeb Labs HIL: real hardware that people and agents can share safely.">
</picture>

<p align="center">
  <a href="https://github.com/kokeb-labs">Kokeb Labs</a> ·
  <a href="https://github.com/kokeb-labs-platform">Platform</a> ·
  <a href="https://github.com/kokeb-labs-drivers">Drivers</a> ·
  <a href="https://github.com/kokeb-labs-boards">Boards</a> ·
  <b>HIL</b> ·
  <a href="https://github.com/kokeb-labs-robotics">Robotics</a>
</p>

## Hello from HIL

Hardware-in-the-loop for Kokeb Labs. A HIL station is a small computer wired to real boards: it can power them, reset
them, read them and watch them. Engineers and AI agents use the stations to flash and test firmware on real hardware,
one board at a time, inside that board's limits, with a record of what happened.

## What lives here

| | | |
| :---: | --- | --- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/station-dark.svg"><img src="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/station-light.svg" alt="" width="40" height="40"></picture> | [**Stations**](https://github.com/kokeb-labs-hil/hil-infrastructure) | The software that runs a bench of real boards, for people and agents alike |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/deck-dark.svg"><img src="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/deck-light.svg" alt="" width="40" height="40"></picture> | [**HIL Deck**](https://github.com/kokeb-labs-hil/hil-deck) | The app for people: every station and board at a glance, on the desktop or in a browser |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/depot-dark.svg"><img src="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/depot-light.svg" alt="" width="40" height="40"></picture> | [**Depot**](https://github.com/kokeb-labs-hil/hil-depot) | The reviewed catalogue of tools a station may use |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/pusher-dark.svg"><img src="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/pusher-light.svg" alt="" width="40" height="40"></picture> | [**Pusher**](https://github.com/kokeb-labs-hil/hil-pusher) | A small helper that presses a board's buttons on command |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/sdmux-dark.svg"><img src="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/sdmux-light.svg" alt="" width="40" height="40"></picture> | [**SD-MUX**](https://github.com/kokeb-labs-hil/hil-sd-mux) | Hands a board its real microSD card: the station writes it, then the board boots from it |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/org-dark.svg"><img src="https://raw.githubusercontent.com/kokeb-labs-hil/.github/main/profile/icons/org-light.svg" alt="" width="40" height="40"></picture> | [**.github**](https://github.com/kokeb-labs-hil/.github) | This page and the community files every HIL repository shares |

> **Early days.** The project repositories are private; members of the organization can open them. To join, ask a
> lab admin. You need a GitHub account with two-factor authentication turned on.

## How it works

1. **A station describes its hardware.** Each board's controls (power, reset, boot mode) get plain names, so nobody
   addresses a relay or a pin directly.
2. **You lease a board.** A lease is yours alone until you release it or it expires.
3. **One program acts.** Every request is checked against the lease and the board's limits before anything moves, and
   the station keeps a record of it.
4. **Agents use the same door.** An agent gets a leased board as a set of tools and can do no more than its lease
   allows.
5. **Tools arrive reviewed.** Flash and debug tools reach the stations only through a reviewed pull request in the
   Depot, and stations check every file before they use it.

## The ecosystem

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/map-kokeb-labs-hil.dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/map-kokeb-labs-hil.svg"
    width="100%"
    alt="Map of the Kokeb Labs ecosystem: Kokeb Labs at the centre with its standards and shared tools,
    surrounded by Platform, Drivers, Boards, HIL and Robotics. You are here: HIL.">
</picture>

## Travel the ecosystem

| Organization | Come here to |
| --- | --- |
| [**Kokeb Labs**](https://github.com/kokeb-labs) | Meet us, read how we build, and start a project from our templates and tools |
| [**Platform**](https://github.com/kokeb-labs-platform) | See the software our devices run on and the cloud that looks after them |
| [**Drivers**](https://github.com/kokeb-labs-drivers) | Talk to a chip: open C++ drivers written to run on any microcontroller |
| [**Boards**](https://github.com/kokeb-labs-boards) | Build on open hardware: development boards you can study, use and adapt |
| [**HIL**](https://github.com/kokeb-labs-hil) · *you are here* | See how we test on real hardware, with benches people and agents share safely |
| [**Robotics**](https://github.com/kokeb-labs-robotics) | Meet our tools to design, simulate and drive robots |

## Get involved

| You want to | Do this |
| --- | --- |
| Join the lab | Ask a lab admin for an invitation |
| Try a station without hardware | Follow *Try it without hardware* in the Stations README |
| Ask for a tool on the stations | Open a **Tool request** in the Depot |
| Report a bug or a station problem | Open an issue in the affected repository with its form |
| Contribute | Read the [contributing guide](https://github.com/kokeb-labs-hil/.github/blob/main/CONTRIBUTING.md) |

---

<sub>Kokeb (ኮከብ) means "star" in Amharic. Report security problems privately, as the
[security policy](https://github.com/kokeb-labs-hil/.github/blob/main/SECURITY.md) says, never in a public issue.</sub>
