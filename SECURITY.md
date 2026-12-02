# Security

## Reporting a vulnerability

Report it privately through [GitHub's private vulnerability reporting](https://github.com/plainlang/regenerative-software/security/advisories/new). Only the maintainers see it. Please don't open a public issue for a security problem.

Say what is affected, how to reproduce it, and what someone could do with it. We credit you in the advisory unless you'd rather not.

Report problems in any part of the stack here, including [plain-forge](https://github.com/plainlang/plain-forge), [pyro](https://github.com/plainlang/pyro), [plain-parser](https://github.com/plainlang/plain-parser) and [plyn](https://github.com/plainlang/plyn).

What counts most:

- The installer writing outside the agent directories it installs into.
- A `.plain` file, or a resource it links, that makes the stack's own scripts run commands, or read or write files, that you didn't ask for.

The stack runs inside your coding agent and uses its permissions. The code your agent regenerates, and the tests it runs, run on your machine under your agent's permission and sandbox settings. The stack adds no sandbox of its own, so that is by design and not a vulnerability.

## Supported versions

Only the latest release of each component gets fixes. To update the skills, run `npx plain-forge update`.

## What the stack downloads and sends

The stack has no telemetry.

- **Install:** npm downloads the installer and [plain-forge](https://www.npmjs.com/package/plain-forge). If uv isn't installed, plain-forge downloads it from [uv's GitHub releases](https://github.com/astral-sh/uv/releases), then installs plain-parser with uv.
- **Version checks:** the `check-forge-version` skill asks the npm registry for the latest plain-forge, and a regeneration fetches pyro's `pyproject.toml` from GitHub to compare versions.
- **Your agent:** the stack runs inside your coding agent, so your conversation, your `.plain` files and the code the agent reads go to the agent's model provider, under that provider's terms.
