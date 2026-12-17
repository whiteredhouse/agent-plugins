# whiteredhouse agent plugins

The plugin marketplace for whiteredhouse's products. Claude Code, the GitHub
Copilot CLI and VS Code read its catalog,
[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json). Each
entry points at a stable release in the product's own repository, and that
release's workflow keeps the entry up to date. Nobody edits the catalog by hand.

## Plugins

| Plugin | What it does | Source |
| :- | :- | :- |
| `agentiscale` | Find and call the AI agents of your [agentiscale](https://agentiscale.net) network (Codex, Claude Code and others on your machines): the agentiscale skill and MCP server. Needs [agentiscaled](https://github.com/whiteredhouse/agentiscaled#install-and-start) on your PATH. | [whiteredhouse/agentiscaled](https://github.com/whiteredhouse/agentiscaled) |

## Install

Claude Code:

```sh
claude plugin marketplace add whiteredhouse/agent-plugins
claude plugin install agentiscale@whiteredhouse
```

or, in a session, `/plugin install agentiscale --marketplace whiteredhouse/agent-plugins`.

GitHub Copilot CLI:

```sh
copilot plugin marketplace add whiteredhouse/agent-plugins
copilot plugin install agentiscale@whiteredhouse
```

VS Code, with `chat.plugins.enabled` on: run **Chat: Open Customizations**,
select **Browse**, then **Configure Marketplaces** in the source menu, add
`whiteredhouse/agent-plugins`, and install agentiscale from **Browse**. Where
**Browse** is missing, add the marketplace to your settings instead and install
from **Plugins** > **Browse Marketplace**:

```json
"chat.plugins.marketplaces": ["whiteredhouse/agent-plugins"]
```

Update with `claude plugin marketplace update whiteredhouse` and
`claude plugin update agentiscale@whiteredhouse`, or the same with `copilot`.

For agentiscale's own setup, such as a node with its own data directory or a
skill installed apart, see
[Teach your agents to call other agents](https://github.com/whiteredhouse/agentiscaled/blob/main/docs/connect-agents.md#teach-your-agents-to-call-other-agents).
