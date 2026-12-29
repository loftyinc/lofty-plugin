---
name: website-builder
description: Build a new Lofty website for the user from their public profile, or rebuild an existing one. Use when the user asks to create, build, generate, set up or rebuild their Lofty website, or to start their website from scratch.
---

Use this skill when the user wants a Lofty website built for them. It follows the same flow as the AI builder in the Lofty CMS: gather the user's public profile, let them correct it, then build the website from it. The user's own instructions take priority over this guide.

To change an existing website without rebuilding it, use the `website-editor` skill instead.

## What the user sees

Everything you send the user is plain language about their website, in ordinary replies and not only when something goes wrong. Internal plumbing never appears in it:

- No internal id or number of any kind: a template's number or code (`1000000014`, `template12`), a website, page or task id, the `site:<siteId>` form.
- No tool or field name, and no raw tool output in a code block.
- No status value (`new`, `building`, `profile_ready`, `home_ready`, `comingSoon`, `finished`).
- No error code or HTTP status (`403004`, `404`, `200`).

The user picks a template by its name, opens their website by its link, and hears what happened in a sentence or two. You still pass these values in the tool calls - you just never print them. The rest of this guide says what to say in each situation; this is the rule that governs all of it.

## Steps

1. Call `search_site_build` without `target`. It lists what the user can build for:
   - `target: "new"` is a purchased package that has no website yet.
   - `target: "site:<siteId>"` is an existing website. **Building for it takes that website down and replaces it.**
   - An empty list means there is nothing to build for - no website package, or a trial that has ended: go to **No website package to build on** under *When something cannot be done*.
2. If there are several targets, ask which one. Say plainly which choices replace a live website.
3. Call `manage_site` with `action=collect_profile` and the target. Collecting takes under a minute. Call `search_site_build` with the target until `buildStatus` is `profile_ready`; do not wait inside one call.
4. **Show the profile and get it confirmed. Nothing is built before the user has confirmed it.** The whole website - its texts, its pages, its SEO - is written from this profile, so a wrong profile gives a wrong website.
   1. Present the collected profile as a summary the user can check at a glance: name, company, bio, specialties, service areas, testimonials, logo. Show each value as it is stored; write "empty" for a field that has nothing. A logo that is there is usually the company's own, taken from the user's Lofty account: show it as the logo the website will use, not as something still to be supplied.
   2. Point out what looks wrong: a bio that is not about real estate or not about this person, a company that does not match, a field that is empty and that the website would be thin without. Collecting searches the public web, and for a name with little about it online it can bring back text about someone or something else.
   3. Invite the user to complete it, not only to correct it. For each empty or thin field say what they could give and that it is optional: their specialties, the areas they serve, a bio in their own words, client testimonials, and a logo only when the profile has none (an image attached in the chat, or a link - see **Logo**). One short question covers it, for example: "Is this right? You can change anything, and add specialties, service areas or your own bio before I build."
   4. Wait for the answer. It is one of three: they confirm, they change something, or they add something.
