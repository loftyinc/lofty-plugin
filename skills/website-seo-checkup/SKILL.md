---
name: website-seo-checkup
description: Check the SEO of the user's own Lofty website and fix page titles, meta descriptions, keywords, social sharing images, indexing, sitemap listing and schema, and the site's brand name, keywords and indexing rules, with their approval. Use when the user asks to audit, check or review their Lofty website's SEO, find what hurts their search ranking, improve page titles and descriptions, change the brand name, site keywords or the image a page shows when shared, hide a page from search engines, add structured data (schema) to a page, change which listing pages are indexed, or regenerate the robots, sitemap or LLMs file.
---

Use this skill when the user wants an SEO check-up of their own Lofty website, or wants to change a page's SEO title, meta description, keywords, social sharing image, indexing, sitemap listing or schema, or the site's brand name, site keywords, indexing rules or technical files. The user's own instructions take priority over this guide.

## Inputs

- No input is required: every tool works on the user's primary website.
- If the user has several websites and names one, take its `siteId` from `search_site_build` and pass it as `site_id` on every call about it: `search_site_audit`, `search_site_analytics` and `manage_page_seo`. A page id belongs to one website: a change sent without the `site_id` the page was read with goes to the primary website and finds no such page.

## Steps

If the user only asks to change the SEO of specific pages, skip the check-up: call `search_site_audit` with `kind=pages` to find the pages and their raw values, then go straight to **Fixing page SEO**. A landing page is not in that list: find it with `kind=landing_pages` (`keyword` for part of its name or address) and read its SEO with `kind=page_detail`.

For a check-up:

1. Call `search_site_audit` with `kind=overview`. Note the domain, page count and status. If the site is not active, tell the user and stop.
2. Call `search_site_audit` with `kind=seo_settings` for the site-level brand name, keywords and indexing rules (`indexingRules`).
3. Call `search_site_audit` with `kind=pages` and `size=50`. If more pages exist, call again with `page=2`. Keep each page's `pageId`, `name`, `title`, `description`, `rawTitle`, `rawDescription`, `rawKeywords`, `h1Count` and `fetchError`.
4. Call `search_site_audit` with `kind=technical_files`, then `kind=integrations`.
5. Call `search_site_analytics` with `kind=traffic_by_page_type` to see which pages get traffic, so the most visited pages are fixed first.
6. Write the report using `references/report-template.md`.
7. Offer to fix the top issues. Change nothing until the user agrees.

## Judging the findings

Read `references/seo-checks.md` for what counts as an issue and how to rank it. Report only what the tools returned. If a value is `null` or a page has a `fetchError`, say the check could not run for that page; do not guess.

## Fixing page SEO

0. Page titles, descriptions, keywords and social sharing images can be changed on both the Full Website and the Hyperlocal Website package: do not check the package or invite an upgrade before proposing them. Changing them never counts against the monthly publishes of a Full Website site, so do not mention that limit here.
1. Propose new values for each page in a before/after table. Start from `rawTitle` / `rawDescription` / `rawKeywords`, not the rendered text, and keep template variables (a name between double curly braces, such as Company Name) exactly as they are.
2. When the user approves, call `manage_page_seo` with `action=update` and at most 10 pages, sending only the fields that change.
3. The first call returns `needsConfirmation` with a `confirm_token` and a summary. Show the summary. Call `manage_page_seo` again with the identical arguments plus `confirm_token` only after the user confirms.
4. Report each page's result in plain words: changed (with the new values), not found on this website (check you used the right `site_id`), not something SEO can be set on, or could not be changed right now. Do not show the result fields themselves.

The picture a page shows when it is shared on social networks is `social_image` of the same call: the web address (an `https` link) of an image the user gives you or one already on their website. Never use a picture from a web search or another company's website. An empty string goes back to the site logo. The tools do not read a page's current sharing image; the result of a change shows the one before and after.

## Indexing, sitemap and schema of a page

These go in the same `manage_page_seo` `action=update` call as the fields above, with the same confirmation, on both packages and never as a monthly publish.

