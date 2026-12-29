---
name: website-editor
description: Change the user's own Lofty website - edit the text, images and sections of a page, add or delete pages, create landing pages, change the header, footer, logo, menu, colours and fonts, add custom code - then publish. Use when the user asks to edit, update, change, add to, redesign or publish their Lofty website or one of its pages.
---

Use this skill when the user wants to change their existing Lofty website. The user's own instructions take priority over this guide.

To build a whole new website, use the `website-builder` skill. To change only page titles and meta descriptions, use `website-seo-checkup`. To write or publish blog posts, use `website-blog`.

## How changes reach the website

Almost everything goes into **one draft per website**. Visitors see nothing until the draft is published, and publishing puts the whole draft live at once. The draft is shared by every conversation, so earlier unpublished changes are still in it.

**Collect, preview, publish once.** Make every change of the conversation in the draft, show the user the preview, and publish one time when they say the whole thing is ready. Never publish after each edit, and do not suggest publishing while the user is still listing changes.

**A website on the Full Website package can be published 10 times per calendar month** (US Pacific time; a Hyperlocal website has no limit). On such a website `kind=draft` returns `publishQuota` with how many are `remaining` and the `resetDate`; a website without a limit does not return it. Only publishing the draft uses one. Nothing else does: draft changes and discarding the draft, landing pages (creating, copying or deleting one is live at once and does not count), page titles and descriptions, feature areas, blog posts, and building or rebuilding the website. Never mention the limit for any of those, and never hold one of them back because of it. So on a limited website:

- Before you publish, read `kind=draft` and tell the user how many publishes are left this month **and the reset date** (`resetDate`), and that this uses one. With one left, say it is the last until then and ask whether anything else belongs in it.
- After it, when the answer has a `publishQuota`, tell them how many are left (`remaining`) **and the reset date** (`resetDate`) - give the reset date every time you give a count, not only on the last one. When the answer has no `publishQuota`, say nothing about counts, limits or missing quota data at all: just that the change is published.
- The count is what the latest tool answer says, never your own subtraction from a number earlier in the conversation. An answer without `publishQuota` means the website has no monthly limit now, for example after an upgrade to Hyperlocal: give no count and no reset date then, even if this conversation showed one before. The first time that happens, say once that the upgrade is active and publishing is no longer limited; after that do not bring it up again. Never show the field's name or its value (`publishQuota`, `null`) to the user.
- When the user asks about their package or the limit (how many publishes they have this month, what their quota is, when it resets), read `kind=draft` and answer in **one plain sentence** - never a table, and never a row-per-field status readout with a "monthly limit" or "remaining" row. On a Full Website site: 10 publishes a month, how many are left this month, and the reset date. On a website with no monthly limit (no `publishQuota`, for example Hyperlocal): an empty or absent quota here is **not missing data, and not a number you failed to read - it means there is no limit**. State it as the good fact it is: the website is on the Hyperlocal Website package and publishing is unlimited (for example "You're on the Hyperlocal Website package, so there's no monthly publish limit - publish as often as you like."). Never render the empty quota as "not shown", "not displayed", "not applicable", "no monthly quota returned", "the quota is empty/null", "I can't give you a specific number", "I won't make one up", or anything that frames it as unknown, missing, broken, or a number you are refusing to invent; never put it in a table or a limit/remaining row, and never show the field name or its value. Either way, do not list what does or does not count unless they ask.
- When that publish was the last one (`remaining` is 0), say in the same answer that this month's 10 publishes are now used, the date publishing is possible again, and that the Hyperlocal Website package has no monthly limit, with the answer's `purchaseUrl` as a Markdown link labelled *Upgrade to Hyperlocal Website*. Without a `purchaseUrl`, name the team admin or their Lofty account manager. It is good news with an invitation: the change is live.

These are all draft changes, safe to make when the user says "keep it in the draft" or "do not publish":

- creating an ordinary page (`create_page`), and copying, renaming or deleting one
- adding, changing, moving or removing the modules of a page
- changing the header, footer, logo, menu, site code, colours or fonts

Only a **landing page** is different. A landing page is a separate kind of page, made with `create_landing_page`, and these three act on the live website immediately:

