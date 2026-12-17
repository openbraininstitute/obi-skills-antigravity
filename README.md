# Open Brain Institute for Google Antigravity and Gemini CLI

Build, simulate and analyze neuron and circuit models on the [Open Brain Institute](https://www.openbraininstitute.org) (OBI) platform from Google Antigravity or Gemini CLI. The plugin bundles OBI's [skills](./skills/) with the hosted OBI MCP server, `obi` (`https://cell-a.openbraininstitute.org/api/agent-ts/mcp`).

You need an OBI account. Simulations and other compute are charged to the credits of your OBI project.

## Install in Antigravity

With the Antigravity CLI:

```bash
agy plugin install https://github.com/openbraininstitute/obi-skills-antigravity
```

Without the CLI, clone the repository into Antigravity's global plugin folder, then reopen the app:

```bash
git clone https://github.com/openbraininstitute/obi-skills-antigravity ~/.gemini/config/plugins/open-brain-institute
```

The plugin appears under **Customizations > Installed**. Sign in to OBI there when asked.

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/openbraininstitute/obi-skills-antigravity
```

Then start `gemini` and run `/mcp auth obi` to sign in.

## Try it

- Which OBI Virtual Lab and project am I connected to?
- Show me which neuronal morphologies are available in my OBI project.
- Help me build and simulate a single-neuron model.

## What it sends

The plugin has no hooks, scripts or binaries. Your assistant calls the OBI MCP server with your OBI sign-in. Code it runs for you runs in your OBI project's sandbox.

## Links

[Support](https://www.openbraininstitute.org/contact) · [Privacy](https://www.openbraininstitute.org/privacy) · [Terms](https://www.openbraininstitute.org/terms)

## Maintainers

Do not edit `skills/`, `assets/` or `LICENSE` here: changes are overwritten. Edit them in [`obi-skills`](https://github.com/openbraininstitute/obi-skills), which also holds the Claude and OpenAI plugins.

The [sync workflow](./.github/workflows/sync.yml) copies them from `obi-skills` every hour and applies its version to both manifests. To run it at once, open **Actions > Sync from obi-skills > Run workflow**. It stops without changing anything if a `SKILL.md` body is over 24,000 bytes, because Antigravity ignores the rest. GitHub pauses scheduled workflows after 60 days without repository activity.

The manifests, `mcp_config.json` and this README are maintained here. If the MCP server URL or OAuth client changes in `obi-skills`, change it here too, in both `mcp_config.json` and `gemini-extension.json`.

Before a Marketplace submission, run `agy plugin validate .`.
