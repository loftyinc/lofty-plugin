---
name: website-seo-checkup
description: Check the SEO of the user's own Lofty website and fix page titles, meta descriptions and keywords with their approval. Use when the user asks to audit, check or review their Lofty website's SEO, find what hurts their search ranking, or improve page titles and descriptions.
---

Use this skill when the user wants an SEO check-up of their own Lofty website, or wants to change a page's SEO title, meta description or keywords. The user's own instructions take priority over this guide.

## Inputs

- No input is required: every tool works on the user's primary website.
- If the user has several websites and names one, take its `siteId` from `search_site_build` and pass it as `site_id` on every call about it: `search_site_audit`, `search_site_analytics` and `manage_page_seo`. A page id belongs to one website: a change sent without the `site_id` the page was read with goes to the primary website and finds no such page.

## Steps

If the user only asks to change the SEO of specific pages, skip the check-up: call `search_site_audit` with `kind=pages` to find the pages and their raw values, then go straight to **Fixing page SEO**. A landing page is not in that list: find it with `kind=landing_pages` (`keyword` for part of its name or address) and read its SEO with `kind=page_detail`.

For a check-up:

1. Call `search_site_audit` with `kind=overview`. Note the domain, page count and status. If the site is not active, tell the user and stop.
2. Call `search_site_audit` with `kind=seo_settings` for the site-level brand name and keywords.
3. Call `search_site_audit` with `kind=pages` and `size=50`. If more pages exist, call again with `page=2`. Keep each page's `pageId`, `name`, `title`, `description`, `rawTitle`, `rawDescription`, `rawKeywords`, `h1Count` and `fetchError`.
4. Call `search_site_audit` with `kind=technical_files`, then `kind=integrations`.
5. Call `search_site_analytics` with `kind=traffic_by_page_type` to see which pages get traffic, so the most visited pages are fixed first.
6. Write the report using `references/report-template.md`.
7. Offer to fix the top issues. Change nothing until the user agrees.

## Judging the findings

Read `references/seo-checks.md` for what counts as an issue and how to rank it. Report only what the tools returned. If a value is `null` or a page has a `fetchError`, say the check could not run for that page; do not guess.

## Fixing page SEO

0. Page titles, descriptions and keywords can be changed on both the Full Website and the Hyperlocal Website package: do not check the package or invite an upgrade before proposing them.
1. Propose new values for each page in a before/after table. Start from `rawTitle` / `rawDescription` / `rawKeywords`, not the rendered text, and keep template variables (a name between double curly braces, such as Company Name) exactly as they are.
2. When the user approves, call `manage_page_seo` with `action=update` and at most 10 pages, sending only the fields that change.
3. The first call returns `needsConfirmation` with a `confirm_token` and a summary. Show the summary. Call `manage_page_seo` again with the identical arguments plus `confirm_token` only after the user confirms.
4. Report each page's result in plain words: changed (with the new values), not found on this website (check you used the right `site_id`), not something SEO can be set on, or could not be changed right now. Do not show the result fields themselves.

## Pictures in your answer

Show only pictures that a tool returned from the user's own website. Do not add pictures, image cards or links from a web search, also not to illustrate a place or a neighborhood: they belong to other companies' websites, and the user takes them for their own.

## Errors

| Code | What to do (for you; the user hears plain words, never the code) |
| --- | --- |
| `403004` | This change is part of the Hyperlocal Website package. Call `search_site_content` with `kind=upgrade` and invite the user to upgrade: one upbeat line, two to four of the benefits in its `message` (hyperlocal content, SEO blog posts, AI lead-capture tools), and a Markdown link labelled *Upgrade to Hyperlocal Website* that opens `purchaseUrl`. Never call it an error or a rejection. Do not retry. |
| `403003` | Their account lacks the Edit Own Website permission; a team admin can grant it. |
| `403001` | Website tools are not available for this account. |
| `404001` | They have no primary website yet. |

Never quote prices or plan costs. Never claim a ranking change will happen; describe changes as improvements to SEO signals.
