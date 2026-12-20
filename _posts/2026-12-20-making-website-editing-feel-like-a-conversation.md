---
layout: post
title: "Making Website Editing Feel Like a Conversation"
date: 2026-12-20 12:00:00 +0600
categories: [engineering, mira]
tags:
  - Mira Builder
  - Cloudflare
  - AI
  - website-builder
  - Oneiroi Systems
excerpt: "Mira Builder is a full studio for small teams: conversation-first edits, brand lock, catalogs and blogs, Insights, publish to the edge, and MCP for external assistants."
image: /assets/images/blog/mira-builder-conversation/og.png
---

A lot of small businesses still don't have websites. And it's not always because they don't want one.

For many business owners, getting a website built can be expensive. Even after it's ready, making a small update might mean contacting a developer, waiting for changes, or figuring out a system they aren't familiar with.

Something as simple as changing a price, updating business hours, or adding a new service shouldn't have to feel like a technical task.

That was one of the reasons we started working on **Mira Builder** at Oneiroi Systems.

We wanted creating and updating a website to feel less like managing software and more like having a conversation. You describe the change, you see it in the preview, you publish when you're ready. Behind that simplicity is a full studio, not just a chat box wired to a model.

## What is Mira Builder?

Mira Builder is an AI-powered website builder with a visual editor, a live preview, and natural-language edits. It is for owners and small teams who need a credible site and room to grow it without hiring for every tweak.

**Ways to start a project:**

- **Template or blank project** for a fresh site with the usual core pages.
- **Reference URL in chat** for an inspired rebuild: palette, type, and section shape from a site you like, rendered in Mira's system (not a pixel-perfect copy).
- **Site Clone** when you need a close visual copy: paste a URL, confirm whose site it is, and Mira captures pages into an editable project.
- **Figma** via a link or file import when design already lives in Figma.

Once you're in the studio, you can mix chat, click-to-edit on the preview, design mode, and brand controls. You're not limited to one generation: you can come back weeks later and keep changing the site as the business changes.

## The studio: what you can do without being a developer

### Chat and edit modes that match the size of the ask

- **Instant paths** for predictable work: colours, fonts, renames, exact quoted text, and many catalog or PDF-driven updates. These are meant to feel immediate and avoid burning an AI edit when the product already knows the answer.
- **Fast edits** for a section or paragraph the instant path cannot match.
- **Advanced mode** for reference-heavy rebuilds, new pages, or whole-site changes. Big asks are sized honestly: Builder does not silently spend your Advanced quota on work that needs a different mode.
- **Thinking levels** (Fast, Balanced, Deep) for when you use the AI editor, with checks before anything is saved.

You're charged for a **saved edit**, not per model call. If nothing valid is saved, you should not be charged for that run.

### Brand, motion, and one site chrome

From **Brand** in the studio:

- Colours and fonts, preset themes, and a **locked header and footer** synced on every save so pages do not drift into separate menus.
- **Motion levels** (for example subtle ambient motion or off entirely). Published sites use a shared motion kit; visitors who prefer reduced motion get a still experience.
- **Site plan**: goals, audience, pages, and facts you confirmed. The AI reads this before edits; assumptions go back to you to accept or reject.

### Design mode, layers, and the section library

- **Design mode** to work on layout and styles in the preview.
- **Layers** to move, duplicate, or remove blocks on built sites and on many imported projects.
- A **section library** of ready-made blocks (heroes, FAQs, forms, catalog sliders, and more) you can place without rewriting HTML from scratch each time.
- **Context menu shortcuts** on the preview: edit text on the page, send a selection to chat, run SEO assist, improve copy, or fix spelling on a page.

### Writing and SEO help (Assist)

- **Page SEO**: title and description tuned for search and link previews.
- **Improve all text** or **fix spelling** on a page, keeping your facts.
- A copy pass that rewrites wording across the site from one instruction while staying inside existing sections (safer on imports).

### Photos, uploads, and generated images

- Upload images and assets to the project.
- Search free stock photos and pull them into the site.
- Generate an image when you need a placeholder or hero art.
- Attach a PDF or product sheet for catalog-style pages where the product rules allow it.

### History and confidence

- **Undo and history snapshots** so experiments are reversible.
- **Verification checks** before writes land in storage, so broken output is not treated as a finished save.

## Page types owners actually need

Builder is not only a marketing homepage.

