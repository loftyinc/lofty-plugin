# Lofty Plugin

The Lofty plugin connects an AI assistant to [Lofty](https://lofty.com): your CRM (leads, transactions, communication history) and your Lofty website.

It bundles the Lofty MCP server with skills for Smart Plans and the website:

<!-- skills:start -->
| Skill | What it does |
|---|---|
| `smart-plan-agent` | Find, create, change and delete the user's Smart Plans - automated sequences of emails, texts, tasks, waits and branches that run for each lead or each transaction. |
| `website-blog` | Write, publish and manage blog posts on the user's own Lofty website. |
| `website-builder` | Build a new Lofty website for the user from their public profile, or rebuild an existing one. |
| `website-editor` | Change the user's own Lofty website - edit the text, images and sections of a page, add or delete pages, create landing pages, change the header, footer, logo, menu, colours and fonts, add custom code - then publish. |
| `website-seo-checkup` | Check the SEO of the user's own Lofty website and fix page titles, meta descriptions, keywords, social sharing images, indexing, sitemap listing and schema, and the site's brand name, keywords and indexing rules, with their approval. |
<!-- skills:end -->

## What the Lofty tools can do

Many of the Lofty MCP server's tools only read your data. The tools below change data or act on your behalf.

**Send messages**
- `send_message`: sends an SMS or email to a lead.
- `bulk_lead_action`: queues a mass SMS, mass email, tag change or pipeline-stage change across up to 5,000 leads.
- `notify_agent`: sends a notification to a teammate.
- `apply_smart_plan`: puts a lead or a transaction into a Smart Plan, which starts its emails, texts and tasks. A plan for transactions can also change the transaction.
- `manage_smart_plans`: with Auto Apply on, a plan takes in matching leads or transactions by itself and sends its messages. Creating a plan that way asks for your confirmation first, and so does every change to a plan.
- `send_feedback`: sends your feedback to the Lofty product team, together with a record of the recent Lofty tool calls of the conversation (see "What a send carries").

**Publish**
- `manage_site_content`: edits website pages, menu, theme and site code in a draft, and publishes the draft to the live website. Creating, copying or deleting a landing page takes effect on the live website at once, without a publish step.
- `manage_site_blog`: saves, publishes and unpublishes blog posts.
- `manage_site`: builds or rebuilds the website from your profile.
- `manage_page_seo`: changes page titles, descriptions and keywords on the live website.
- `manage_feature_areas`: adds a neighborhood or city to the website and publishes its pages on the live website.

**Delete**
- `manage_leads`: moves leads to trash and deletes notes and manual logs.
- `manage_tasks`: deletes or cancels tasks, calendar events and showings.
- `manage_site_content`: deletes pages and discards drafts.
- `manage_site_blog`: deletes blog posts.
- `delete_saved_search`: deletes a lead's saved searches.
- `manage_smart_plans`: deletes Smart Plans, after you confirm.
- `manage_webhooks`: unsubscribes webhooks.

**Change access and configuration**
- `manage_team_config`: adds agents, deactivates and reactivates agents (deactivation frees their seat and signs them out), and changes offices, company details, routing rules and custom fields.
- `manage_sales_agent`: assigns leads to Lofty's AI sales agent or stops it working on them.
- `manage_webhooks`: subscribes webhooks, which send your Lofty events to a URL you choose.

**Other changes**
- `manage_leads`, `manage_transactions`, `create_saved_search`, `update_saved_search`, `pause_saved_searches`, `resume_saved_searches`, `generate_lead_insight`: create and update leads, transactions, saved searches and AI-generated lead insights.
- `manage_smart_plans`: creates and changes Smart Plans.

No tool takes payment. Upgrading a package or buying seats is done in Lofty, not in Claude.

## What a send carries

Each tool sends only what its own request needs. Nothing is read from your computer: no files, project folders, settings, keys or environment are sent.

- `send_message`, `bulk_lead_action`, `notify_agent`: the message text and its recipients.
- `manage_smart_plans`, `apply_smart_plan`: the plan's settings and steps, including the wording of its emails and texts, or the plan and the lead or transaction to put into it.
- `send_feedback`: your feedback in your own words and its category; if you gave them, what you expected, what happened and the tool it is about; your Lofty user id and team id; the name of the assistant app; anonymous ids of the conversation and the request; and a record of up to 20 Lofty tool calls made in the conversation in the last two hours. For each call that record holds the tool name, the time, the names of the arguments, the values of fixed-choice arguments (such as `kind` or `action`), the Lofty API operations it called with their status and timing, whether it succeeded, how many results it returned, and your language and country or region when the assistant app gives them. It does not hold the other argument values, the results or the conversation.
- `manage_site`: when you attach a logo image or give a link to one, that one image is copied to Lofty's image storage for the website. No other file is sent.
- `manage_webhooks`: a subscription makes Lofty send the account events you chose to the URL you gave.

## Lofty promotion in results

This plugin is made by Lofty, and some results include Lofty's own offers:

- **Website upgrade**: when your website is on the Full Website package, tools that change the website answer that the Hyperlocal Website package is needed and include a link to buy it in your Lofty account.
- **Website specialist**: when you would rather have a person finish your website, or are still not happy after several rounds of changes, the website skills offer once to book a free call with Lofty's website specialists; the link comes from `search_site_content`.
- **Free trial**: when you do not have a Lofty account, `start_free_trial` opens Lofty's sign-in page, where you can start a free 14-day trial.

## Getting started

Add Lofty from Claude's plugin directory, then sign in through the **Lofty** connector on claude.ai with your Lofty account; the plugin's tools use that sign-in. Building, editing and blogging on the website need the Hyperlocal Website package; a Full Website package can read its website.

Support: https://lofty.com/contact-us