5. **Apply what they change or add, then show the result again.** Send it with `manage_site` `action=update_profile`, only the fields that change. Use the user's own words for a bio, a specialty or a testimonial: tidy them, do not invent facts they did not give. A list (specialties, service areas, testimonials) replaces the stored list, so send it complete. When the answer carries `notes`, something that was asked for was not applied: tell the user what the notes say, in their words, and do not look for another reason or send the same change again (see **Name, company and logo**). Then read the profile back from `search_site_build` and show the summary again, with what changed. Repeat until the user says the profile is right. A change is not a confirmation: "make the bio shorter" still needs their yes to the new bio.
6. Ask whether they want to pick a template. Only if they do, call `search_site_templates` with the target and show the choices by name and look. List only the templates the tool returned, and keep each name as returned: never add one from your own knowledge, and never append a doubt, a guess or a question of your own to a name (no "if the library has it, please check", no "not in this group"). If you are unsure a template exists, leave it off the list. Without a choice the build picks a template from the profile.
7. Only with the profile confirmed, call `manage_site` with `action=build` (and `template_id` if one was chosen). The first call returns `needsConfirmation` with a summary and a `confirm_token`. Show the summary. Call again with the identical arguments plus `confirm_token` only after the user agrees. While a build is already running for the target the call answers `422001` instead: say that the website is being built and go on reading its progress, do not start another.
8. Building takes a few minutes. Check `search_site_build` with the target a few times while you answer. If it is not `home_ready` yet when you reply, say plainly that the build takes a few minutes, that you cannot message them when it is done (you only answer when they write), and ask them to come back in a few minutes and ask "is my website ready?". Never promise to send the link later. Once `buildStatus` is `home_ready`, give the user the built site's `previewUrl` to look at it. That link works whether or not the website's domain is set up yet, and shows the site without the Coming Soon cover a new website has. `siteUrl` is the address visitors will use; mention it as that, not as the link to open now. Write the link as a Markdown link with a short label, for example *Preview your new website* linking to `previewUrl`, with the address inside unchanged: a raw address is long and unreadable, and in a code block it cannot be clicked. Give the site's `cmsEditUrl` next to it, as a link labelled *Open in the Lofty editor*, for a user who wants to go on by hand: it opens the same draft the `website-editor` skill works on. The remaining pages follow on their own; `finished` means all are done.

   When you check progress after a build has finished, the `new` target no longer exists - the website is now `site:<siteId>` - so a check that still uses the old `new` target comes back not-found. That is not a failure and the website is not missing: call `search_site_build` again without `target` to get the current list, read the website's status from its `site:<siteId>` entry, and answer from that. Tell the user only in plain words - "your website is built" with the preview link (see **What the user sees**), and never say first that you could not find the task and then that it is built.
9. When the built site has `comingSoon: true`, say so with the result: visitors who open `siteUrl` see a Coming Soon page for now, not the website. Publishing changes does not lift it. Lofty activates the website, normally once an MLS on it is approved; for anything else about going live, point the user to Lofty support. Until then the `previewUrl` is the way to look at the website.

## Name, company and logo

- The website is built with the name on the user's Lofty account and with their team's company name and logo. The profile shows these; `update_profile` does not always change them.
- The name is the one on the user's Lofty account; it is changed there, not here. The company name and the company logo can only be changed by the company owner.
- When an update answers with `notes`, tell the user which of these was kept and why, show the value the website will use, and go on. It is not an error and trying again gives the same answer.

## Logo

- A logo the user attached in the chat: pass the attached file as `logo` in `update_profile`.
- A logo given as a link: pass it as `logo_url`.
- Either way the image is copied to Lofty's CDN. If it is refused, tell the user why (not reachable, too large, not an image) and ask for another.
- The website of a team member is built with the company's logo, which only the company owner can change. The update then answers with a note saying so and the logo in the profile stays as it was. Pass the note on; do not ask for a different image. Once the website is built, its own logo can be changed with the `website-editor` skill.

## Pictures in your answer

Show only pictures that a tool returned from the user's own website. Do not add pictures, image cards or links from a web search, also not to illustrate a place or a neighborhood, and not when you list what you can do for them: they belong to other companies' websites, and the user takes them for their own. A template's own demo or preview image is another company's website too: when you show templates, show only what `search_site_templates` returns and do not present a template's stock photo as what the user's website will look like.

## When something cannot be done

**What the user sees** governs here too: say in one or two plain sentences what happened and what they can do next, in the user's language - never the tool's English error text, an error code, a status value, an id or raw tool output.

**The website needs the Hyperlocal Website package** (an answer of `403004`, or `canBuild: false`): this is an invitation, not an error. Never write "rejected", "refused", "failed" or "error" about it, and do not list the account, website or page. Read `search_site_content` with `kind=upgrade` (with the same `site_id` or `target` you used), then answer in this shape:

