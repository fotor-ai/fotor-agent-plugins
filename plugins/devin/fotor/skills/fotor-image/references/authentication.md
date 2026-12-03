---
platform: devin
---

# Connect Fotor in Devin Desktop / CLI

## Identify the active plugin

Use the `fotor` plugin registered on this computer from the Devin package
subdirectory `plugins/devin/fotor`. A local workspace skill can share the short
name of `/fotor:fotor-connect`. Verify the qualified skill and its actual base
directory before reading `references/authentication.md` and the package's
`../../.devin-plugin/plugin.json` to confirm the version.

### Devin Desktop

Open **Agent View** for the intended project and select **Devin Local**. Under
**Customize → Plugins**, check that Fotor is enabled. Under **Skills**, locate
the six Fotor skills and the plugin-owned connection skill. Under
**MCPs → This computer**, check the active `fotor` service and its connection status.

### Devin CLI

Use `devin plugins list` and `devin plugins info fotor` to verify the version
and installation source. In a fresh session, run `devin skills list` and use
`devin skills show` with the reported connection skill ID. Find the service
with `devin mcp list` and inspect its source with `devin mcp get <server>`.

In either client, verify that the installed plugin owns the active service
at `https://mcp.fotor.com/mcp`. Project-local, project, user and imported
services may have the same name. Report a source conflict or an organization
policy block before using the service.

## Authentication and tool approval

Devin sign-in identifies the host user. Fotor grants access separately. Reuse
the current Fotor grant. If the selected service requires authentication, explain
that a new Fotor MCP login invalidates that account's previous MCP login,
including in another client. Ask for explicit consent before starting one
native login in the active client.

- In Desktop, select **Authenticate** for `fotor` under **MCPs → This computer**.
- In CLI, run `devin mcp login <server>` once with the name reported by Devin.

Let the user complete the native browser flow. Keep credentials in Devin.
Check the active service and available tools before resuming the request.

Respect the active tool permissions. For an image model list, use the plugin's
discovered `list_models` with `media_type=image`. Stop after an ambiguous
response and retain the available result. A Fotor website handoff uses a
separate browser session and requires a website request.
[Fotor service workflow](mcp-integration.md)
