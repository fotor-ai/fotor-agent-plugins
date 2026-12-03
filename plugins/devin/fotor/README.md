# Fotor for Devin Desktop / CLI

<p align="center"><img src="assets/logo.svg" width="72" alt="Fotor logo" /></p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=version&amp;message=0.16.0&amp;color=087f8c&amp;style=flat-square" height="20" alt="Version" />
  <img src="https://img.shields.io/static/v1?label=channel&amp;message=production&amp;color=238636&amp;style=flat-square" height="20" alt="Release channel" />
  <img src="https://img.shields.io/static/v1?label=license&amp;message=Apache-2.0&amp;color=57606a&amp;style=flat-square" height="20" alt="Apache-2.0 license" />
</p>

Use Fotor in Devin Local in Desktop or in Devin CLI. The [plugin manifest](.devin-plugin/plugin.json)
bundles six skills and the [MCP declaration](.mcp.json) connects them to Fotor.

| Field | Value |
| --- | --- |
| Plugin | `fotor` |
| Version | `0.16.0` |
| Package channel | `production` |
| Verified Desktop version | `3.16.11` |
| Verified CLI version | `3000.15.14` |
| MCP endpoint | `https://mcp.fotor.com/mcp` |

<a id="devin"></a>

## Devin Desktop / CLI

### Install on this computer

On [GitHub Releases](https://github.com/fotor-ai/fotor-agent-plugins/releases), choose the collection tag that lists Devin **0.16.0**. Set `release_tag` to its exact name (for example `release_tag='v0.16.0'` when the versions match). Open the commit page for that revision and set
`public_sha='…'` to its full 40-character commit SHA. Run this block in a
directory where you can keep a new `fotor-devin` checkout.

```bash
(
  set -eu
  git clone --single-branch --branch "$release_tag" \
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

For either client, follow the [Fotor connection and sign-in guide](skills/fotor-connect/references/authentication.md)
if the service needs authorization.


## Account and data

Devin manages OAuth and tool approvals. Fotor receives the prompts and
reference media needed for your request. Generation and processing may use
credits. [Fotor service workflow](skills/fotor-connect/references/mcp-integration.md)

## License

[Apache License 2.0](LICENSE)
