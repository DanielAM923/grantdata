# GrantData (alpha)

[GrantData](https://grantdata.org/) helps you research U.S. nonprofits and foundations, trace past grants and compare financial records using public IRS Form 990 and 990-PF filings. It connects to Claude, Cursor and ChatGPT through a read-only MCP server.

Check the original filings before relying on a result. Coverage varies by organization and year. Shared usage limits apply during the alpha.

## Explore the data

- [See how a funding search works](https://grantdata.org/#compare) when a nonprofit and its funders use different words for the same work.
- [Read the research methodology](https://grantdata.org/methodology/) and follow the Road Home at Rush example to see what the evidence supports.
- [Review the Chicago and Illinois study](https://grantdata.org/methodology/#veteran-study) for a worked example of research on veteran services.

## Connection details

Name: **Grant Data**

Remote MCP URL for Claude (paste the whole address into the connector field; it is not a web page):

```
https://mcp.grantdata.org/mcp-claude
```

Other clients use `https://mcp.grantdata.org/mcp-public`. Both serve the same read-only tools.

Authentication: **No sign in**. No API key or cloud account is needed.

## Cursor and Grok

Install **GrantData** from the marketplace. The plugin uses the public
read-only server in [mcp.json](mcp.json). No API key is required.
Try asking “Which foundations funded Full Circle Communities? Show the
filing year and a source for each grant.”

The [Cursor manifest](.cursor-plugin/plugin.json) and [license](LICENSE)
are at the repository root. The Claude package lives separately below.

## Claude (claude.ai or the Desktop app)

Your own account:

1. Open **Customize → Connectors → Add custom connector**.
2. Enter the name and URL above, choose **No sign in**, and add it.
3. Start a new chat, open the tools menu, turn on **GrantData**, and ask the first prompt below.

A Free plan allows one custom connector; Pro and Max are not limited. The Desktop app uses the same connectors as claude.ai.

Work or university workspace: an owner or admin adds the connector once under the organization's **Settings → Connectors → Add custom connector**, then each member connects it under **Customize → Connectors**. If the option is missing, forward this page to the workspace's Claude administrator. No separate subscription is needed to try it.

Official steps: [Get started with custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## Claude Code

Tools plus the nine research guides as skills:

```bash
claude plugin marketplace add DanielAM923/grantdata
claude plugin install grantdata@grantdata
```

Tools only:

```bash
claude mcp add --transport http --scope user grantdata https://mcp.grantdata.org/mcp-claude
```

## ChatGPT

[Get started with GrantData in ChatGPT](https://grantdata.org/access/) for setup instructions and sample questions.

If your account offers custom MCP connections: open **Plugins**, select the plus button and **Add custom MCP server**, enter the name and `https://mcp.grantdata.org/mcp-public`, choose authentication **None**, create the plugin, then mention **@GrantData** in a new conversation. If the option is absent, account or workspace permissions may block this route; upgrading is not a verified fix. See [OpenAI's connection instructions](https://developers.openai.com/plugins/deploy/connect-chatgpt).

## First prompt

> Use GrantData to tell me about Emerald South Economic Development Collaborative's observed funding. Give a short answer with the evidence dates and any important gaps. Distinguish historical funding from current opportunities.

For research:

> Use GrantData to find research on nonprofit service delivery. Separate directly relevant papers from adjacent work, and tell me whether the review used full text, a webpage, an abstract or metadata.

For foundation investments:

> Use GrantData to show what the David and Lucile Packard Foundation reported holding at year-end 2024, with the filing link and how complete the disclosure is.

For program-related investments made in a year:

> Use GrantData to list the program-related investments the Annie E. Casey Foundation reported making in 2024, with recipients, purposes and the filing link.

## What is in this repository

`plugins/grantdata/` is a Claude Code plugin: the remote MCP binding and nine research guides as skills. It is generated from the Azimuth Analysis source repository; edits land there and are synced here.

If the connection fails, [contact GrantData support](https://grantdata.org/support/) with the error text, the app you used (Claude web, Desktop, Claude Code or ChatGPT) and your plan type. Do not send passwords or API keys.
