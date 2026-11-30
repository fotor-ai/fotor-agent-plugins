---
platform: copilot
---

# Find and connect Fotor in GitHub Copilot

## Identify the installed source

In CLI, inspect `copilot plugin list --json`, `copilot skill list --json`
and `copilot mcp get fotor --json`. In Desktop, choose **This computer** for
the project and open **Customize → Installed**, **Skills** and **MCP**.
The marketplace is `fotor-ai`. Its GitHub Copilot entry selects
`./plugins/copilot/fotor`; the collection also has a Claude Code package
named `fotor`. Check the marketplace source, the six skill locations and
the plugin-owned server when resolving a collision.

Use the host's discovered Fotor connection skill. Read its local
`references/authentication.md`. From the actual skill directory, the package
root is two levels up and `plugin.json` gives the installed version. The
package's `mcp.json` declares one Streamable HTTP service at
`https://mcp.fotor.com/mcp`.

## Connection, permissions and browser

The shell MCP listing describes configuration. Use the interactive `/mcp`
view in CLI or the local project's MCP view in Desktop for connection status
and available tools. Keep user and organization tool restrictions in force.
If the host reports that third-party MCP is disabled by policy, report that
condition and stop. For an unknown connection state, follow the bounded
diagnosis in [MCP integration](mcp-integration.md).

Reuse a valid Fotor grant. When the plugin-owned server requires a new login,
explain that a new Fotor MCP login invalidates the previous MCP login for
that account, including one in another client. Wait for explicit consent.
In CLI use `/mcp auth fotor` once. In Desktop use the native authentication
action offered for the Fotor server. The user completes Fotor consent in the
ordinary browser and returns to the same client. Keep credentials in the
host. Inspect the connection again before continuing the requested operation.
GitHub sign-in identifies the Copilot user. Opening a Fotor website link is
a separate action with its own user intent and browser session.

## Generation choices

If an actual proposed quality setting increases the model's recommended
default and there is no matching consent, show the specific change and
possible extra Fotor credits. Use the host's interactive choice if available.
Offer that quality, a draft at the recommended defaults, and cancellation.
Wait for an explicit selection. Cancellation, interruption or silence ends
the task before a submission. Preserve the user's content and aspect ratio.
For a default draft, give the short credit notice and submit once. If a task
was accepted and its result is uncertain, keep the returned task ID and
stop before another submission. [Service workflow](mcp-integration.md)
