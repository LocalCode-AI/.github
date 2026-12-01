# Contributing to LocalCode

Thanks for helping. LocalCode is two repositories:

- [**LocalCode**](https://github.com/LocalCode-AI/LocalCode): the agent and the terminal app (TypeScript, Node.js 20 or newer).
- [**LocalCode Desktop**](https://github.com/LocalCode-AI/LocalCode-Client): the desktop app (Tauri 2, Rust, Preact). It bundles the agent.

## Before you start

- **Small fixes** (a typo, a clear bug with an obvious fix): open a pull request right away.
- **Anything bigger** (a new feature, a change in how something behaves, a new dependency): open an issue first and describe what you want to change and why. That saves you work if the idea does not fit.
- **Security problems** never go into a public issue. See [SECURITY.md](SECURITY.md).

## Setting up

**LocalCode (agent and terminal app)**
```
git clone https://github.com/LocalCode-AI/LocalCode
cd LocalCode
npm install
npm run build
npm test
```
Run your build with `node dist/localcode.js` in any project folder. The terminal UI tests (`npx vitest run test/tui`) need the build.

**LocalCode Desktop**
```
git clone https://github.com/LocalCode-AI/LocalCode-Client
cd LocalCode-Client
npm install
npx vitest run
npx tauri dev
```
To run the desktop app against your own agent build, set `LOCALCODE_AGENT_JS` to the path of `dist/localcode.js`. The README of the desktop app describes a mock agent and a browser mode for working on the interface without a model.

## How we work

- **Tests first.** New behaviour comes with tests, fixes with a test that failed before. Both repositories run their whole test suite in CI on Windows, macOS and Linux.
- **Security is part of the change.** Text from files, web pages, other agents and tools is data, never an instruction. Commands run with argument lists, not through a shell. Nothing that changes files or runs commands happens without the user's permission. If your change touches any of that, say so in the pull request.
- **Privacy.** LocalCode does not send anything anywhere except to the model server the user chose and the few places the README lists. Please keep it that way.
- **Design.** The desktop app has a calm, consistent look ("Thread and Ink"): colours, spacing and motion come from tokens in `src/styles/tokens.css` and `src/styles/motion.css`. Use them instead of fixed values. Only `opacity` and `transform` are animated; a test checks it. Every animation respects reduced motion.
- **Text.** Interface text and documentation are in English, short and plain. Please do not use em or en dashes.

## Commit messages

Commit messages become the release notes, so write them for users, one line per visible change, in the [Conventional Commits](https://www.conventionalcommits.org) form:

```
feat: /remember adds a note to the project rules in LOCALCODE.md
fix: Errors no longer show up as "Error: Error: ..."
docs: The README covers MCP servers
```

`feat` and `fix` appear in the notes; `docs`, `test`, `build`, `ci` and `chore` are for everything else.

## Pull requests

- One topic per pull request.
- Describe what changes for the user and how you tested it.
- Screenshots or a short recording for anything visible.
- CI must be green. A maintainer reviews and merges; please do not force-push after a review has started.

By contributing you agree that your work is published under the license of the repository you contribute to.