- **Blog**: posts with structure the product enforces (headings, FAQ-style details, meta fields, and structured data where the module applies).
- **Catalog**: product grids and catalog pages, including connections to catalog content you manage for this site.
- **Campaign**: offer and launch pages without rebuilding the whole site.
- **Forms**: contact and enquiry forms on the live site, stored for you in the project so leads are not lost in a one-off embed.

Feature pages are largely built in code with AI filling copy you approved, so a failed model call does not leave you with a broken empty page.

## Catalogs, blogs, and media in one workflow

Inside the studio, **Catalog** and **Blog** panels list pages tied to this project. You can add a catalog or blog page, open the editor, publish changes back to the site, or import product and post content into the project. Sliders and catalog sections on the site can use photos and listings you attach there instead of scattering uploads across drafts.

That workflow is what makes "describe your business and get a live site with a catalog and a blog" a Builder story, not a single homepage generator.

## Analytics built into Builder

After you publish, you do not need a separate toolbox just to see whether the site is working.

### Insights (first-party)

Open **Insights** in the studio. Mira records traffic on your live published site:

- Page views over 7, 30, or 90 days
- Where visitors came from (referrers and direct traffic)
- Countries and a basic device breakdown

Insights answers "are people landing on this site?" It reports what Builder measures on your pages, not revenue numbers the product cannot verify.

### Site analytics (third-party tags)

In **Site analytics**, you can save your GA4 measurement ID, Meta Pixel, and TikTok Pixel for this project, along with consent choices (for example banner behaviour for EU and UK visitors, everyone, or off where allowed). When configured, those tags are injected on your published site on its own address, with content security policy updates so scripts are allowed safely.

First-party Insights and pasted third-party IDs work together: you get day-to-day traffic inside Builder, and you can still feed the same site into the analytics tools you already use for ads and reporting.

## Build from the studio, or from Claude, ChatGPT, and Gemini

**Builder MCP** exposes the studio to external assistants at [make.oneiroisystems.com/mcp](https://make.oneiroisystems.com/mcp) with Google sign-in:

- List and create projects, read site rules and files, write files through the same save pipeline as the UI, manage blocks, use library tools, and publish.
- You can generate HTML in an assistant and land it in Builder without re-entering structure by hand.
- Long chat runs can be polled and resumed like in the studio.

## Save, preview, and publish your live site

Editing in Builder is separate from what visitors see. When you save, the project updates in storage and the studio preview refreshes. Nothing goes live until you choose **Publish**.

When you publish:

- The revision you selected is copied to the published location visitors hit.
- The Worker serves static HTML, CSS, and assets from storage. Visitors get a page that is already built; they are not waiting on AI to render it.
- You can point a **custom domain** at the live site through your workspace settings so the address matches your business.
- SEO pieces such as canonical URLs, sitemap, and robots are part of the published output. Motion on customer sites follows the level you set in Brand.

Updating your website does not redeploy Mira Builder itself. Oneiroi ships the studio through our own release process; your content updates are yours alone.

## What happens behind the scenes?

The Oneiroi marketing site and Builder studio use Astro and React on **Cloudflare Pages**. A Cloudflare Worker handles API traffic: projects, edits, publish, analytics recording, and serving published sites.

- **D1** holds workspaces, projects, and metadata.
- **R2** holds site files, assets, and published snapshots.

That split is why a published site stays fast and predictable while the studio can still run heavier edit work when you ask for it.

## What still needs work?

- **Imports** (URL inspire, clone, Figma): bot blocking, dynamic content, and edge cases. A clone or import may not match every pixel or asset on the original.
- Reference fetches on strict hosts can be incomplete; inspire is honest about what was not copied.
- **Analytics on every host**: third-party tags are designed for sites served on their own address; some publish modes gate when tags go live. Insights remains available for first-party counts where views are recorded.

## Beyond generating a website

An AI website builder succeeds when generation, editing, page types, brand lock, analytics, publish, and assistants (MCP) work together. AI made generation accessible; engineering makes it something a business can run month after month.

That's the bet behind Mira Builder: not a one-shot demo site, but a place to build a real catalog, blog, and forms, then keep changing it in plain language.

## Give Mira Builder a try

Open the studio and start a project:

[Try Mira Builder](https://oneiroisystems.com/make)

---

**About the author**

I'm Noshina Afrin Tanisha, a cloud and platform engineer at Oneiroi Systems. I enjoy learning about cloud platforms, web applications, and the engineering behind the products we build.