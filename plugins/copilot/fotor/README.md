# Fotor for GitHub Copilot Desktop / CLI

<p align="center"><img src="assets/logo.svg" width="72" alt="Fotor logo" /></p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=version&amp;message=0.15.0-test.2&amp;color=087f8c&amp;style=flat-square" height="20" alt="Version" />
  <img src="https://img.shields.io/static/v1?label=channel&amp;message=test&amp;color=a56800&amp;style=flat-square" height="20" alt="Release channel" />
  <img src="https://img.shields.io/static/v1?label=license&amp;message=Apache-2.0&amp;color=57606a&amp;style=flat-square" height="20" alt="Apache-2.0 license" />
</p>

Use Fotor for images, video and audio in a **This computer** conversation in
GitHub Copilot Desktop or a local Copilot CLI session. The
[plugin](plugin.json) includes six skills and a [remote MCP service](mcp.json).

| Field | Value |
| --- | --- |
| Plugin | `fotor@fotor-ai` |
| Version | `0.15.0-test.2` |
| Package channel | `test` |
| Host baseline | GitHub Copilot Desktop `1.5.0` (**This computer**) · Copilot CLI `1.0.116` |
| MCP endpoint | `https://mcp.fotor.com/mcp` |

<a id="copilot"></a>

## GitHub Copilot Desktop / CLI

### Install in Copilot Desktop

1. Open a project on **This computer**. In **Customize**, open marketplace
   settings next to the marketplace selector and choose **Add marketplace**.
2. Enter `https://github.com/fotor-ai/fotor-agent-plugins.git#release/test`. Select the **fotor-ai** marketplace,
   search for **Fotor** and click **Install**.
3. Under **Installed**, check the Fotor version. Under **Skills** and **MCP**,
   check the six Fotor skills and the plugin's `fotor` service. Use your
   existing grant or follow the [native authorization steps](skills/fotor-connect/references/authentication.md).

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


## Account and data

GitHub Copilot handles OAuth and tool permissions. Fotor receives the prompts
and reference media needed for the operation you request. Media generation
and processing may use credits. [Fotor service workflow](skills/fotor-connect/references/mcp-integration.md)

## License

[Apache License 2.0](LICENSE)
