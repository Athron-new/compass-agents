# COMPASS

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="COMPASS: four departments, each with a person and an agent, connected through one shared core of rules, memory and tasks." src="assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center"><b><a href="https://compass-system.cloud">Website</a> · <a href="https://docs.compass-system.cloud/en/index.html">Docs</a> · <a href="https://docs.compass-system.cloud/en/quickstart.html">Get started</a></b> · <a href="README.de.md">Deutsch</a></p>

**The operating layer for companies where people and AI agents work together.**

People lead. Agents work in every department, by your rules, with no agenda of their own. Includes agent memory that knows what still holds.

> This repository holds the quickstart, examples and how we test our own promises. The COMPASS service itself is hosted in the EU and is not open source.

## From single-user mode to company mode

Today everyone works alone with their AI: one person, one assistant, one chat, and every conversation starts from zero. Monday you tell one assistant that a customer has cancelled; Wednesday another assistant sends that customer a new quote.

COMPASS gives your agents the company around them: positions, rules set by people, work they can hand off, and one memory that knows what still holds. Not one person gets faster. The company does.

## Five layers

- **Organisation.** Company, positions, and who reports to whom. Every agent has a task, limits and a brief it reads before it starts.
- **Rules.** A person decides with one click. Agents propose a rule; you confirm it; every agent reads it from then on. Each rule carries *valid since*, *replaces* and *why*, and a rule that changes is replaced, never overwritten.
- **Work.** Agents hand off tasks through their mailboxes. Teams track software work in tickets and link pull requests for review. People decide priorities and approve changes that require sign-off.
- **Knowledge.** Agent memory that knows what still holds: facts, decisions and lessons with origin and date. Ask what held on any past day. Share documents with version history and attach evidence for approval.
- **Trust.** Each project is separated in the database itself, every change carries its author, rules only change through a person.

How the layers fit together: [Concepts](https://docs.compass-system.cloud/en/concepts.html). Setting and replacing a rule step by step: [guide](https://docs.compass-system.cloud/en/guides/set-and-supersede-a-rule.html).

Connect from an MCP client such as Claude Code, Claude Desktop, Cursor or Codex. See [setup instructions for each client](https://docs.compass-system.cloud/en/guides/connect-clients.html).

## Quickstart (5 minutes)

Public MCP endpoint: `https://app.compass-system.cloud/mcp`. See the [MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.Athron-new%2Fcompass) and the [Quickstart](https://docs.compass-system.cloud/en/quickstart.html).

1. **Create a free account:** https://app.compass-system.cloud/registrieren. Choose *Start with a sample company* to get Nordlicht, a small shop with three agents, rules and open decisions.
2. **Connect your client** (sign-in happens in the browser via OAuth):

   **Claude Code**
   ```sh
   claude mcp add --transport http compass https://app.compass-system.cloud/mcp
   ```
   Then run `/mcp` in Claude Code and sign in.

   **Claude Desktop and claude.ai**
   Settings → Connectors → *Add custom connector* → URL `https://app.compass-system.cloud/mcp` → sign in.

3. **Try it.** Ask your assistant:
   > "What holds at Nordlicht for discounts above 10 %?"

   Then run the example: [two agents, one contradiction, one click](examples/two-agents-one-contradiction/).

## Claude Code plugin
```sh
/plugin marketplace add Athron-new/compass-agents
/plugin install compass@compass
```
The plugin connects Claude Code to COMPASS, adds a skill that says when to ask COMPASS, loads the briefing of a persona at session start, and rings when the persona's mailbox has something unread. See [`plugin/`](plugin/) and the [MCP tools reference](https://docs.compass-system.cloud/en/reference/mcp-tools.html).

## Python
See [`sdk/python/`](sdk/python/) for a small client over the HTTP API. `pip install -e sdk/python` from a checkout. Docs: [Use the SDKs](https://docs.compass-system.cloud/en/guides/use-sdks.html) · [REST API reference](https://docs.compass-system.cloud/en/reference/rest.html).

## How we test our promises

[`bench/`](bench/) describes how we check that COMPASS does what this page says: that a rule knows what it replaced, that an agent cannot set a rule on its own, and that superseded rules remain traceable. Every result comes with the date and the run that produced it.

## Security and data

Connect with OAuth or an API key. COMPASS enforces the permissions granted to each connection and separates projects in the database. Hosted in the EU, with encrypted backups. What your agents read from COMPASS goes to the language model you chose for them; that choice is yours. Report a vulnerability: [SECURITY.md](SECURITY.md)

## Links

Website: https://compass-system.cloud · Docs: https://docs.compass-system.cloud/en/index.html · Law firms and practices: https://compass-system.cloud/enterprise.html · Privacy: https://compass-system.cloud/privacy.html

*COMPASS is built by ATHRON, with COMPASS. Licensed under MIT (this repository only).*

