---
name: website-blog
description: Write, publish and manage blog posts on the user's own Lofty website. Use when the user asks to write a blog post or article for their website, publish or schedule a post, edit, take down or delete one, or see what is on their blog.
---

Use this skill when the user wants to work on the blog of their own Lofty website - the posts under `/blog/` that the CMS Blog page lists. The user's own instructions take priority over this guide.

## Inputs

- No input is required: the tools work on the user's primary website.
- If the user has several websites and names one, take its `siteId` from `search_site_build` and pass it as `site_id` on every call about that website. A post id belongs to one website.

## Writing a new post

0. The blog can be written on both the Full Website and the Hyperlocal Website package: do not check the package or invite an upgrade first. Blog posts never use one of the 10 monthly publishes a Full Website site has for its pages, so do not mention that limit here.
   - The one website a blog cannot be published on is a sub site or a website-only account with no website package. When the user asks to write **and publish** a post, do not let them write a whole post only to be told at the end it cannot be published here. If you already know from this conversation that the website cannot publish a blog (an earlier `403001` or `403004`), say so before writing. If you are not sure, check first with a quick `search_site_audit kind=overview`, which tells you the package - and when it cannot publish here, say so up front: offer to draft the post in the chat only, make clear it will not be saved to the website until they upgrade to the Hyperlocal Website package, and give the upgrade link (read `search_site_content kind=upgrade` for `purchaseUrl`). Only say Hyperlocal Website, not "Full Website or Hyperlocal", so the user is not left thinking Full Website would also do.
1. Ask, in one short message, what the post is about, who it is for (buyers, sellers, a neighborhood, investors) and any points, listings or local facts to include. If the user already said, do not ask again.
2. Propose a title and a short outline (4-6 headings). Wait for the user's go-ahead or changes.
3. Write the post: 600-1,200 words, plain and useful, in the agent's voice, local where it can be. Use HTML: `<h2>`/`<h3>` headings, `<p>` paragraphs, `<ul>`/`<ol>` lists, `<a>` links, `<strong>`/`<em>`. No scripts, forms or inline event handlers - they are removed. Do not invent statistics, prices or market numbers; use only what the user gave you or what Lofty's tools returned.
4. Save it as a draft: `manage_site_blog` with `action=save`, `title`, `content`, and when they fit a `seo_title` (under 60 characters), a `seo_description` (under 160 characters), `seo_keyword` and a `slug`. To file it under a category, read `search_site_blog kind=categories` and pass `category_ids`.
5. Tell the user the draft is saved and give them its `cmsEditUrl` to review it in the CMS. If the answer has a `note` (the address was taken), say which address the post got.
6. Publish only when the user says so: save again with `post_id` and `publish=now`, or `publish=schedule` with `publish_at` (ISO-8601 with the user's offset, e.g. `2026-12-20T09:00:00-08:00`). Do not ask "are you sure?" yourself first: when the user asks to publish, call the tool; its first answer is `needsConfirmation` with a summary - show it, and send the identical call with `confirm_token` only after the user confirms. That is the one confirmation. Then give them the post's live `url`.

## Changing, taking down or deleting a post

- Find the post with `search_site_blog kind=list` (`keyword` for words in the title), then read it with `kind=post`.
- To change it, call `manage_site_blog action=save` with its `post_id` and only the fields that change. Leave `publish` out to keep it as it is (a live post stays live with its date). Keep template variables (a name between double curly braces, such as Blog Title) in SEO fields as they are.
- To take it off the website, use `action=unpublish` (it goes back to draft); to remove it, `action=delete` (it goes to the CMS trash and frees its address). Both ask the user to confirm first. Never delete a post the user did not clearly ask to delete.

## Pictures in your answer

Show only pictures that a tool returned from the user's own website. Do not add pictures, image cards or links from a web search, also not to illustrate a place or a neighborhood: they belong to other companies' websites, and the user takes them for their own.

## When something cannot be done

The user never sees error codes, the tool's English error text, status values, post ids they did not ask for, field names, or raw tool output in a code block. Say in one or two plain sentences what happened and what they can do next, in the user's language.

**This website's blog cannot be written here** (an answer of `403004` - a sub site on the Full Website package - or `403001` - an account with no website package): writing and publishing blog posts is part of the Hyperlocal Website package, and both answers are handled the same way. This is an invitation, not an error. Never write "rejected", "refused", "failed" or "error" about it, never show the code, and never use words like "website-only user", "permission" or "not available". The answer's message may already say what the upgrade brings and carry the upgrade link; if it does not, read `search_site_content kind=upgrade` (with the same `site_id`). Answer in this shape:

1. One upbeat line: writing and publishing blog posts on this website is part of the Hyperlocal Website package.
2. Two to four benefits that fit, each in a few words - for example AI-written SEO blog posts published for them automatically, hyperlocal area pages and neighborhood content, 30+ AI lead-capture tools.
3. A Markdown link labelled *Upgrade to Hyperlocal Website* that opens that link. Without a link, give the next step the message names - the team admin or their Lofty account manager.
4. One line on where the post is: it exists only here in the chat, not in Lofty - once they upgrade you can save it to their website and publish it. Never say it is "ready to publish" or "saved".

Do not quote prices, and do not look up plans or prices on the web.

**Other things that go wrong:**

- A save that did not answer in time may still have created the post: list the posts before trying again, so the user does not get it twice.
- The post was not found: it may have been deleted or be on another website; list the posts and ask which one they mean.
- The post changed meanwhile (for example its schedule just published it): read it again and redo the change.
- The website service did not answer: say it did not respond just now and offer to try again in a moment.