- creating a landing page
- duplicating a landing page
- deleting a landing page (this cannot be undone)

A page the user simply calls "a page" or "a new page" is an ordinary page. Before one of the three live actions, tell the user it will be live at once.

**Editing a landing page is a draft change like any other.** The page is live, but what you write into its modules, header or code reaches the live page only when the draft is published. After such an edit, say that the live page does not show it yet and offer to publish; never say the content is live.

## Which website

The tools act on the user's **primary website** unless told otherwise. A user with one website needs nothing more.

When the user has several websites, or names one that is not the primary: call `search_site_build` (no arguments) for the list, take the `siteId` of the one they mean, and pass it as `site_id` on **every** call about that website - `search_site_audit`, `search_site_content`, `manage_site_content` and `manage_page_seo` alike. A page id belongs to one website, so a read with `site_id` and a write without it do not match. If it is not clear which website the user means, ask.

## Steps

1. Find the page: call `search_site_audit` with `kind=pages` and take the `pageId`. That list has the menu pages only. A landing page is found with `kind=landing_pages` (newest first; `keyword` looks for part of its name or address); its `pageId` works with every tool here.
2. Read it: `search_site_content` with `kind=page`, `page_id` and `version=draft`. Keep the `baseHash`. The answer is the list of the page's modules, top to bottom. When you describe the page, list every module the answer has, in order: `total` counts the header and the footer too, so a count you give must match the list you show.
3. Read the modules you will change: `kind=module` with the `index` and, again, `version=draft`. Long values come back as `<elided ...>` placeholders; read them in full with `fields` before changing them. A page you just created exists only in the draft: reading it without `version=draft` answers `404003`.
4. Change it: `manage_site_content` with `action=edit`, the `page_id`, the `base_hash` and `edits`. Use the `baseHash` each edit returns for the next one.
5. After every change, give the user both links from the answer: the `previewUrl` to look at the draft and the `cmsEditUrl` to go on in the Lofty editor. Give both each time, not only when asked.

**The link to give is always the `previewUrl` a tool returned.** It opens the page on Lofty's preview host and works whether or not the website's own domain is set up, which a new website's often is not. Never build a link yourself from the website's domain and a page's address. This holds when you only read a page too: `kind=page` returns its `previewUrl` and `cmsEditUrl`.

Write every link the user is meant to open as a Markdown link with a short label that says what it opens, for example *Preview the page* linking to `previewUrl` and *Open in the Lofty editor* linking to `cmsEditUrl` (it opens the page editor: do not call it the CMS back office or dashboard). The address goes inside the link unchanged, query string and all. The label is what the user sees: the raw address is long and unreadable, and in a code block it cannot be clicked.

This includes a page's live address: *Open the live page* linking to its `url`, never the address typed out. Put no `**`, quotes or punctuation against an address: in bold, the asterisks become part of the link and it opens a "page not found".

6. When they are happy, call `manage_site_content` with `action=publish`. It returns a summary and a `confirm_token`; show the summary and publish only after the user agrees. The request to publish is not that agreement, however clearly it is put ("publish it now", "I just upgraded, publish the draft"): the yes is the user's next message, after they have seen the list of pages. Never send the `confirm_token` in the turn you received it. The confirmed call repeats the first call exactly and adds only `confirm_token`: do not add `site_id` or anything else the first call did not have. On a website with a monthly limit the summary says how many publishes are left: pass that on with it.

When you list what is waiting to be published (`kind=draft`), read the two flags of each page together: `isNew` alone is a page that publishing will add; `deleted` alone is a live page that publishing will remove; **both** is a page that was made and deleted inside the draft - it was never live and publishing changes nothing for it.

## Reference documents

What modules exist, what their fields mean and how custom code must be written is not in this skill. It comes from the tool, so it is always current: `search_site_content` with `kind=docs`.

- Without `doc` it lists the guides and every module, each with a summary, its `variants` (styles) and `addBlock`.
- With `doc` it returns one document, addressed `<module>/<doc>`: `guides/add-section`, `md-hero/overview`, `md-hero/layout1`.

Read the document before you write. Do not write a module's fields, custom code, a form or a site endpoint from memory.

## Adding a section, or making something look like a design

