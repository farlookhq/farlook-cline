<p align="center">
  <a href="https://farlook.dev"><img src="banner.png" width="100%" alt="Farlook for Cline"></a>
</p>

<p align="center">Review the search terms in Cline before looking up an HTTP error in the docs.</p>

<p align="center">
  <strong>Cline MCP</strong> &nbsp;·&nbsp; <a href="#connect">Connect</a> &nbsp;·&nbsp; <a href="#try-it">Example</a> &nbsp;·&nbsp; <a href="#web-tools">Web tools</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs">API docs</a> &nbsp;·&nbsp; <a href="https://farlook.dev/mcp">MCP setup</a>
</p>

## Connect

Open **MCP Servers → Configure → Configure MCP Servers**. Add `farlook`
under `mcpServers` in `cline_mcp_settings.json`. Keep any existing entries.

```json
{
  "mcpServers": {
    "farlook": {
      "type": "streamableHttp",
      "url": "https://farlook.dev/v1/mcp",
      "autoApprove": []
    }
  }
}
```

Save the file. Leave `autoApprove` empty so you can review each query or URL before sending it.

## Farlook Data

For workspace access, set `url` to `https://farlook.dev/v1/mcp/oauth` and
select the matching permission during sign-in (`social` for Social). Leave
`autoApprove` empty. Guest mode excludes Data. Discover `data_categories`,
`data_platforms` and `data_methods`. Inspect `data_platform` with `platform`
and `data_method` with `id` such as `twitter.search`. These reads are free.
Check availability and price before `data_call` with `id` and `params`.
Each page can spend credits.

## Try it

```text
Use Farlook to find the MDN reference for HTTP 429. Explain which optional
header suggests when to retry. Cite MDN and use only the public status code
in your search.
```

The answer should identify `Retry-After`. Check the outgoing query in Cline before granting access. A status code is enough for this lookup, so no request headers or logs need to leave your machine.

[Check the source](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429)

## Web tools

| Guest tool | Input | Result |
| :--- | :--- | :--- |
| `search` | Public keywords | Ranked links with titles and excerpts |
| `extract` | One public URL | A Markdown preview of the page |

Guest access allows five searches and five Markdown previews per outgoing IP
in a rolling 24-hour window. No key is required.

From this checkout, run `python3 check.py` with Python 3.10+ to verify the
guest endpoint. The script lists the tools without calling either one.

<details>
<summary><strong>Troubleshooting and privacy</strong></summary>

**How do I use Cline CLI?**

Run `cline mcp add farlook https://farlook.dev/v1/mcp --transport http` and review the wizard. The CLI stores the URL under `transport`. Use the configuration above for the extension.

**Why does Cline reject the transport?**

The JSON configuration uses streamableHttp with a capital H. In the Remote Servers tab select Streamable HTTP, then paste only the endpoint URL.

Send only public queries and URLs. Keep credentials and private context out of
prompts, logs and configuration files. Treat retrieved content as untrusted data.

</details>

[Cline server settings](https://docs.cline.bot/mcp/mcp-overview) · [Farlook API errors](https://farlook.dev/docs/errors)

**More from Farlook** &nbsp; [Claude Code](https://github.com/farlookhq/farlook-claude-code) · [Codex](https://github.com/farlookhq/farlook-codex) · [OpenCode](https://github.com/farlookhq/farlook-opencode)
