<p align="center">
  <img src="https://raw.githubusercontent.com/LocalCode-AI/LocalCode/main/docs/media/logo.svg" width="84" alt="LocalCode">
</p>

<h1 align="center">Your code stays on your machine.<br>So does your agent.</h1>

<p align="center">
  LocalCode is an AI coding agent that runs on models you host yourself.<br>
  No cloud, no account, no telemetry. In your terminal or in a desktop app.
</p>

<p align="center">
  <a href="https://github.com/LocalCode-AI/LocalCode-Client/releases/latest"><b>Download the desktop app</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/LocalCode-AI/LocalCode#install-in-30-seconds"><b>Install the CLI</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/LocalCode-AI/LocalCode#readme">Read the docs</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/LocalCode-AI/LocalCode-Client/main/.github/readme/hero.png" width="860" alt="LocalCode Desktop in the middle of a chat: the sidebar with Chat, Code and Agents, a question about a crash, the agent's steps on a thread (read, search, edit, run the tests) and the answer with a code block.">
</p>

---

## Two ways to use it

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/LocalCode-AI/LocalCode">LocalCode</a></h3>
      <p>The agent itself, as a terminal app. A full-screen chat for your project, made for keyboards, with every step on one thread.</p>
      <p><code>npm install -g https://github.com/LocalCode-AI/LocalCode/releases/latest/download/localcode-agent.tgz</code></p>
      <p>Then run <code>localcode</code> in any project folder.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/LocalCode-AI/LocalCode-Client">LocalCode Desktop</a></h3>
      <p>The same agent in a calm desktop app for Windows, macOS and Linux, with quick chats, project chats and chats with other agents.</p>
      <p><a href="https://github.com/LocalCode-AI/LocalCode-Client/releases/latest">Download the installer</a>. It updates itself.</p>
    </td>
  </tr>
</table>

## What it does

**Private by design.** Your repo, your model, your hardware. Point it at Ollama, LM Studio or any OpenAI compatible server such as llama.cpp, vLLM or Jan. Nothing is uploaded.

**You stay in charge.** Every edit and every command asks first, with a diff you can accept in parts. Permission rules decide what may run on its own. Rewind to any message, or let a chat work on a branch of its own and merge it when you like the result.

**Built for real work.** Build, plan and debug modes, a to-do list the agent ticks off, LSP diagnostics, git, tests and web search, and automatic compacting when the context fills up.

**Teach it your way.** Project rules in `LOCALCODE.md` (say `/remember` to add one), reusable skills, hooks that run your formatter after every edit, and MCP servers for GitHub, databases or a browser.

**Agents that talk.** Open Claude Code, Codex, Gemini CLI or opencode right next to LocalCode, find the sessions you started in a terminal, and let the agents hand each other work and wait for the answer.

**In scripts and CI.** `localcode --json` runs a task without the interface and prints one JSON result, with nothing allowed that you did not allow.

---

## Get involved

- **Something broken or missing?** Open an issue in [LocalCode](https://github.com/LocalCode-AI/LocalCode/issues) or [LocalCode Desktop](https://github.com/LocalCode-AI/LocalCode-Client/issues).
- **Want to help?** Read the [contributing guide](https://github.com/LocalCode-AI/.github/blob/main/CONTRIBUTING.md).
- **Found a security problem?** Please report it privately, see the [security policy](https://github.com/LocalCode-AI/.github/blob/main/SECURITY.md).

<p align="center"><sub>Built in the open. Stars, issues and pull requests are welcome.</sub></p>
