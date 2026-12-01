# Security Policy

LocalCode runs commands, edits files and talks to other programs on your computer, so security problems matter a lot to us. Thank you for reporting them responsibly.

## Reporting a vulnerability

**Please do not open a public issue.** Report it privately through GitHub instead:

- LocalCode (agent and terminal app): [report a vulnerability](https://github.com/LocalCode-AI/LocalCode/security/advisories/new)
- LocalCode Desktop: [report a vulnerability](https://github.com/LocalCode-AI/LocalCode-Client/security/advisories/new)

Please include:
- what an attacker can do, and what they need for it (a malicious repository, a web page the agent reads, another agent, a local user, ...)
- the steps or a small example to reproduce it
- the version (`localcode --version`, or Settings > Desktop > About) and your operating system

You will get an answer within a few days. We will keep you informed, fix the problem in a new release as soon as we can, and credit you in the release notes if you like.

## What counts

Especially welcome are reports about:
- a command, file change or tool call that runs **without the user's permission**, or with more permission than the user gave
- text from a file, web page, MCP server or another agent that the agent treats as **the user's instruction**
- **command injection** (a file name, URL or argument that ends up in a shell)
- reading or writing **outside the project folder** without permission
- a way around the **signature check of updates** or around the installer's integrity check
- anything that sends data somewhere the user did not choose

Not a vulnerability: something the user explicitly allowed (for example a permission rule they wrote, or a command they approved), and problems that need full control of the user's account already.

## Supported versions

Security fixes go into the latest release. The desktop app updates itself; for the terminal app, install the latest release again.