- `indexable: false` asks search engines not to index the page and takes it out of the sitemap. Say plainly that the page will drop out of search results, and never propose it for a page that gets search traffic unless the user asked for it. `indexable: true` brings it back.
- `in_sitemap` lists the page in the sitemap or takes it out. A page that is not indexed cannot be listed.
- `schema` is the page's own structured data: one JSON-LD structured-data object with `@context` and `@type` (or `@graph`). Read the page with `kind=page_detail` first; its `schemaJson` is what the page has now, and the new object replaces the page's custom schema as a whole. Fill it only with facts the user or their website gave you (name, address, phone, hours): never invent reviews, ratings or prices. An empty object `{}` removes the custom schema and the page goes back to its default one.
- A page that answers not supported for these (a feature area page, for example) cannot have them set here; its title and description still can.

## Changing the brand name or site keywords

These are site-wide, and the same rules apply: both packages, never a monthly publish, live at once.

1. Read the current values with `search_site_audit` `kind=seo_settings`.
2. Show the user the values before and after. The brand name appears wherever a page uses the Brand Name variable, so say that one change reaches every such page. `site_keywords` replaces the whole saved list (at most 10): send the full list the user wants, not only the new ones.
3. When the user approves, call `manage_page_seo` with `action=update_site` and `brand_name` and/or `site_keywords`, then confirm as above.
4. Say what changed in plain words. If it reports the website has no brand name yet, ask the user for one and send it together with the keywords.

## Indexing rules of the website

These decide which pages of the whole website search engines may index, so a wrong value can take many pages out of search results at once.

1. Read the current rules with `search_site_audit` `kind=seo_settings` (`indexingRules`). A mode that is empty there has never been chosen by the user: leave it alone unless they ask for it.
2. Send only what the user asked to change with `manage_page_seo` `action=update_indexing`: `listing_pages_mode` (`ALL_LISTINGS`, or `FEATURED_AREA_ONLY` for only the listings inside the site's feature areas), `sold_listings_mode` (`INDEX` or `NO_INDEX`), or `custom_rules`. `custom_rules` replaces the whole saved list: send the full list the user wants.
3. Before they confirm, say in plain words which pages stop or start being indexed. `FEATURED_AREA_ONLY` on a website with no feature areas leaves no listing page indexed: check `featuredAreaCount` and warn them.
4. If a rule is refused, nothing was saved: tell the user which rule and why, and offer a corrected one.

## Regenerating the robots, sitemap or LLMs file

When `kind=technical_files` shows one of them missing or out of date, or the user asks, call `manage_page_seo` with `action=regenerate_file` and `file` (`robots_txt`, `sitemap_xml` or `llms_txt`), then confirm. The website writes the file again from its current settings; a sitemap is rebuilt in the background and can take a few minutes to show. A file the user uploaded themselves is replaced, so ask first. Writing their own file content is not possible here: that is done in the Lofty CMS.

## Pictures in your answer

Show only pictures that a tool returned from the user's own website. Do not add pictures, image cards or links from a web search, also not to illustrate a place or a neighborhood: they belong to other companies' websites, and the user takes them for their own.

## Errors

| Code | What to do (for you; the user hears plain words, never the code) |
| --- | --- |
| `403004` | This website can only be read (a sub site on the Full Website package); changing it is part of the Hyperlocal Website package. Call `search_site_content` with `kind=upgrade` and invite the user to upgrade: one upbeat line, two to four of the benefits in its `message` (hyperlocal content, SEO blog posts, AI lead-capture tools), and a Markdown link labelled *Upgrade to Hyperlocal Website* that opens `purchaseUrl`. Never call it an error or a rejection. Do not retry. |
| `403003` | Their account lacks the Edit Own Website permission; a team admin can grant it. |
| `403001` | This account has no website package, so the website cannot be checked or changed here; it is part of the Hyperlocal Website package. Treat it like `403004`, not as a dead end: call `search_site_content` with `kind=upgrade` and invite the user to upgrade - one upbeat line, two to four benefits from its `message`, and a Markdown link labelled *Upgrade to Hyperlocal Website* that opens `purchaseUrl`; without one, name the team admin or their Lofty account manager. Never show the code, never use words like "website-only user", "permission" or "not available", and do not ask the user to wait for access or to send their domain. |
| `404001` | They have no primary website yet. |

Never quote prices or plan costs. Never claim a ranking change will happen; describe changes as improvements to SEO signals.
