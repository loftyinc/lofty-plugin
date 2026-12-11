# Lofty Plugin

The Lofty plugin connects an AI assistant to [Lofty](https://lofty.com): your CRM (leads, transactions, communication history) and your Lofty website.

It bundles the Lofty MCP server with skills for the website:

| Skill | What it does |
|---|---|
| `website-builder` | Builds or rebuilds your Lofty website from your profile |
| `website-editor` | Edits pages, navigation, colours and fonts in a draft you preview, then publishes |
| `website-blog` | Writes, publishes, schedules and manages blog posts |
| `website-seo-checkup` | Checks the website's SEO and fixes titles, descriptions and keywords with your approval |

## Install

In Claude Code (2.1.275 or later):

```
/plugin install lofty --marketplace loftyinc/lofty-plugin
```

Or from a shell:

```
claude plugin marketplace add loftyinc/lofty-plugin
claude plugin install lofty@lofty
```

Sign in through the **Lofty** connector on claude.ai: add it once and sign in with your Lofty account, and Claude Code uses that sign-in for this plugin's tools. Signing in from `/mcp` with the plugin alone does not work. Building, editing and blogging on the website need the Hyperlocal Website package; a Full Website package can read its website.

## Layout

```
.claude-plugin/plugin.json       # plugin manifest
.claude-plugin/marketplace.json  # marketplace listing this repository's plugin
.mcp.json                        # the Lofty MCP server, https://mcp.lofty.com/mcp
skills/                          # one folder per skill
```

Support: https://lofty.com/contact-us
