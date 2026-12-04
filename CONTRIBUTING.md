# Contributing to regenerative software

Thanks for your interest in contributing. regenerative-software installs the [open-source stack](https://github.com/plainlang/regenerative-software#the-regenerative-software-stack) that lets your coding agent regenerate tested code from [`***plain`](https://www.plainlang.org) files. The project is licensed under [MIT](https://github.com/plainlang/regenerative-software/blob/main/LICENSE).

Bug reports, ideas, documentation improvements, and pull requests are welcome.

## Questions and discussions

Join our [Discord](https://discord.gg/sM82QvaFmN) to ask questions, share ideas, or discuss problems you've encountered.

Not sure whether something is a bug? Ask on Discord before opening an issue.

## Reporting issues

Before opening an issue, search the [existing issues](https://github.com/plainlang/regenerative-software/issues) to avoid duplicates. If someone has already reported the same problem, add relevant details to that thread.

Keep reports short, specific, and written in your own words.

For bugs, include:

- Steps to reproduce the problem, including the commands you ran and which coding agent you used.
- What you expected to happen and what actually happened.
- A minimal `.plain` file that reproduces the problem, if applicable.
- Your OS, Node.js, Python, and relevant stack component versions.

For feature requests, describe the problem you're trying to solve and why the proposed change would be useful.

A security problem is not an issue: report it privately, as [SECURITY.md](https://github.com/plainlang/regenerative-software/blob/main/SECURITY.md) says.

## Where to report an issue

The regenerative software stack consists of several open-source projects. Report the issue in the repository responsible for the affected component:

- **[plain-forge](https://github.com/plainlang/plain-forge/issues)**: agent skills for writing and maintaining `.plain` files.
- **[pyro](https://github.com/plainlang/pyro/issues)**: regenerating tested code from `.plain` files.
- **[plain-parser](https://github.com/plainlang/plain-parser/issues)**: parsing and validating `.plain` files.
- **[plyn](https://github.com/plainlang/plyn/issues)**: editor support for `.plain` files.

If you're unsure where the issue belongs, [open it here](https://github.com/plainlang/regenerative-software/issues/new).

## Pull requests

Open an issue to discuss the problem before submitting a PR. Small documentation fixes, typos, and broken links don't require an issue.

Using an agent is fine. You're still the author:

- **Start with a real problem.** Fix bugs you've encountered while using the stack, rather than asking an agent to search the source code for potential issues.
- **Show that it works.** Describe how you verified the fix, e.g. by regenerating the code from the `.plain` file in the issue.
- **One problem per PR.** Cleanups and refactors go in separate PRs.
- **Understand the change.** Be ready to explain what it does and what else it touches.
- **Link the issue.** Reference the issue your PR addresses and briefly describe what changed.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](https://github.com/plainlang/regenerative-software/blob/main/LICENSE).
