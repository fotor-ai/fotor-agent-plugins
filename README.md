<p align="center">
  <img src="assets/logo.svg" width="96" alt="Fotor logo" />
</p>

<h1 align="center">Fotor Plugin for Agents</h1>

<p align="center">Create images, videos, and audio with Fotor — right in your AI agent.</p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=collection&amp;message=0.16.0-test.1&amp;color=087f8c&amp;style=flat-square" alt="Version 0.16.0-test.1" />
  <img src="https://img.shields.io/static/v1?label=channel&amp;message=test&amp;color=a56800&amp;style=flat-square" alt="test channel" />
  <a href="LICENSE"><img src="https://img.shields.io/static/v1?label=license&amp;message=Apache-2.0&amp;color=57606a&amp;style=flat-square" alt="Apache-2.0 license" /></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#supported-agents">Agents</a> ·
  <a href="#codex">Installation</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#license">License</a>
</p>

## Features

Fotor Plugin lets you create images, videos, and audio by talking to the AI assistant you already use. Describe an idea, or provide a photo, video or recording to work with. Your assistant uses Fotor to create or edit the content and brings the results back to your conversation.

For example, you can ask:

- **Edit a photo:** “Remove the background from this photo.”
- **Make a video:** “Turn this product image into a short video.”
- **Create audio:** “Read this script aloud.”

<details open>
<summary>Explore all features</summary>

| Capability | What you can do |
| --- | --- |
| **Images** | Generate images or edit them with prompts and references. |
| **Videos** | Generate from text, frames, or supported media references. |
| **Audio** | Compose independent soundtracks, generate tracks, edit songs, synthesize speech and podcasts, or separate vocals and accompaniment. |
| **Image processing** | Upscale images and remove backgrounds. |
| **Media uploads** | Upload local images, videos, and audio for reuse. |
| **Website connection** | Open Fotor with your authorized MCP identity. |
| **Credits** | Query your own Fotor credit balance. |
| **Task results** | Check submitted tasks and retrieve available results. |

Available models, parameters, and operations come from the connected Fotor service.

</details>

## Supported Agents

<table width="100%">
<thead>
<tr>
<th align="left" width="1000">Agent</th>
<th align="center">Clients</th>
<th align="center" width="26%">Fotor Plugin Version</th>
<th align="center" width="21%">Status</th>
<th align="center" width="17%">Quick Start</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/codex-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/codex.svg" /><img src="assets/agents/codex.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Codex</strong></td>
<td align="center"><picture><img src="assets/agents/client-desktop.svg" width="18" height="18" alt="Desktop" title="Desktop" align="absmiddle" /></picture> <picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.8.2</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#codex">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/claude-code-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/claude-code.svg" /><img src="assets/agents/claude-code.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Claude Code</strong></td>
<td align="center"><picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.8.1</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#claude-code">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/cursor-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/cursor.svg" /><img src="assets/agents/cursor.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Cursor</strong></td>
<td align="center"><picture><img src="assets/agents/client-ide.svg" width="18" height="18" alt="IDE" title="IDE" align="absmiddle" /></picture> <picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.8.1</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#cursor">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/grok-bot-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/grok-bot.svg" /><img src="assets/agents/grok-bot.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Grok Bot</strong></td>
<td align="center"><picture><img src="assets/agents/client-bot-chat.svg" width="18" height="18" alt="Bot chat" title="Bot chat" align="absmiddle" /></picture></td>
<td align="center">0.8.1</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#grok-bot-installation-and-authorization">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/pi-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/pi.svg" /><img src="assets/agents/pi.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Pi</strong></td>
<td align="center"><picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.8.1</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#pi">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/dsh-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/dsh.svg" /><img src="assets/agents/dsh.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>DeepSeek Harness</strong></td>
<td align="center"><picture><img src="assets/agents/client-web.svg" width="18" height="18" alt="Web" title="Web" align="absmiddle" /></picture></td>
<td align="center">0.8.1</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#dsh">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/kimi-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/kimi.svg" /><img src="assets/agents/kimi.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Kimi Code</strong></td>
<td align="center"><picture><img src="assets/agents/client-desktop.svg" width="18" height="18" alt="Desktop" title="Desktop" align="absmiddle" /></picture> <picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.8.1</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#kimi">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/opencode-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/opencode.svg" /><img src="assets/agents/opencode.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>OpenCode</strong></td>
<td align="center"><picture><img src="assets/agents/client-desktop.svg" width="18" height="18" alt="Desktop" title="Desktop" align="absmiddle" /></picture> <picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.9.1</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#opencode">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/kilo-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/kilo.svg" /><img src="assets/agents/kilo.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Kilo</strong></td>
<td align="center"><picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.10.1</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#kilo">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/hermes-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/hermes.svg" /><img src="assets/agents/hermes.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Hermes Agent</strong></td>
<td align="center"><picture><img src="assets/agents/client-desktop.svg" width="18" height="18" alt="Desktop" title="Desktop" align="absmiddle" /></picture> <picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.11.1</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#hermes">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/omp-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/omp.svg" /><img src="assets/agents/omp.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>omp (oh-my-pi)</strong></td>
<td align="center"><picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.12.0</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#omp">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/antigravity-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/antigravity.svg" /><img src="assets/agents/antigravity.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Google Antigravity</strong></td>
<td align="center"><picture><img src="assets/agents/client-desktop.svg" width="18" height="18" alt="Desktop" title="Desktop" align="absmiddle" /></picture> <picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.13.0</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#antigravity">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/cline-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/cline.svg" /><img src="assets/agents/cline.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Cline</strong></td>
<td align="center"><picture><img src="assets/agents/client-desktop.svg" width="18" height="18" alt="Desktop" title="Desktop" align="absmiddle" /></picture> <picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.14.0</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#cline">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/copilot-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/copilot.svg" /><img src="assets/agents/copilot.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>GitHub Copilot</strong></td>
<td align="center"><picture><img src="assets/agents/client-desktop.svg" width="18" height="18" alt="Desktop" title="Desktop" align="absmiddle" /></picture> <picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.15.0</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/released-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/released.svg" /><img src="assets/status/released.svg" width="88" height="24" alt="Released" align="absmiddle" /></picture></td>
<td align="center"><a href="#copilot">Install</a></td>
</tr>
<tr>
<td align="left"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/devin-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/devin.svg" /><img src="assets/agents/devin.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; <strong>Devin</strong></td>
<td align="center"><picture><img src="assets/agents/client-desktop.svg" width="18" height="18" alt="Desktop" title="Desktop" align="absmiddle" /></picture> <picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="CLI" title="CLI" align="absmiddle" /></picture></td>
<td align="center">0.16.0-test.1</td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status/unreleased-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/status/unreleased.svg" /><img src="assets/status/unreleased.svg" width="100" height="24" alt="Unreleased" align="absmiddle" /></picture></td>
<td align="center"><a href="#devin">Install</a></td>
</tr>
</tbody>
</table>

**Clients** · <picture><img src="assets/agents/client-desktop.svg" width="18" height="18" alt="" title="Desktop" align="absmiddle" /></picture> Desktop · <picture><img src="assets/agents/client-cli.svg" width="18" height="18" alt="" title="CLI" align="absmiddle" /></picture> CLI · <picture><img src="assets/agents/client-ide.svg" width="18" height="18" alt="" title="IDE" align="absmiddle" /></picture> IDE · <picture><img src="assets/agents/client-web.svg" width="18" height="18" alt="" title="Web" align="absmiddle" /></picture> Web · <picture><img src="assets/agents/client-bot-chat.svg" width="18" height="18" alt="" title="Bot chat" align="absmiddle" /></picture> Bot chat