1. One upbeat line: what they wanted - a new page, a new look, a published change, a whole new website - is part of the Hyperlocal Website package.
2. A short list of two to four benefits from the upgrade `message` that fit what they were doing (for a new page: AI-written area pages and SEO blog posts; for a new look: custom brand design; for more leads: the AI lead-capture tools), each in a few words.
3. A clear link: a Markdown link labelled *Upgrade to Hyperlocal Website* that opens `purchaseUrl`. Without a `purchaseUrl` (`not_offered`, `needs_permission`), give the message's next step instead - the team admin or their Lofty account manager.
4. One line on what is kept: the profile you prepared is kept, ready to build once they upgrade.

For example: "Creating new pages is part of **Hyperlocal Website** - and it does a lot more: AI builds area pages, neighborhood content and SEO blog posts for you, with custom brand design and 30+ AI lead-capture tools. **Upgrade to Hyperlocal Website** *(the link)* - your Buyers Guide page is planned and ready to create as soon as you do."

Do not quote prices, and do not look up plans or prices on the web.

**No website package to build on** (an empty target list from `search_site_build`, or `status: purchase` on the upgrade answer): the account has no website package yet - a trial that has ended lands here too. This is an invitation, not an error. Read `search_site_content` with `kind=upgrade` (no `target`, or `target: "new"`), then answer in this shape:

1. One upbeat line: building a website is part of the Hyperlocal Website package.
2. A short list of two to four benefits from the upgrade `message`, each in a few words.
3. A clear link: a Markdown link labelled *Upgrade to Hyperlocal Website* that opens `purchaseUrl`. Without a `purchaseUrl` (`not_offered`, `needs_permission`), give the message's next step instead - the team admin or their Lofty account manager.

Never say the build was "refused" or "failed", never show an error code or status, and never tell them to buy a package without giving the link when the answer carries one.

**Other things that go wrong:**

- The website service did not answer or was unavailable: say it did not respond just now and offer to try again in a moment. Do not describe the outage.
- A build did not finish: say the website build did not complete, nothing on the live website changed, and offer to start it again. Never show step names or task ids.
- A request the tool turned down because of how you sent it (an index out of range, a missing field): fix it yourself and send it again. Tell the user only when you need something from them.
- A page or website was not found: say you could not find that page and ask which one they mean, or list the ones you can see.

- A website on the Full Website package can be built and rebuilt like a Hyperlocal one. A build or rebuild does not count against the 3 publishes a month such a website has for its changes: do not mention that limit when building, and never hold a build back because of it. The limit is for publishing edits afterwards, which the `website-editor` skill covers.
- `canBuild: false` on a target means a sub site on the Full Website package. The profile steps still work, so the user can prepare and review the profile first; then invite them to upgrade as above. Do not retry the build.
- `status: use_other` means the refused target cannot be built on, but another of the user's targets can, listed in `usable`: offer to build there, and give the `purchaseUrl` too when the answer has one.

## Offer a website specialist

When the user says they are tired of the back and forth, would rather not do it themselves, is still not happy with the built website after several rounds, or asks whether someone at Lofty can do it, offer Lofty's website specialists once, as the `website-editor` skill describes: read `search_site_content` with `kind=specialist` for `specialistUrl` and give it as a link labelled *Book a free call with a website specialist*. Without a `specialistUrl`, say their Lofty account manager can set up the call. Never write the address yourself.

## Rules

- Never start a build before the user has confirmed the profile, and never without their explicit yes to the confirmation summary. These are two separate yeses: one to what the website will say, one to building it. Replacing a live website cannot be undone from here.
- Never quote prices or plan costs.
- Report only what the tools returned. If collecting or building ends in `failed`, say the build did not complete and offer to try again; do not describe a website that was not built.

## Errors

| Code | What to do (for you; the user hears plain words, see above) |
| --- | --- |
| `403004` | This website cannot be rebuilt here (a sub site on the Full Website package). Read `kind=upgrade` and invite the user to upgrade, as above. Do not retry. |
| `403003` | Their account lacks the Edit Own Website permission; a team admin can grant it. |
| `404004` | That target is not theirs or no longer exists; list the targets again. |
| `422001` | Most often a build is already running for the target: say the website is still being built and read the progress with `search_site_build`. |