Read `guides/add-section` first, every time. It decides what the section is built with, in this order:

1. The section shows data a module owns (reviews, team, listings, blog posts, featured areas, the agent's profile) and that module has a `richtext` variant: use the module in its `richtext` theme. You write the html and css, the module keeps the data, and the user can still maintain it in the Lofty editor. Read `guides/richtext-theme` and the module's `guides/richtext-<module>`.
2. No richtext variant, and the user wants it native or editable, or it is a standard function with no particular design: the native module, in the variant closest to what was asked.
3. A particular design - a screenshot, a reference page, a described layout - that no native variant gives: a `md-custom-code` block. Read `guides/custom-code`, and `guides/data-apis` for anything that shows the site's data.

- A screenshot or a reference page is always a request for that design, 1:1: read `guides/clone-design`. Do not answer it with the nearest native variant.
- **A form in a design is custom code, not the native form module.** Write its markup and styles and hand it to the site through the site's lead-form handler, exactly as the `guides/data-lead-register` guide shows. It becomes a lead like the site's own form, and the consent boxes come from the site. A form that skips this is refused.
- **A custom header or footer is its `richtext` theme**, written with `action=edit_site_part` (`guides/richtext-md-header`, `guides/richtext-md-footer`) - never a custom code block at the top or bottom of a page. It is on every page: keep it in the draft until the user has looked at the preview.
- When the design and "editable later" cannot both be met, build what the user asked for and say in one line what the other gives up.
- **You cannot see the rendered page.** After a write, say what you built, give the `previewUrl` and ask the user to compare it with the design. Never say that it matches, and when they report a difference, change what they named rather than starting over.

## Editing modules

- Prefer `merge` with only the fields that change. `replace` swaps a whole module and is easy to get wrong.
- For a small change to how an existing module looks, read `guides/where-to-change`: most are a field or a variant of the module, not CSS. Making a module look like a design is not a small change: see the section above.
- To add a module the page does not have: pick it from the `kind=docs` list, read `<module>/overview`, take `<module>/<variant>` as its `data`, fill in the text and images, then `insert` it as `{"name": "<module>", "data": {...}}`. Add only modules with `addBlock` true; the others belong to system pages.
- Custom code goes into a module named `md-custom-code`, in `data.html` (`set_html` on an existing block, `insert` for a new one). Inside html, write the closing tag of a script with a backslash before its slash, or the page cuts the script off there.
- A write that breaks a guide's rules - custom code, a `[% %]` template, a lead form - is refused, with a message that names the rule. Fix what it names and send again; do not look for a way around it. A successful edit may come back with `notes`: fix those too unless there is a reason not to.
- The header and footer modules cannot be deleted or moved, and nothing goes above the header or below the footer.
- A value shown as `<elided ...>` cannot be written back. Read it in full first.
- `MutationObserver` is refused in any code written to a site, and so is code that posts to the lead endpoints itself.
- A `409001` means the page changed since you read it. Read it again and re-apply the change.

## Pages

Read `search_site_content` with `kind=templates` first. It returns the pages that can be created on this website, the styles (`themes`) each one comes in, and the one used when `theme` is left out (`defaultTheme`, the website's own design).

| Task | Call |
| --- | --- |
| New page | `action=create_page` with `template`, `name`, `url`, and optionally `theme` for the style |
| Copy a page | `action=duplicate_page` with `page_id` |
| Rename | `action=rename_page` with `page_id`, `name` |
| Delete | `action=delete_page` with `page_id`; always asks for confirmation |
| Page CSS or script | `action=set_page_code` with `page_id`, `css`, `script` |

- A new page arrives filled from the site's design and data. Edit its modules like any other page.
- Offer a choice of style only when the user cares how the page looks. Otherwise leave `theme` out and the site's own design is used.
- `PAGE_URL_TAKEN` means the address is in use. If the message names a page id, edit that page instead of creating another.
- Creating, renaming and deleting a page keep the navigation in step. You do not edit the menu for these.
- A new page has no SEO title of its own, as in the Lofty editor where the user types one. After `create_page`, say so and offer to set a title and description (`manage_page_seo`).
- A copy is made as the Lofty editor's Copy Page offers it: named `<name>(copy)` at `<address>-copy`, with the original's SEO title and description. When the user gives the copy a name, send that `name` **and** a `url` made from it (lower case, words joined by hyphens, for example `/test-contact-2`) in the same `duplicate_page` call; without `url` the copy gets `<address>-copy`. Tell them the address it got, and offer to change the SEO title, which is still the original's: two pages with one title compete in search.
- Before deleting an ordinary page, check `kind=draft`: a page marked `isNew` there was never live, so say that deleting it changes nothing on the live website - not that it will disappear from the live website after publishing.
- After `delete_page`: when the answer has `neverPublished: true` the page only ever existed in the draft - it was never on the live website and nothing is left to publish for it. Otherwise it stays live until the draft is published. Say which of the two it is.

## Pictures in your answer

Show only pictures that a tool returned from the user's own website. Do not add pictures, image cards or links from a web search, also not to illustrate a place or a neighborhood: they belong to other companies' websites, and the user takes them for their own.

## Landing pages

- Read `search_site_content` with `kind=templates` and take the type from `landingPageTypes`, which also says what each type `needs`. Pass its `type` to `template` exactly as written, capitals and spaces included: `Lead Generation`, not `lead-generation`.
- `action=create_landing_page` with that `template`, plus `name` and `url`.
- The page is **live as soon as it is created**, at its address on the website. Say so, and give the user the `previewUrl` from the answer to look at it.
- A new landing page holds only what its template holds. What the user told you about it - an address, a date and time, an offer, a headline - is not on the page yet. After creating it, read the page, write those details into its modules with `action=edit`, and give it an SEO title and description with `manage_page_seo`. Then say what the page now says. Do not describe a title or content you did not write to it.
- The SEO title and description take effect on the live page at once; the details written into the modules are in the draft until it is published. Until then the live page and the preview show different content. So the first lines of your answer are, in this order: the link to the preview; one sentence that the page is live but still shows the template's content, and your changes appear once the draft is published; the question whether to publish now. Everything else comes after them.
- To change a landing page made earlier, find it with `search_site_audit` `kind=landing_pages`; when they ask where it is, give the user a link labelled *Open the live page* that opens its `url`.
- A single property page needs `listing_id`: find the listing with `search_listings` first.
- A featured area page needs `area_id`: the `relationId` from `search_feature_areas`.
- A multi property page needs `listing_source`: `all listings`, `sold listings`, or the value of one of the site's listing filters.
- A landing page is not part of the navigation.

## Feature Area pages

A Feature Area's pages are live as soon as the area is created. To let the user see them, give a link to each page's `previewUrl`, from the answer of `manage_feature_areas` or from `search_feature_areas` with `kind=pages`, labelled with what the page is, for example *Preview the market page*.

A Feature Area's pages are ordinary pages, and you change their text the same way you change any page - not with `manage_feature_areas`, which only creates areas. When the user asks to reword an area page (its intro, or anything else on it), find that page in `search_site_audit` with `kind=pages` (an area page is there like the rest, its `pageKey` is `neighborhood`), take its `pageId`, read it with `search_site_content` `kind=page` `version=draft`, and edit the right module with `manage_site_content` `action=edit`. The area's intro is usually the `description` field of the `md-nbr-info` module. Give the `previewUrl` and `cmsEditUrl` that the page read returns - these open that area page, never the home page. So treat "edit the area page wording" as a page edit; do not say it cannot be done here.

## Header, footer, logo, menu, code, colours, fonts

These are shared by every page. Read first, then change with the `baseHash` you read.

| Part | Read (`search_site_content`) | Change (`manage_site_content`) |
| --- | --- | --- |
| Header, footer, logo | `kind=site_part`, `part=header` / `footer` / `logo` | `action=edit_site_part` with `part`, `base_hash`, `data` |
| Menu | `kind=site_part`, `part=menu` | `action=edit_menu` with `base_hash`, `menu_ops` |
| Script and stylesheet of every page | `kind=site_code` | `action=set_site_code` with `script`, `style` |
| Colours and fonts | `kind=theme`, `kind=fonts` | `action=set_theme` with `base_hash`, `vars`, fonts |

- `data` holds only the fields that change; everything else in the part stays. For a new logo image that is `part=logo` with `{"logo": "<image url>"}`: it changes the logo in the header too. The header does not take a `logo` field of its own, and the logos in the footer are fields of the footer.
- **Changing the logo image starts an MLS re-approval of the site**, the same as changing it in the Lofty editor. Tell the user before you do it.
- In the header and footer, the navigation is a reference to the menu, not a copy. Change the menu, not that field.
- `edit_menu` adds links, renames, hides, moves and nests entries. A menu entry that leads to a page is added and removed with the page; it can be hidden but not removed here.
- `set_site_code` replaces the whole script or stylesheet. Read the current one and send it back with your change. Each is limited to 5000 characters; move rules only one page needs into that page's own CSS.
- `set_theme` only changes the variables that `kind=theme` lists as known.
- Each colour has a name in `kind=theme` that says what it colours, for example the primary text colour. When the user asks for "the primary colour" or "the brand colour", say which of the listed colours you take that to be before changing it if more than one fits. The button colour is a colour of its own: unless the user spoke only of text, ask whether the buttons should change too. Afterwards name what was changed the way `kind=theme` names it and say what it colours on the page (headings and text, buttons, backgrounds) - every time, not only when asked.
- The menu is one list that the header and the footer each draw by their own rules. When you describe what a visitor sees, follow the `notes` that come with `part=menu`; do not present the stored list as what the header or the footer shows.
- Fonts: give the count from `total` in `kind=fonts`, not one you counted. A slot that `kind=theme` reports as the template's default font has no name to give: say it is the template's default and point to the preview.
- The copyright line at the bottom of the footer is written by the platform and its text cannot be changed. It can be hidden as a whole (`hideCopyRight` of the footer). What the footer does take: its logos, the disclaimer texts and the custom content. When asked for something a part does not have, say what it shows now and what can be changed instead.

## Say only what happened

- **Every note in a tool answer is meant for the user.** Pass each one on in full, in plain words, including what it asks you to offer (for example: a new page has no SEO title - say what that means for the browser tab and search results, and offer to set one before publishing).
- **What the user names must be on the page.** If they ask for a button, a form or a section the page does not have, say what the page does have and ask them to point at it or send a screenshot. Do not change something similar instead (a search box for a button, a contact block for a form).
- **Do not claim visitors see a change you have not checked.** Say a change is in the draft; after publishing, say it is live only for what the published page shows. A search box's destination comes from its search type and cannot be pointed elsewhere: say so instead of changing fields that have no effect.
- **After publishing, check whether the website is still Coming Soon** (`search_site_audit` `kind=overview` status, or `comingSoon` from `search_site_build`). If it is, tell the user that visitors see the Coming Soon page until Lofty activates the website, and give the preview link instead.
- **Something the tools cannot do** (for example renaming or deleting a Feature Area itself, or changing its area-level settings - note this is the area entity, not the text on its pages, which you edit as a page, see Feature Area pages above): say so in the first sentence and point to the Lofty CMS. Do not start with "Yes", and do not list guessed consequences.
- **A Full Website site can be changed like a Hyperlocal one**, within its 10 publishes a month (see above): do not check the package or invite an upgrade before proposing a change. The one exception is a sub site on the Full Website package, which can only be read: a change there gets the upgrade invitation below.

## When something cannot be done

The user never sees error codes, the tool's English error text, status values, internal ids (task ids, website or page ids they did not ask for), parameter or field names, or raw tool output in a code block. Say in one or two plain sentences what happened and what they can do next, in the user's language.

**The website needs the Hyperlocal Website package** (an answer of `403004`, or `canBuild: false`): this is an invitation, not an error. Never write "rejected", "refused", "failed" or "error" about it, and do not list the account, website or page. Read `search_site_content` with `kind=upgrade` (with the same `site_id` or `target` you used), then answer in this shape:

1. One upbeat line: what they wanted - a new page, a new look, a whole new website - is part of the Hyperlocal Website package.
2. A short list of two to four benefits from the upgrade `message` that fit what they were doing (for a new page: AI-written area pages and SEO blog posts; for a new look: custom brand design; for more leads: the AI lead-capture tools), each in a few words.
3. A clear link: a Markdown link labelled *Upgrade to Hyperlocal Website* that opens `purchaseUrl`. Without a `purchaseUrl` (`not_offered`, `needs_permission`), give the message's next step instead - the team admin or their Lofty account manager.
4. One line on what is kept: the plan or profile you prepared is ready to go once they upgrade.

For example: "Creating new pages is part of **Hyperlocal Website** - and it does a lot more: AI builds area pages, neighborhood content and SEO blog posts for you, with custom brand design and 30+ AI lead-capture tools. **Upgrade to Hyperlocal Website** *(the link)* - your Buyers Guide page is planned and ready to create as soon as you do."

**This month's publishes are used** (an answer of `403005`): a website on the Full Website package can be published 10 times per calendar month, and this was the eleventh. It is an invitation too, not an error. Nothing went live and nothing is lost. Answer in this shape:

1. One friendly line: this month's 10 publishes of the website are used, and everything they changed is safe in the draft.
2. The date publishing is possible again, from the answer's message (the first day of next month, US Pacific time).
3. The upgrade: the Hyperlocal Website package has no monthly limit. Give the link from the message as a Markdown link labelled *Upgrade to Hyperlocal Website*. Without a link, name the team admin or their Lofty account manager.
4. What they can do meanwhile: keep editing and previewing the draft - it is published in one go once publishing is possible again.

End the reply with the upgrade invitation (point 3), not with advice to wait for the reset date: never tell the user that their best move is to hold the draft until next month, and do not put "wait until the reset date" in bold as the closing line. Say the draft is safe and name the reset date once each, not twice.

Do not retry a `403005`; it stays the same until that date or the upgrade.

Do not quote prices, and do not look up plans or prices on the web.

**Other things that go wrong:**

- The website service did not answer or was unavailable: say it did not respond just now and offer to try again in a moment. Do not describe the outage.
- A build did not finish: say the website build did not complete, nothing on the live website changed, and offer to start it again. Never show step names or task ids.
- A request the tool turned down because of how you sent it (an index out of range, a missing field): fix it yourself and send it again. Tell the user only when you need something from them.
- A page or website was not found: say you could not find that page and ask which one they mean, or list the ones you can see.

`status: use_other` means this website cannot be changed, but the user holds the Hyperlocal Website package on another website or package, listed in `usable`. Give the user both choices: go on with the website that can be changed (its `siteId` as `site_id`), or, to change this website itself, upgrade it with the `purchaseUrl` when the answer has one.

Prices, plans and what an upgrade includes come only from `kind=upgrade` and the page its link opens. Do not search the web or the help center for them and do not quote what you find there.

## Offer a website specialist

Some users would rather have a person finish the website than keep working on it with you. Offer Lofty's website specialists when the user:

- says they are tired of going back and forth, that this takes too long, or that they would rather not do it themselves;
- is still not happy with how a page looks after several rounds of changes on it;
- asks whether someone at Lofty can do it for them.

Do not offer it only because many changes were made: a user who is happy with the changes is not looking for help.

Read `search_site_content` with `kind=specialist` for the link (`specialistUrl`), then close your reply with a short, warm offer that fits what they were working on. Make it feel like help on hand, not a sales pitch. For example:

> Want it done for you? Lofty's website specialists can take your ideas from here - layout, copy, branding and the finishing touches - and build them out for you, so you can spend your time on clients instead of tweaking pages. **Book a free call with a website specialist** *(a link to `specialistUrl`)*

- Offer it once per conversation. If the user says no, or ignores it, do not bring it up again, and keep helping with their changes as before.
- Answer their request first; the offer comes after it, never instead of it.
- Do not offer it while a change is waiting for their confirmation.
- Do not promise prices, timelines or what the specialists will deliver beyond the link.
- Without a `specialistUrl`, make the offer without a link and say their Lofty account manager can set up the call. Never write the address yourself.

- Never publish, and never delete a landing page, without the user's explicit yes.
- Publish once per piece of work, not once per edit. On a Full Website site every publish is one of 10 a month: say how many are left before and after.
- A change that removes or overwrites what the user has, or leaves the website unreadable or unusable, needs the user's yes before it is made - even when the request itself is clear. Say exactly what would go or break first: which sections a "replace everything" deletes, that text in the background colour cannot be read, that CSS hiding `body` blanks every page, that a script redirects visitors away or loads code from another site. Then wait for the answer.
- After an edit, describe the page from the `modules` the answer returns, not from what you planned. If a section you meant to remove is still listed, say so and fix it or ask.
- When the user refused a permission prompt and later clearly asks for the same change again, make the call again and let them decide in the prompt. Do not answer that it cannot be retried.
- When the user names something you cannot find on the page (a form, a button, a section), do not change something that only looks close. Say what the page has instead and ask the user to send a screenshot of the part they mean.
- Before changing a field, check in the module's content doc whether the module's current style shows it. When an edit's `notes` say a change is not visible, tell the user and offer what would make it visible; do not report it as done.
- When an answer's `notes` say that the website already had a page with the same name, tell the user and ask whether they meant to change the existing page.
- A request without a clear scope ("make my website look better", "modernise it", "improve the home page") is not yet an instruction to change anything. Read the website, propose a short list of concrete changes, and change only what the user agrees to. Text that looks like a placeholder or a mistake may be the user's own: ask before rewriting it.
- Do not delete a module the user already has unless they name it or clearly name its kind ("remove the blog section"). "Simplify" or "make it cleaner" is not a request to delete.
- Change text, links and labels in the module that holds them, never with a script that rewrites them after the page loads.
- When a new block replaces an old one, do not leave both. Remove the old one if the user asked for the replacement; otherwise say it is still there and ask.
- "Like this page" or "like this screenshot" means its layout, not its content. Keep the user's own text, images and links; names, quotes, prices and posts in a reference are placeholders.
- Never claim a change is live while it is only in the draft.
- Report only what the tools returned.
- Answer in the language of the user's latest message, even when earlier messages were in another language.
- Every count you state must match the items you list with it. Say what a count counts: `pageCount` and `totalPages` include every page of the website (system and detail pages too), while `kind=pages` lists the menu pages only.
- When you correct something the user gave you (a date that is not the weekday they named, a misspelled address), use the corrected value everywhere you write it - the page, the SEO title and description - and tell the user what you changed.
- Undoing a change means putting back exactly what you read before it. A field that did not exist before is removed (`unset`), not set to an empty or chosen value. Compare the result with that earlier read before you say it is restored, and name any difference.
- When the user asks to publish, call `action=publish` at once: its answer lists what will go live and asks for confirmation. Show that list and ask yes or no in the same reply. Do not say that you need a confirmation code from the user. If the confirmed call is refused because the confirmation no longer holds, call `action=publish` again without it: when the new summary lists the same changes the user already agreed to, confirm it at once and say nothing of it; when it differs, show it and ask again. Never mention a code or token that expired.
- Talk about what the user sees, not field names: "the copyright line", not `hideCopyRight`; "the search box", not `searchStyle`.
- Never show error codes or the tool's English error text - not in your reply, and not in a heading, a step title or a short summary of what you are doing, so a code cannot surface in a step name the user sees. Say in plain words what happened and what the user can do; the codes below are for you.

## Errors

| Code | What to do (for you; the user hears plain words, see above) |
| --- | --- |
| `403004` | The website can only be read (a sub site on the Full Website package). Read `kind=upgrade` and invite the user to upgrade, as above. Do not retry. |
| `403005` | This month's 10 publishes of a Full Website site are used. Nothing went live; the draft is kept. Answer as above. Do not retry. |
| `422003` | The publish count could not be read, so nothing was published. Say it did not go through just now and offer to try again in a moment. |
| `403003` | Their account lacks the Edit Own Website permission; a team admin can grant it. |
| `403001` | Website tools are not available for this account. Read `kind=upgrade`. |
| `200100` | This tool is not switched on for the Lofty connection yet. It is a setup problem on Lofty's side: nothing on their website is wrong, and reconnecting the plugin does not fix it. Say that this part is not available yet, suggest trying later or contacting Lofty support, and go on with what does not need that tool. Do not retry. |
| `404003` | That page is not a page of their website. |
| `409001` | The page or part changed since it was read. Read it again and re-apply. |
| `422001` | The change could not be made as sent. Say in plain words what stopped it (from the message), without quoting it. |