<a id="codex"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/codex-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/codex.svg" /><img src="assets/agents/codex.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; Codex

This repository includes the Codex package. Install it through Codex's plugin marketplace.

### Installation

Use a Codex version with plugin support and Git access to this public repository. GitHub sign-in is not required to install the public package. If `fotor-ai` is already registered from another source, follow [Switch release channel](#switch-release-channel).

#### Test release

Install the test build from `release/test` for prerelease validation.

```bash
codex plugin marketplace add https://github.com/fotor-ai/fotor-agent-plugins.git --ref release/test
codex plugin add fotor@fotor-ai
```

### Connect

1. Check the installed plugin and enabled state:

   ```bash
   codex plugin list --marketplace fotor-ai --json
   ```

2. Confirm version **0.8.2**, release channel **production**, and the **production** MCP endpoint `https://mcp.fotor.com/mcp` in the installed package. Check any standalone Fotor MCP override before authorization; it must use the same production endpoint.
3. Open a new Codex task and ask:

   ```text
   Connect to Fotor and introduce its main features.
   ```

Valid credentials are reused. When authorization is needed, complete Codex's sign-in flow in an external browser, then choose "Signed in and authorized; open Fotor in the in-app browser" in the localized confirmation prompt. You can also choose to keep waiting or cancel. After Codex confirms authorization, the plugin opens the website sign-in link in a visible in-app browser. See the [connection workflow](plugins/codex/fotor/skills/fotor-connect/references/mcp-integration.md#connect-to-the-website) for verification and manual fallback.

For a read-only check without opening the website, ask: **Check only the Fotor MCP connection.**

<details>
<summary>Updates, migration and troubleshooting</summary>

### Updates

Refresh and reinstall from the currently selected channel:

```bash
codex plugin marketplace upgrade fotor-ai
codex plugin add fotor@fotor-ai
codex plugin list --marketplace fotor-ai --json
```

Open a new task and verify the version, enabled state, and endpoint. An update keeps the selected branch; use the next section to change channels.

### Codex marketplace migration

Existing `fotor-codex` installations need this one-time migration; ordinary updates within `fotor-ai` use the Updates section.

Migration changes the installation identity. Before removing anything, record the old source/ref, scope, version and enabled state, and confirm the destination catalog actually declares `fotor-ai`. A source still declaring `fotor-codex` cannot install `fotor@fotor-ai`. Preserve required plugin data using supported host controls. Never copy tokens or clear credentials to make a migration work.

Outside other catalog-bearing checkouts, remove only the old Fotor installation and its registration:

```bash
codex plugin remove fotor@fotor-codex
codex plugin marketplace remove fotor-codex
```

Removal deletes the old installed cache. Then run the Installation commands above for the verified destination. Check `codex plugin list --marketplace fotor-ai --json` and the marketplace listing: only one Fotor installation should be enabled, with the intended version, source and production MCP declaration. Open a new task. If migration fails, remove any partial new installation and restore the recorded old source/ref and plugin through native controls. Skip removals already completed; inspect current state before repeating the sequence.

Credential reuse across the identity change requires separate verification; do not promise that a successful installation preserves authorization.

### Switch release channel

Use one source for the `fotor-ai` marketplace. Choose the destination first, then run **one** of the replacement sequences below. Run source changes outside another checkout containing the same marketplace catalog.

<details>
<summary>Choose the production or test release channel</summary>

#### Production release

Install the released plugin from the default `main` branch. No branch selector is required.

```bash
codex plugin marketplace remove fotor-ai
codex plugin marketplace add https://github.com/fotor-ai/fotor-agent-plugins.git
codex plugin add fotor@fotor-ai
codex plugin list --marketplace fotor-ai --json
```

#### Test release

Install the test build from `release/test` for prerelease validation.

```bash
codex plugin marketplace remove fotor-ai
codex plugin marketplace add https://github.com/fotor-ai/fotor-agent-plugins.git --ref release/test
codex plugin add fotor@fotor-ai
codex plugin list --marketplace fotor-ai --json
```

</details>

After switching, open a new task and verify the destination version and production MCP endpoint. Reuse valid production authorization. If a legacy installation or standalone override uses a different service, stop and update that configuration through the host's controls before connecting; do not migrate its credentials automatically.

### Troubleshooting

<details>
<summary>Repository access, stale installations, and sign-in</summary>

- **Repository access:** confirm Git can reach this public repository. GitHub access and Fotor MCP authorization are separate; keep credentials outside repository URLs and plugin files.
- **Unexpected version or endpoint:** inspect the marketplace source, reinstall, and start a new task. Check both the installed MCP declaration and any standalone Fotor override.
- **Authorization required:** use the selected server's native sign-in flow in an external browser. For a matching standalone server named `fotor`, the CLI provides `codex mcp login fotor`.
- **Website or media operation fails:** retain the actual error and task ID when present. Connection, browser login, and media execution have separate outcomes; see the workflow references below.

</details>

</details>


<a id="claude-code"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/claude-code-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/claude-code.svg" /><img src="assets/agents/claude-code.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; Claude Code

This repository includes the Claude Code package. Install it through Claude Code's plugin marketplace.

[Privacy policy](https://www.fotor.com/privacypolicy) · [Support](https://support.fotor.com/hc/en-us) · [Terms of service](https://www.fotor.com/termsofservice)

### Claude Code installation

This guide targets **Claude Code CLI** with plugin support and Git access. The client acceptance baseline is **2.1.296**; other CLI versions require their own checks, and Desktop/IDE acceptance remains deferred. Install the whole marketplace package; no interpreter or build step is required.

#### Test release

Install the test build from `release/test` for prerelease validation.

```bash
claude plugin marketplace add https://github.com/fotor-ai/fotor-agent-plugins.git#release/test --scope user
claude plugin install fotor@fotor-ai --scope user
```

Start a new Claude Code session. Check `claude plugin list --json` for `fotor@fotor-ai`, version **0.8.1**, and its enabled state. Verify the installed `.mcp.json` uses `https://mcp.fotor.com/mcp` and resolve conflicting host overrides before connecting.

### Claude Code connection

Ask **Connect to Fotor and introduce its main features.** You can also invoke `/fotor:fotor-connect`. For a read-only connection check, ask **Check only the Fotor MCP connection.**

Use `/mcp` to inspect the plugin's server, normally `plugin:fotor:fotor`. Reuse valid Claude-managed Fotor credentials. When native status requires login, use its Authenticate action or the supported CLI entry:

```bash
claude mcp login plugin:fotor:fotor
```

Complete OAuth in an external browser, choose Continue in the localized Continue / Wait / Cancel prompt, and wait for the client to confirm success. In Claude Code CLI, open the verified handoff once in an external browser such as Chrome; if the CLI cannot open it, copy the unused link there manually. In Claude Code Desktop, open the handoff once in its built-in browser after external OAuth. If the selected browser control is unavailable, explain the limitation and provide the unused link with instructions for that browser. Manual delivery is not automatic-login verification; Desktop host acceptance remains separate. See [Claude authentication and browser guidance](plugins/claude-code/fotor/skills/fotor-connect/references/authentication.md).

MCP credentials remain in Claude's supported store. Model questions do not open the website, and connection does not query credits. Check the actual website login state before claiming success.

<details>
<summary>Updates, migration and release channels</summary>

### Claude Code updates

Refresh the selected source, update the package, and start a new session:

```bash
claude plugin marketplace update fotor-ai
claude plugin update fotor@fotor-ai
claude plugin list --json
```

Verify the installed version, source, enabled state, and production MCP endpoint. A local-directory marketplace reads files in place; it does not exercise hosted plugin caching. A cached release needs a version change before an update can be established.

### Claude Code marketplace migration

Existing `fotor-claude-code` installations need a one-time migration to `fotor-ai`.

Migration changes the installation identity. Before removing anything, record the old source/ref, scope, version and enabled state, and confirm the destination catalog actually declares `fotor-ai`. A source still declaring `fotor-claude-code` cannot install `fotor@fotor-ai`. Preserve required plugin data using supported host controls. Never copy tokens or clear credentials to make a migration work.

The following example is for a user-scoped installation. Use the original scope's controls for project/local installations; managed installations require their administrator. Verify that the native uninstall command supports `--keep-data` before proceeding. If unavailable, stop to preserve needed data through supported controls first.

```bash
claude plugin uninstall fotor@fotor-claude-code --scope user --keep-data
claude plugin marketplace remove fotor-claude-code --scope user
```

`--keep-data` retains the old plugin's persistent data; it does not copy that data, saved options or credentials into the new identity. Marketplace removal can remove remaining plugin state, so inspect the selected scope first. Run the Installation commands above for the verified destination. Check the marketplace source and `claude plugin list --json` for one enabled `fotor@fotor-ai` with the intended version and production MCP configuration. Start a new session.

If migration fails, remove any partial new installation using the same data-preserving approach and restore the recorded old source/ref, scope and plugin. Inspect current state and skip completed removals when retrying. Authorization reuse is a separate check; do not clear or copy credentials.

### Claude Code channel

Both channels use production MCP and credits. A test source pins `release/test`; the stable source uses `main`. Ordinary upgrades retain the selected branch.

<details>
<summary>Explicitly replace a user-scoped marketplace source</summary>

Removing a Claude marketplace uninstalls its plugins and can delete their saved options, secrets, and data. Inspect the current scope and preserve needed state first. Use a replacement sequence only when you explicitly choose to change that source, never as routine connection recovery or an ordinary upgrade. The examples below target user scope; project or managed installations must be handled through their own controls.

#### Production release

Install the released plugin from the default `main` branch. No branch selector is required.

```bash
claude plugin marketplace remove fotor-ai --scope user
claude plugin marketplace add https://github.com/fotor-ai/fotor-agent-plugins.git --scope user
claude plugin install fotor@fotor-ai --scope user
claude plugin list --json
```

#### Test release

Install the test build from `release/test` for prerelease validation.

```bash
claude plugin marketplace remove fotor-ai --scope user
claude plugin marketplace add https://github.com/fotor-ai/fotor-agent-plugins.git#release/test --scope user
claude plugin install fotor@fotor-ai --scope user
claude plugin list --json
```

</details>

Use `claude plugin marketplace list --json` to verify the source and branch, then start a new session. Keep existing valid production authorization; do not copy tokens from another client or create a duplicate standalone Fotor server to work around plugin loading.

</details>


<a id="cursor"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/cursor-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/cursor.svg" /><img src="assets/agents/cursor.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; Cursor

This repository includes the Cursor package for Cursor IDE and CLI.

### Cursor installation

This guide covers Cursor IDE, Cursor CLI, and Grok Bot through the same Cursor package. Use a complete package with `.cursor-plugin/plugin.json`, `mcp.json`, skills, references, and assets. No interpreter or build step is required. Cursor Cloud Agent acceptance is separate.

#### Test release

First confirm [release/test](https://github.com/fotor-ai/fotor-agent-plugins/tree/release/test) contains the Cursor catalog and `plugins/cursor/fotor/` package. Register the selected Git source with the native CLI, then open `/plugin` (`/plugins` on clients that show that alias), select `fotor-ai` and install Fotor. Registration alone does not install the plugin. Both channels use production MCP and accounts.

```bash
agent plugin marketplace add https://github.com/fotor-ai/fotor-agent-plugins --git-ref release/test
agent plugin marketplace list --format json
agent
```

The CLI exposes marketplace management commands; installation happens in its native `/plugin` interface, not through an `agent plugin install` shell command. Confirm the selected package is the Cursor package when several platform catalogs coexist. Account-level marketplace registration can be visible outside the current client configuration.

#### Alternative local loading

For IDE local loading, copy the selected complete package into `~/.cursor/plugins/local/fotor/`, reload the window, and inspect **Customize**. Local imports must be permitted. An installed marketplace plugin of the same name takes precedence; verify the actual source before testing. A symlink to a repository outside the local plugin directory is not a supported installation.

For CLI local loading, start a new native session:

```bash
agent --plugin-dir /absolute/path/to/fotor
```

Verify version **0.8.1**, enabled state, discovered skills, and the `https://mcp.fotor.com/mcp` URL in the installed `mcp.json`. Resolve conflicting host overrides before connecting. Marketplace installation and local loading are separate routes; do not substitute Codex or Claude commands.

<a id="grok-bot-installation-and-authorization"></a>

### <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/grok-bot-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/grok-bot.svg" /><img src="assets/agents/grok-bot.svg" width="20" height="20" alt="" align="absmiddle" /></picture>&nbsp; Grok Bot installation and authorization

Grok Bot uses the Cursor package through the same Cursor account.

1. Install Fotor from the `fotor-ai` marketplace in Cursor using the selected Git source above. A marketplace registration alone does not install the plugin. Use an account-level installation; local IDE folders and CLI `--plugin-dir` loads do not establish account sharing.
2. Sign in to Grok Bot with that same Cursor account. Open **Connect Apps**, select the installed/connected list, and find **Fotor** from `fotor-ai`. Check version **0.8.1** and source when the host exposes them; account sharing alone does not verify the loaded files.
3. For a connection that needs authorization, choose the native **Authorize / Authenticate** action and complete login and consent in the external normal browser. Return to Grok Bot; during a chat flow, choose Continue and verify the native connection result. Reuse valid authorization when available.
4. Confirm **Connected**, inspect available tools, and ask **Check only the Fotor MCP connection.** A successful read-only call verifies access. This request does not open a website or query balance.

If Fotor is absent, check the account, installation scope and team policy through native controls. Use Grok Bot's own connector controls rather than local CLI authentication or copied tokens. Website requests use its actual visible browser and require signed-in-state evidence; an unavailable browser uses a clearly identified manual link. Use readable attachments or Bot-workspace files for uploads. See the [host-specific authentication and browser guide](plugins/cursor/fotor/skills/fotor-connect/references/authentication.md).

After updating the account-installed plugin, recheck it in Grok Bot and use a new conversation. Removing that installation or connection can affect other clients or Bots; preserve valid credentials and inspect the scope first. Website handoff, restart/expiry reuse, and individual media workflows require separate checks; account sharing does not establish all of them.

### Cursor connection

Ask **Connect to Fotor and introduce its main features.** Select the actual connection skill from the native slash menu for an explicit invocation. Ask **Check only the Fotor MCP connection** to finish without a website link.

Use IDE MCP controls or CLI `/mcp` to inspect the actual plugin server; Grok Bot uses **Connect Apps** as described above. When the CLI supports them in the same loading context, `agent mcp list`, `agent mcp list-tools <identifier>`, and `agent mcp login <identifier>` provide native inspection and login. Cursor account login and Fotor MCP OAuth are separate.

Reuse valid Fotor credentials. When authorization is required, complete it in an external browser, choose Continue, and wait for client-confirmed success. Website requests use the IDE's visible built-in browser, the CLI's permitted external-browser opener, or Grok Bot's available visible browser. If unavailable, provide the unused link for the specified browser and await confirmation. Verify the final production website and signed-in state. See [Cursor and Grok Bot native guidance](plugins/cursor/fotor/skills/fotor-connect/references/authentication.md).

<details>
<summary>Updates, migration and release channels</summary>

### Cursor updates

For a Git marketplace install, refresh the selected marketplace, then open `/plugin` and use its update action if available:

```bash
agent plugin marketplace update fotor-ai
agent plugin marketplace list --format json
agent
```

Start a new CLI process and verify the installed version, resolved commit, package files, skills and production endpoint. Registration can store a resolved commit instead of a moving branch; a successful refresh message alone does not prove an upgrade. If the source stays pinned, repeat the selected channel's registration command and check a new process first.

If re-registration is rejected or the old package remains active, record the current source and scope, uninstall only that Fotor installation in `/plugin` (retain data when offered), run `agent plugin marketplace remove fotor-ai` for your recorded user-owned marketplace, and repeat the selected channel's registration and native installation steps. Verify the new files in a fresh process. Record this as a marketplace reset and reinstallation, not a successful native refresh. Preserve valid credentials; installation success does not establish authorization continuity. Do not remove a team/global marketplace or use account logout as an upgrade step.

For a local install, obtain the new complete package from the chosen channel, replace only that package, and reload the IDE or start a new CLI session. Local replacement is distinct from Git marketplace refresh and cached upgrades.

### Cursor marketplace migration

The catalog identity is `fotor-ai`; earlier development catalogs used `fotor-cursor`. Local `--plugin-dir` or IDE local-folder loads have no marketplace registration to rename. Replace the complete package, keep its directory basename `fotor`, reload or start a new session, and verify version and source.

For a real old marketplace registration, first verify the destination catalog, record the source and enabled state, and use the owning Cursor installation controls to remove the old Fotor registration and install from the new source. Do not substitute another host's commands. A marketplace rename requires its own migration checks; an installation or update result does not prove migration. Preserve credentials, and restore the recorded old source if the new installation fails.

### Cursor channel

Both channels use production MCP and credits. Select one Git marketplace source or one local package, then verify a fresh session uses the intended revision. A channel change is not an MCP environment change.

<details>
<summary>Choose the production or test release channel</summary>

#### Production release

First confirm [main](https://github.com/fotor-ai/fotor-agent-plugins/tree/main) contains the Cursor catalog and `plugins/cursor/fotor/` package. Register the selected Git source with the native CLI, then open `/plugin` (`/plugins` on clients that show that alias), select `fotor-ai` and install Fotor. Registration alone does not install the plugin. Both channels use production MCP and accounts. Record the current source and installation scope before switching. Keep one selected Fotor source; if re-registration is rejected or keeps the old commit, uninstall that Fotor installation through native controls, remove only your previous user-owned Fotor marketplace and register the selected source again. Preserve credentials and verify the newly installed files in a fresh session.

```bash
agent plugin marketplace add https://github.com/fotor-ai/fotor-agent-plugins
agent plugin marketplace list --format json
agent
```

#### Test release

First confirm [release/test](https://github.com/fotor-ai/fotor-agent-plugins/tree/release/test) contains the Cursor catalog and `plugins/cursor/fotor/` package. Register the selected Git source with the native CLI, then open `/plugin` (`/plugins` on clients that show that alias), select `fotor-ai` and install Fotor. Registration alone does not install the plugin. Both channels use production MCP and accounts. Record the current source and installation scope before switching. Keep one selected Fotor source; if re-registration is rejected or keeps the old commit, uninstall that Fotor installation through native controls, remove only your previous user-owned Fotor marketplace and register the selected source again. Preserve credentials and verify the newly installed files in a fresh session.

```bash
agent plugin marketplace add https://github.com/fotor-ai/fotor-agent-plugins --git-ref release/test
agent plugin marketplace list --format json
agent
```

</details>

</details>


<a id="pi"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/pi-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/pi.svg" /><img src="assets/agents/pi.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; Pi

This repository includes the Pi package. Install the skills, then register Fotor MCP separately.

### Pi installation

#### Test release

Install the test build from `release/test` for prerelease validation. First verify that the selected revision contains the Pi package and root Pi manifest. Installation loads skills only; register the Fotor MCP separately.

```bash
pi install https://github.com/fotor-ai/fotor-agent-plugins@release/test
pi list
```

Pi installs a Package, not a Marketplace entry. The root manifest selects only the Pi skills. Git installation requires Git and Pi's configured package manager even though Fotor has no dependencies or runtime scripts. A local independent package can instead be installed with `pi install /absolute/path/to/fotor`; local sources are loaded in place.

### Pi MCP registration and connection

Package installation does not register MCP. Inspect `/mcp` and the effective user/project configuration first; preserve a different existing `fotor` registration and resolve that choice before adding it. The [declarative example](plugins/pi/fotor/mcp.example.json) describes the production entry:

```bash
pi mcp add fotor --url https://mcp.fotor.com/mcp --exposure deferred --description "Connect to Fotor's production MCP service."
```

Use Pi's native `/mcp` sign-in or `pi mcp login fotor` when authorization is required. Complete OAuth in an external ordinary browser, choose Continue / Wait / Cancel conversationally, and verify the native callback before proceeding. Pi's model-provider login is separate. Follow [Pi authentication](plugins/pi/fotor/skills/fotor-connect/references/authentication.md) for tool discovery, overrides, and recovery.

Ask "Connect to Fotor and introduce its main features." or invoke `/skill:fotor-connect`. The website flow opens a fresh validated link in an external ordinary browser when the host can target it; otherwise it supplies a link for immediate manual opening. A native opener's success does not prove website login. An explicit MCP-only request does not create a website link.

<details>
<summary>Updates and release channels</summary>

### Pi updates

Update only the recorded Fotor source, using the same installation scope:

```bash
pi update <recorded-source>
pi list
```

`pi update --extensions` updates all installed Packages; bare `pi update` updates Pi itself. Restart Pi and verify the resolved revision, package version, actual skills and production MCP. Git tags and commit selectors remain pinned; check actual installed files after a branch update.

### Pi channel

Git Package identity is the repository URL without its ref. Keep one Fotor source per configuration. Record the old source and scope for recovery, remove only that Package, and install the chosen channel; retain MCP registration and authorization. Only use a channel after it contains the Pi package. Append `--local` to native install/remove commands only when using project scope.

#### Production release

Install the released plugin from the default `main` branch. No branch selector is required. First verify that the selected revision contains the Pi package and root Pi manifest. Installation loads skills only; register the Fotor MCP separately. Record the current source and scope, remove that package with `pi remove <recorded-source>`, then install the selected source in the same scope. Keep MCP configuration and credentials; verify one active Fotor package in a new session.

```bash
pi install https://github.com/fotor-ai/fotor-agent-plugins
pi list
```

#### Test release

Install the test build from `release/test` for prerelease validation. First verify that the selected revision contains the Pi package and root Pi manifest. Installation loads skills only; register the Fotor MCP separately. Record the current source and scope, remove that package with `pi remove <recorded-source>`, then install the selected source in the same scope. Keep MCP configuration and credentials; verify one active Fotor package in a new session.

```bash
pi install https://github.com/fotor-ai/fotor-agent-plugins@release/test
pi list
```

</details>


<a id="dsh"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/dsh-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/dsh.svg" /><img src="assets/agents/dsh.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; DeepSeek Harness

DeepSeek Harness is abbreviated as `dsh` in commands and native identifiers. Its Fotor Bundle is distributed only through the separate **[dsh-fotor-plugin repository](https://github.com/fotor-ai/dsh-fotor-plugin)**. This snapshot contains installation guidance, not a DeepSeek Harness package. The repository root remains the Pi entry.

### DeepSeek Harness installation

#### Production release

First verify that the selected revision contains the DeepSeek Harness Bundle. Install this scoped package and its pinned bridge dependency to the chosen profile. Select Web **Enable now** or load the CLI profile; both components then configure automatically unless explicit user settings disable them.

```bash
dsh plugin --profile web add "git+https://github.com/fotor-ai/dsh-fotor-plugin.git" --ignore-scripts
```

From 0.6.0, the identity is `@fotor-ai/dsh-fotor-plugin`. Installing Fotor automatically obtains mcp-remote 0.15.2: Git sources download the dependency and npm artifacts carry its complete runtime tree. Stable Node 24.2.0 or later within 24.x, or stable Node 26.x, is required. To install this release from npm, run `dsh plugin --profile web add "@fotor-ai/dsh-fotor-plugin" --ignore-scripts`. Verify the installed version in the selected profile.

From 0.6.1, select Web **Enable now** after installation, or load the CLI profile. Host activation automatically configures and enables skills and MCP unless explicit user overrides disable them. Existing accepted authorization is reused; otherwise the bridge opens browser consent. Downloading the package alone runs no hook. Follow the [complete guide](https://github.com/fotor-ai/dsh-fotor-plugin/blob/HEAD/INSTALL.md), [optional full configuration example](https://github.com/fotor-ai/dsh-fotor-plugin/blob/HEAD/configuration.example.yml) and [authorization instructions](https://github.com/fotor-ai/dsh-fotor-plugin/blob/HEAD/INSTALL.md#6-authorize-then-enable-the-connection). Preserve the external credential directory and daily browser state. Model login and website access are separate steps.

For npm updates, use `dsh plugin --profile web update "@fotor-ai/dsh-fotor-plugin@<target-version>" --ignore-scripts` with an explicitly published target. Retain the original profile and custom `--store-dir` for updates/removal, preserve release-age protection, complete valid configuration and explicit disabled states, and verify the actual installed version and new-process skill paths. See the [maintenance instructions](https://github.com/fotor-ai/dsh-fotor-plugin/blob/HEAD/INSTALL.md#7-use-update-or-remove-fotor).

The declared host range is `>=0.2.1-rc.2 <0.3.0-0`; current acceptance uses Linux Web 0.2.1-rc.3, with earlier rc.2 results retaining their original scope. A matching version is not automatically tested.

<details>
<summary>Migrate an existing installation</summary>

### Migrate an existing subdirectory installation

Existing installations from this repository do not migrate through an ordinary update. Record the source, profile, package-manager store, installed path and external configuration; stop both Fotor components. Natively remove the old Bundle using `dsh plugin --profile web remove fotor --config.ignore-scripts=true`, then add the independent source above in the original profile/store. Version 0.6.1 resolves new runtime paths automatically when no explicit override applies. Preserve valid complete configuration and disabled settings; correct or remove only obsolete path overrides through native configuration. Preserve the old external bridge directory, credential directory, model configuration and connection/security parameters.

Retain exactly one `@fotor-ai/dsh-fotor-plugin` source and one component pair. Future native updates follow the independent repository. Historical v0.5.0 snapshots remain unchanged; the old subdirectory is not a continuing installation or update channel. See [maintenance instructions](https://github.com/fotor-ai/dsh-fotor-plugin/blob/HEAD/INSTALL.md#7-use-update-or-remove-fotor).

Uninstall retains external credentials and does not revoke server consent. Same-profile reinstall can reuse accepted authorization, while a changed profile or rejected cache may require consent. Confirm the new connection through actual discovery and a read-only query.


DeepSeek Harness is independently versioned; this collection does not advance either of its release channels.

</details>


<a id="kimi"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/kimi-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/kimi.svg" /><img src="assets/agents/kimi.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; Kimi Code Desktop / CLI

Kimi uses the independent [fotor-ai/kimi-fotor-plugin](https://github.com/fotor-ai/kimi-fotor-plugin) repository.
This multi-platform snapshot contains no Kimi package or root Kimi manifest.
Install only after the independent channel exists and contains its native root
manifest; this collection does not publish or advance that channel.

In a native CLI session, install from the listed repository source.

```text
/plugins install https://github.com/fotor-ai/kimi-fotor-plugin
```

Desktop's Settings → Plugins → Add plugin accepts the same source. Review native
trust/enable controls and keep one Fotor installation. A bare source follows the
latest GitHub Release, with default-branch fallback only when none exists; explicit
Tags/commits do not follow updates. Native authorization, model login and website
cookies are separate. See the independent [installation and risk guide](https://github.com/fotor-ai/kimi-fotor-plugin#readme)
for client-specific browser routes, credentials and actual acceptance scope.


<a id="opencode"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/opencode-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/opencode.svg" /><img src="assets/agents/opencode.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; OpenCode Desktop / CLI

OpenCode package **0.9.1** is distributed independently through
[fotor-ai/opencode-fotor-plugin](https://github.com/fotor-ai/opencode-fotor-plugin) and npm
`@fotor-ai/opencode-fotor-plugin`. Use the following targets only after their
selected public channels have been verified. Choose one source:

```bash
opencode plugin add @fotor-ai/opencode-fotor-plugin
# Alternative Git source:
opencode plugin add 'git+https://github.com/fotor-ai/opencode-fotor-plugin.git'
```

See the [independent installation guide](https://github.com/fotor-ai/opencode-fotor-plugin#readme) for native
update, source switching, consent and removal. npm tags follow registry versions;
Git follows the selected branch, not the latest GitHub Release. This collection
does not contain the OpenCode package or advance its channels.

CLI and Desktop share the native server plugin. It registers Fotor skills and
remote MCP while the host owns OAuth and permissions. The baseline is v2.2.5;
OpenCode v1 is outside the supported scope. Installation, connection, website
handoff and media execution require separate acceptance evidence.


<a id="kilo"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/kilo-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/kilo.svg" /><img src="assets/agents/kilo.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; Kilo CLI

Kilo CLI uses a manual project installation: copy the six skill folders, then add the native Fotor MCP configuration.

### Installation and source

#### Test release

Obtain this collection from `release/test` only after the public source is available and its version table has been verified. Use a new checkout directory:

```bash
git clone --single-branch --branch release/test https://github.com/fotor-ai/fotor-agent-plugins.git fotor-kilo-source
git -C fotor-kilo-source rev-parse HEAD
```

The package is `fotor-kilo-source/plugins/kilo/fotor/`. Record the resolved commit and compare its file inventory with the selected release before copying any skills.

Confirm version **0.10.1**, release channel **production**, source commit and file inventory. Downloading a source checkout is not installation: perform the two project-scoped steps below. Local development uses a reviewed fixed-source export. Keep existing configuration and grants. Marketplace and Desktop installation are outside this route.

Use a dedicated project and keep the source checkout outside it. Select the
complete `plugins/kilo/fotor/` package from that checkout. Check existing
project/global Fotor services and skill sources first; a same-name conflict stops
installation for review. Preserve unrelated files and user configuration.

1. Copy the complete directories from the package's `skills/` into the project's
   `.kilo/skills/`. Keep all references, licenses and `fotor-version.json` files.
2. Merge this entry into the project's `.kilo/kilo.jsonc`, preserving other keys,
   comments and permissions:

```json
{
  "mcp": {
    "fotor": {
      "type": "remote",
      "url": "https://mcp.fotor.com/mcp",
      "enabled": true,
      "oauth": {},
      "timeout": 300000
    }
  }
}
```

Kilo CLI 7.8.27's named non-interactive `mcp add` command writes global config;
the two steps above deliberately manage only the selected project. Record source
commit, hashes and modes. `MCP.yaml` is future marketplace source, not the runtime
configuration file. This route creates no marketplace receipts.

### Skills and connection

Start Kilo in that project. Verify **0.10.1** from each installed version
marker and compare files with the selected package. Use native `/fotor-connect`
completion or natural-language skill discovery. Read references relative to the
actual skill directory; no package README or manifest is assumed above it.

From the same project, use `kilo mcp list` for native status. Reuse a valid grant;
when authorization is required, use `kilo mcp auth fotor` and complete consent in
the ordinary external browser. Native HTTP/OAuth and complete tool discovery
remain subject to user permissions. The 300000 ms setting covers native waiting;
valid progress can reset it, and explicit user settings remain authoritative.
See the [authentication guide](plugins/kilo/fotor/skills/fotor-connect/references/authentication.md).

### Website, balance and maintenance

Confirm the external browser and its existing login state before requesting a
website handoff. Open the original returned URL once and have the user confirm
the final page. The balance skill queries only the user's own Fotor balance.

For MCP disable/enable, change the owned project entry's `enabled` value; local
skills may remain discoverable. Before updating or removing files, compare them
with the retained install inventory and stop on unexpected edits. Manage the
owned skill directories and Fotor configuration separately, preserving unrelated
resources and native grants. After reinstallation and a full CLI restart, verify
paths, files and one approved read-only query. These checks are manual deployment
and reload checks, not native market installation or automatic bundle upgrades.


<a id="hermes"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/hermes-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/hermes.svg" /><img src="assets/agents/hermes.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; Hermes Agent Desktop / CLI

### Hermes plugin installation

#### Install from the Desktop catalog

In Hermes Agent Desktop, select your profile and open **Capabilities → Plugins**.
Search for `fotor` with the tier filter set to **All** or **Community**.
On the **Fotor** card, check the listed version and click **Install** (**+**).
Enable the plugin if needed, then follow the
[MCP connection steps](#hermes-mcp-registration-and-connection) in the same profile.

#### Test release

Select `release/test` once that public source is verified.

Set `public_ref` to that branch or Tag, `source_checkout` to a new directory, and `hermes_profile` to your existing target profile. Download and resolve the full 40-character commit:

```bash
git clone --single-branch --branch "$public_ref" https://github.com/fotor-ai/fotor-agent-plugins.git "$source_checkout"
public_sha=$(git -C "$source_checkout" rev-parse HEAD)
```

Compare that commit and `plugins/hermes/fotor/` with the reviewed source. Confirm plugin version **0.11.1** and release channel **production**. Downloading is not installation; install from the public URL pinned to this commit:

```bash
hermes -p "$hermes_profile" plugins install "https://github.com/fotor-ai/fotor-agent-plugins.git#plugins/hermes/fotor" --ref "$public_sha" --no-enable
hermes -p "$hermes_profile" plugins enable fotor
hermes -p "$hermes_profile" plugins list --user --json
```

Keep native scan and consent checks. Review an existing same-name plugin or skill before replacement. Preserve current profile settings and the separate Fotor MCP configuration and authorization.

Hermes CLI and Desktop can share a profile and installation. Select that same
profile in Desktop; verify the actual running core before acceptance. Current
implementation targets 0.23.1.

#### Official catalog alternative

Use this alternative only when the [official catalog](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugin-catalog)
lists `fotor` with the expected version, public repository, full commit and
`plugins/hermes/fotor` subdirectory. A GitHub Release does not establish listing.
If the entry is absent or does not match, use a verified Git source above.

```bash
hermes -p "$hermes_profile" plugins install fotor --no-enable
hermes -p "$hermes_profile" plugins enable fotor
hermes -p "$hermes_profile" plugins list --user --json
```

Omit `--ref` when installing by name so Hermes records the reviewed catalog origin.

### Hermes MCP registration and connection

The skills plugin does not register MCP. Inspect the target profile first and
stop at an existing Fotor entry or ambiguous skill source. The
[configuration example](plugins/hermes/fotor/mcp.example.json) is documentation,
not an auto-loaded manifest. Add a new entry disabled with native approvals:

```bash
hermes -p "$hermes_profile" config set mcp_servers.fotor '{"url":"https://mcp.fotor.com/mcp","auth":"oauth","enabled":false,"trust":"untrusted"}'
hermes -p "$hermes_profile" mcp login fotor
# After native authorization and connection succeed:
hermes -p "$hermes_profile" config set mcp_servers.fotor.enabled true
```

Reuse valid authorization. When consent is required, the user completes the
native flow in an ordinary external browser. Preserve current approvals and
explicit settings; this package adds no timeout override. Hermes 0.23.1 uses
300 seconds for tool calls by default. Select `fotor:fotor-connect` through the
client's available skill entry or ask Hermes to find the Fotor connection skill.
Follow [Hermes authentication](plugins/hermes/fotor/skills/fotor-connect/references/authentication.md)
for actual tool discovery, bounded authorization, known host conditions and
client-specific browser paths.

### Hermes updates and removal

Compare installed files and recorded configuration before replacing content.
Keep a rollback source and stop on user modifications or ambiguous ownership.
To change a fixed Git commit or switch between Git and catalog sources, remove
only the verified Fotor skills plugin, then follow the selected installation
route above:

```bash
hermes -p "$hermes_profile" plugins remove fotor
```

This is a source/version replacement, not an automatic upgrade. Explicit Git
`--ref` installs stay pinned. For a catalog install, use the read-only
`hermes -p "$hermes_profile" plugins check-updates --json` to inspect the Fotor
entry; it also lists other plugins, which need no changes. When a newer reviewed
catalog version is available, inspect its changes before running
`hermes -p "$hermes_profile" plugins update fotor`. A first catalog installation
and a no-update result do not prove a cross-version upgrade.

Native `plugins disable` / `enable`
control skills, while `mcp_servers.fotor.enabled` controls the separate service.
For this credential-preserving lifecycle, remove the plugin with `plugins remove
fotor` and remove only its native configuration with `config unset
mcp_servers.fotor`. Keep native authorization and unrelated entries. The native
`mcp remove` command also removes OAuth tokens and is not used by this procedure.

Reload the actual shared gateway only when other sessions will not be affected,
then verify the installed version, skills and an approved read-only query from
a new session. CLI and Desktop sharing one installation is not two independent
installations. A local fixed-source reinstall is not a public-channel upgrade.


<a id="omp"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/omp-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/omp.svg" /><img src="assets/agents/omp.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; omp (oh-my-pi)

#### Test release

Set `source_checkout` to a new absolute path outside your target Git project.
Download the public test branch and compare the full commit with the test release you intend to install.

```bash
git clone --single-branch --branch release/test https://github.com/fotor-ai/fotor-agent-plugins.git "$source_checkout"
git -C "$source_checkout" rev-parse HEAD
```

Check that `.omp-plugin/marketplace.json` selects `./plugins/omp/fotor`.
If `fotor-ai` already points to this checkout, skip registration. If it points
elsewhere, review the projects using it before changing the source. Keep the
checkout available and run the following in the target Git project.

```bash
omp plugin marketplace add "$source_checkout"
omp plugin install fotor@fotor-ai --scope project
omp plugin list --json
omp skill list --json
```

Verify project scope and Fotor **0.12.0** (production channel).

Use `/skill:fotor-connect` and `/mcp list` in the active session. Check the
source, not just the name: older Fotor catalogs resolve the same plugin ID to
the Claude Code package. The omp package contributes six skills and the native
`fotor:fotor` HTTP server. Preserve the profile's approval policy and use
native OAuth when needed.


<a id="antigravity"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/antigravity-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/antigravity.svg" /><img src="assets/agents/antigravity.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; Google Antigravity App / CLI

Fotor **0.13.0** is distributed on the **production** package channel.
The App and CLI share one installation when they use the same operating-system account.

Install directly from GitHub with Antigravity CLI 1.5.15 on the App or CLI host. For an existing Fotor installation, first verify its source and local changes.

```bash
(umask 022 && agy plugin install https://github.com/fotor-ai/fotor-agent-plugins/tree/release/test/plugins/antigravity/fotor)
```

For a checkout pinned to a full commit, use the local-directory procedure below.

[App installation](#install-for-the-antigravity-app) · [CLI installation](#install-for-the-antigravity-cli)

### Install for the Antigravity App

1. On the computer running the App, open a terminal under the same user account
   and run the [Antigravity installation command](#antigravity-installation-command)
   below. If this version is already installed with `agy`, continue with step 2.
2. Open **Customizations → Installed → Fotor** in the App. Check that Fotor is
   enabled and its version is **0.13.0**.
3. If sign-in is required, open **Accounts** and select **Sign in** for
   `fotor` at `mcp.fotor.com`. Complete authorization in your browser and
   enter a code in the App if prompted.
4. Open **MCP** and look for a connected Fotor service with `list_models`.
   In a new project conversation, ask “Which image models are available in Fotor?”

### Install for the Antigravity CLI

1. Run the [Antigravity installation command](#antigravity-installation-command)
   below in a terminal. If you already installed Fotor for the App under this
   account, run `agy plugin list --json` to check its version and enabled state.
2. Start `agy` in your project. Open `/plugin`, select **Installed → Fotor**,
   and choose **Sign in** if prompted. Complete authorization in your browser
   and enter any requested code in the CLI.
3. Open `/mcp` to check that `fotor_fotor` is connected. Type `/fotor` and
   select `/fotor:fotor-connect` to use the connection skill.

### Antigravity installation command

You need Git and the [Antigravity CLI (`agy`)](https://antigravity.google/docs/getting-started/).

Open the [public test branch](https://github.com/fotor-ai/fotor-agent-plugins/tree/release/test) and check its version table.

In your terminal, enter `public_sha='…'`, replacing the ellipsis with the full
40-character commit shown on GitHub. Run the block from a directory where
`fotor-antigravity` does not yet exist.

If `agy plugin list --json` already shows Fotor, check its source and files
before replacing it. Resolve any same-name workspace skill or MCP service first.

```bash
(
  set -eu
  test -n "$public_sha"
  git clone --single-branch --branch release/test \
    https://github.com/fotor-ai/fotor-agent-plugins.git fotor-antigravity
  cd fotor-antigravity
  test "$(git rev-parse HEAD)" = "$public_sha" || exit 1
  git checkout --detach "$public_sha"
  agy plugin validate --strict --json ./plugins/antigravity/fotor
  agy plugin install ./plugins/antigravity/fotor
  agy plugin list --json
)
```

If Fotor shows an account but MCP reports `Unauthorized`, use Fotor’s account
controls in the affected client to sign out and sign in again. [Antigravity authorization guide](plugins/antigravity/fotor/skills/fotor-connect/references/authentication.md)


<a id="cline"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/cline-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/cline.svg" /><img src="assets/agents/cline.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; Cline Desktop / CLI

### Install from Git with Cline

On the Hub host used by CLI and Desktop, install the six skills once. If
Fotor is already installed, check its source in `cline config plugins --json`
and its skills in `cline config skills --json` first. Also check for an
existing portable copy at `~/.agents/plugins/fotor/`. Keep one active Fotor
skill source per Hub.

```bash
cline plugin install "https://github.com/fotor-ai/fotor-agent-plugins.git@release/test"
```

Open a new session. Check that `cline config plugins --json` includes
`fotor` and `cline config skills --json` lists its six `fotor-*` skills.
The installed files, including each skill's references, live under Cline's
plugin store. Continue with the connection steps for your client.

**Changing sources.** Retain the old source and check for local edits. For
a native Git installation, confirm that `cline config plugins --json` shows
exactly one `fotor` and that its path belongs to the source you intend to
replace. Run `cline plugin uninstall fotor` before installing another ref.
For a portable copy, check ownership and compare it to its retained package.
Move the verified directory outside `~/.agents/plugins/` and keep it for
rollback. Resolve modifications or use by another client before moving it.
If the new install fails, inspect the active sources. Restore the verified
portable backup to its original location or reinstall the previous native Git
commit, then check the Fotor skill paths. Leave the registered `fotor` MCP
service and its grant in place.

<details>
<summary>Alternative installation from a verified local checkout</summary>

### Get the Cline package

Open the collection's [`release/test`](https://github.com/fotor-ai/fotor-agent-plugins/tree/release/test) on GitHub. Copy the full 40-character **commit** shown on GitHub. In Bash
on the Hub host, set `public_sha` to that value and `checkout` to a new
absolute directory outside `~/.agents/plugins/`. Keep this checkout for
verification and recovery.

```bash
(
  set -eu
  umask 022
  test -n "$public_sha"
  test ! -e "$checkout" && test ! -L "$checkout" || exit 1
  git clone --single-branch --branch release/test \
    https://github.com/fotor-ai/fotor-agent-plugins.git "$checkout"
  test "$(git -C "$checkout" rev-parse HEAD)" = "$public_sha"
  git -C "$checkout" checkout --detach "$public_sha"
)
```

The Cline package is `plugins/cline/fotor/` in this checkout. Check that its
`plugin.json` names `fotor` and version **0.14.0** (production channel).

### Install or update the six skills

CLI and Desktop use one copy at `~/.agents/plugins/fotor/` on the same Hub.

- **First installation.** Check for another portable package or ordinary skill
  supplying the same names. Follow the [verified installation steps](plugins/cline/fotor/README.md#verified-installation-and-rollback)
  with the target directory absent.
- **Existing installation.** Locate the verified package used for the current
  install. Follow the [replacement and rollback steps](plugins/cline/fotor/README.md#verified-installation-and-rollback) to
  compare every file and its permissions, stage the new package outside the
  discovery directory and retain the previous copy. Resolve any local edits
  or ownership conflict before switching.

</details>

### Connect from the CLI

Run `cline config mcp --json` locally. Reuse the enabled `fotor` service at
`https://mcp.fotor.com/mcp` and its grant. Only for a new registration, open the interactive wizard:

```bash
cline mcp add fotor https://mcp.fotor.com/mcp --transport http
```

Select **Remote (HTTP)** and **OAuth**. Leave the client ID empty for dynamic
registration. If a registered service needs a fresh grant, open `cline mcp`
and choose **Authorize OAuth** for that entry. A fresh Fotor MCP sign-in expires the previous MCP login for
the same account. Confirm before continuing and complete consent in your
browser. Start `cline` in your project. In **Settings → Skills**, look for six
enabled Fotor skills. Open `fotor-connect` for a native installation or
`fotor:fotor-connect` for a portable copy, then ask for image models.

### Connect from Desktop

Open your project on the local Hub used by the CLI. In **Customize → Installed**, confirm
Fotor and its six skills. Inspect the existing `fotor` entry in MCP settings.
If Desktop is the first client used to register the service, select **Add MCP
Server → Remote → Streamable HTTP**, enter `fotor` and `https://mcp.fotor.com/mcp`, then
authorize using the native OAuth action with your consent. Start a new
conversation and ask “Which image models does Fotor offer?”

Package replacement preserves Cline's separately managed registration, native
grant, tool approvals and timeouts. Use Cline's plugin controls for the installed source. [Cline authentication guide](plugins/cline/fotor/skills/fotor-connect/references/authentication.md)


<a id="copilot"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/copilot-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/copilot.svg" /><img src="assets/agents/copilot.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; GitHub Copilot Desktop / CLI

### Install in Copilot Desktop

1. Open a project on **This computer**. In **Customize**, open marketplace
   settings next to the marketplace selector and choose **Add marketplace**.
2. Enter `https://github.com/fotor-ai/fotor-agent-plugins.git#release/test`. Select the **fotor-ai** marketplace,
   search for **Fotor** and click **Install**.
3. Under **Installed**, check the Fotor version. Under **Skills** and **MCP**,
   check the six Fotor skills and the plugin's `fotor` service. Use your
   existing grant or follow the [native authorization steps](plugins/copilot/fotor/skills/fotor-connect/references/authentication.md).

### Install in Copilot CLI

Register Fotor's marketplace, then install the plugin.

```bash
copilot plugin marketplace add https://github.com/fotor-ai/fotor-agent-plugins.git#release/test
copilot plugin install fotor@fotor-ai
copilot plugin list --json
copilot skill list --json
copilot mcp get fotor --json
```

If `fotor-ai` is already registered, check its source with
`copilot plugin marketplace list` before switching. In the Copilot marketplace
(`.github/plugin/marketplace.json`), Fotor resolves to `./plugins/copilot/fotor`.
Check the installed version, six skills and plugin-owned `fotor` MCP service.
Open `/mcp` in a new local session to check the connection.


<a id="devin"></a>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/agents/devin-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/agents/devin.svg" /><img src="assets/agents/devin.svg" width="24" height="24" alt="" align="absmiddle" /></picture>&nbsp; Devin Desktop / CLI

### Install on this computer

Open [`release/test` on GitHub](https://github.com/fotor-ai/fotor-agent-plugins/tree/release/test) and check that its version table lists Devin **0.16.0-test.1**. Open the commit page for that revision and set
`public_sha='…'` to its full 40-character commit SHA. Run this block in a
directory where you can keep a new `fotor-devin` checkout.

```bash
(
  set -eu
  git clone --single-branch --branch release/test \
    https://github.com/fotor-ai/fotor-agent-plugins.git fotor-devin
  cd fotor-devin
  test "$(git rev-parse HEAD)" = "$public_sha" || {
    echo "Commit mismatch. Check the selected GitHub revision." >&2
    exit 1
  }
  git checkout --detach "$public_sha"
  devin plugins install --local ./plugins/devin/fotor
  devin plugins info fotor
)
```

Check that Fotor's source resolves to `plugins/devin/fotor` in this checkout.
Devin links this directory on your computer, so keep it in place while Fotor
is installed. Desktop and CLI under the same user configuration share this
registration.

### Devin Desktop

Open **Agent View** for your project with `devin-desktop --agents /path/to/project`
and select **Devin Local**. In **Customize**, check the enabled Fotor plugin under
**Plugins**, its six skills under **Skills**, and the plugin-owned `fotor`
service under **MCPs → This computer**. Start a new Devin Local conversation
in that project.

### Devin CLI

Start a fresh CLI session in your project. Use `devin skills list` to find
`/fotor:fotor-connect` and `devin skills show <id>` to inspect it. Find Fotor
with `devin mcp list` and check its source with `devin mcp get <server>`.

For either client, follow the [Fotor connection and sign-in guide](plugins/devin/fotor/skills/fotor-connect/references/authentication.md)
if the service needs authorization.


## Documentation

- [Codex plugin guide](plugins/codex/fotor/README.md)
- [Claude Code plugin guide](plugins/claude-code/fotor/README.md)
- [Cursor plugin guide](plugins/cursor/fotor/README.md)
- [Pi plugin guide](plugins/pi/fotor/README.md)
- [DeepSeek Harness installation guide](https://github.com/fotor-ai/dsh-fotor-plugin/blob/HEAD/INSTALL.md)
- [Kimi Code Desktop / CLI plugin guide](https://github.com/fotor-ai/kimi-fotor-plugin#readme)
- [OpenCode installation guide](https://github.com/fotor-ai/opencode-fotor-plugin#readme)
- [Kilo CLI plugin guide](plugins/kilo/fotor/README.md)
- [Hermes Agent plugin guide](plugins/hermes/fotor/README.md)
- [omp (oh-my-pi) plugin guide](plugins/omp/fotor/README.md)
- [Google Antigravity App / CLI plugin guide](plugins/antigravity/fotor/README.md)
- [Cline Desktop / CLI plugin guide](plugins/cline/fotor/README.md)
- [GitHub Copilot Desktop / CLI plugin guide](plugins/copilot/fotor/README.md)
- [Devin Desktop / CLI plugin guide](plugins/devin/fotor/README.md)

<details>
<summary>Service and verification</summary>

This test build connects to Fotor's production service and website using your Fotor account. Each skill includes its own four runtime reference documents.

### Verification scope

Package checks cover files, references, and configuration. Verify installation, MCP authorization and calls, website login, credit links, uploads, and media execution separately in the selected host and environment. A release or model query does not establish successful website login or completed media results.

</details>

## License

[Apache-2.0](LICENSE)

Agent product names, logos and trademarks shown in this README belong to their respective owners. They are used only to identify supported products and do not imply endorsement or affiliation.

Third-party SVG artwork retains its original license and [attribution](assets/agents/NOTICE.md).
