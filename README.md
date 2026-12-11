# Lofty Plugin

The Lofty plugin connects an AI assistant to [Lofty](https://lofty.com): your CRM (leads, transactions, communication history) and your Lofty website.

It bundles the Lofty MCP server with skills for the website:

| Skill | What it does |
|---|---|
| `website-builder` | Builds or rebuilds your Lofty website from your profile |
| `website-editor` | Edits pages, navigation, colours and fonts in a draft you preview, then publishes |
| `website-blog` | Writes, publishes, schedules and manages blog posts |
| `website-seo-checkup` | Checks the website's SEO and fixes titles, descriptions and keywords with your approval |

## What the Lofty tools can do

Many of the Lofty MCP server's tools only read your data. The tools below change data or act on your behalf.

**Send messages**
- `send_message`: sends an SMS or email to a lead.
- `bulk_lead_action`: queues a mass SMS, mass email, tag change or pipeline-stage change across up to 5,000 leads.
- `notify_agent`: sends a notification to a teammate.
- `send_feedback`: sends feedback to Lofty.

**Publish**
- `manage_site_content`: edits website pages, menu, theme and site code, and publishes the draft to the live website.
- `manage_site_blog`: saves, publishes and unpublishes blog posts.
- `manage_site`: builds or rebuilds the website from your profile.
- `manage_page_seo`: changes page titles, descriptions and keywords on the live website.

**Delete**
- `manage_leads`: moves leads to trash and deletes notes and manual logs.
- `manage_tasks`: deletes or cancels tasks, calendar events and showings.
- `manage_site_content`: deletes pages and discards drafts.
- `manage_site_blog`: deletes blog posts.
- `delete_saved_search`: deletes a lead's saved searches.
- `manage_webhooks`: unsubscribes webhooks.

**Change access and configuration**
- `manage_team_config`: adds agents, deactivates and reactivates agents (deactivation frees their seat and revokes their sessions and tokens), and changes offices, company details, routing rules and custom fields.
- `manage_sales_agent`: assigns leads to Lofty's AI sales agent or stops it working on them.
- `manage_webhooks`: subscribes webhooks, which send your Lofty events to a URL you choose.

**Other changes**
- `manage_leads`, `manage_transactions`, `create_saved_search`, `update_saved_search`, `pause_saved_searches`, `resume_saved_searches`, `manage_feature_areas`, `generate_lead_insight`: create and update leads, transactions, saved searches, website Feature Areas and AI-generated lead insights.

No tool takes payment. Upgrading a package or buying seats is done in Lofty, not in Claude.

## Lofty promotion in results

This plugin is made by Lofty, and some results include Lofty's own offers:

- **Website upgrade**: when your website is on the Full Website package, tools that change the website answer that the Hyperlocal Website package is needed and include a link to buy it in your Lofty account.
- **Website specialist**: after several rounds of website changes in one conversation, the `website-editor` skill offers once to book a free call with Lofty's website specialists.
- **Free trial**: when you do not have a Lofty account, `start_free_trial` opens Lofty's sign-in page, where you can start a free 14-day trial.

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
