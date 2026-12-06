# Security policy

This applies to every repository in `kokeb-labs-hil` that has no `SECURITY.md` of its own.

## Reporting a vulnerability

Report privately through GitHub's private vulnerability reporting on the affected repository: **Security** >
**Advisories** > **Report a vulnerability**. There is no email route.

If the repository is private and the button is not offered, ask a member of the `hil-admins` team (see the
organization's [People](https://github.com/orgs/kokeb-labs-hil/people) page) to open a draft security advisory and
add you to it. Say only that you have a security report; put the details in the advisory.

Do not open a public issue, pull request or discussion for a suspected vulnerability.

Include the affected repository and version (`/opt/hil/VERSION` on a station, the Deck's version in its About
page), steps to reproduce, and the impact.

## What to expect

We acknowledge within 5 working days, give a first assessment within 15, and aim to fix critical and high issues
within 30 days and others within 90, coordinating disclosure with the reporter. We credit reporters unless they ask
otherwise.

A flaw that can make a station drive hardware outside its limits, skip a lease or an approval, or run an unsigned
update or tool is treated one step more severe.

## Supported versions

The latest release line of each repository is supported. Earlier lines receive critical fixes for 6 months after
a new line ships.

## Scope

In scope:

- The station software and image (`hil-infrastructure`): the daemon, gateway, MCP server, dashboard, update path,
  installers, the hub, and the tailnet policy templates.
- The depot (`hil-depot`): entry checks, the client and the publisher.
- HIL Deck (`hil-deck`): the web UI, the desktop app and its update path.
- The GitHub Actions workflows in every repository, for example a secret exposed to a pull request from a fork, or
  untrusted input reaching a privileged job.

Out of scope: third-party services (Tailscale, GitHub, model providers), vendor tools delivered through the depot
(report those to the vendor), and physical attacks on lab hardware.

## How updates are protected

Station updates are signed (`hil-update` namespace, serial floor, expiry). Depot tools are TUF-signed by the lab's
publisher. Deck releases are signed with the updater key and carry build attestations.
