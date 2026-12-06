# Perspective Suite

A hub-and-spoke portal of linkable pages, one per domain, that together show one person reading across adjacent fields. Each spoke is a discrete URL sent for a role-fit; the suite nav exposes the siblings so a single link lands on the primary and indicates breadth.

Built to `Perspective_Suite_Spec_v1_0.md` (not in this repo). Greenfield, single pass. Supersedes the two prior GitHub sites. Edited only in Claude Code on Patrick's Mac; see CLAUDE.md.

## Structure

```
index.html                Hub: through-line, featured pair, AI practice block, Insights panel
adoption-change.html      AI Adoption & Change   (Tier 1, first-person authoritative)
gtm-bizdev.html           GTM & BizDev           (Tier 1, first-person authoritative)
ai-practice.html          AI Practice: how Patrick works with AI (first person, own practice)

Insights (nav dropdown and hub side panel)
data-analytics.html       Data & Analytics       (Tier 2, practitioner-with-perspective)
ai-factory.html           AI Factory Stack       (Tier 3, observer/translator)
enterprise-ai-stack.html  Enterprise AI Stack
ai-retail.html            AI in Retail           (SightLineVisual)
cloud-computing.html      Cloud Computing        (SightLineVisual)
ai-at-work.html           AI at Work             (SightLineVisual)
ai-coding-tools.html      AI Coding Tools        (SightLineVisual)
jfio-framework.html       The JFIO (Just Figure It Out) Framework
trust-triangle.html       The Trust Triangle

Case pages (suite nav, linked from other pages, not from the hub)
icann.html                ICANN: strategy activation and governance, 2012 to 2018

Walkthroughs embedded in gtm-bizdev.html (own styles, no suite nav; opened in overlays by script)
experience.html           How I would build and run it: opened by the hero pipeline panel and "See how it works"
channel.html              AI intelligence systems in the channel: opened by "Open the walkthrough" in the channel section

assets/suite.css          Shared shell: tokens, type, top bar, hero, section, cards, routes, footer
assets/img/               Images
```

Register tiers are a construction decision only. They are never printed, labeled, or named on any page.

## Design system

Paper-and-forest. Barlow Condensed / Inter / IBM Plex Mono, green-and-umber over a paper ground. Light only. Small text uses gray; the lighter muted token is kept only for decorative lines.

The shared shell is **inlined into every page** so each spoke is fully self-contained and renders styled when opened on its own, with no external dependency. `assets/suite.css` is kept as the canonical master source: edit it there, then re-inline into the pages (replace each page's inlined shell block), or edit a page directly for a one-off. Page-specific diagram CSS lives in a second `<style>` block on each page.

## Landing-page hierarchy

The hub does not give every page equal weight. The two home-turf spokes (Adoption & Change, GTM & BizDev) are featured as the primary pair. AI Practice gets its own block beneath them. The adjacency reads and SightLineVisuals sit in a lighter "Insights" side panel.

The top-bar nav on every suite page reads: Adoption & Change, GTM & BizDev, AI Practice, an Insights dropdown, Hub (the hub itself omits the Hub link).

Green is the credible/practitioner accent; umber is the attention/current accent. On the Tier 2 and Tier 3 pages the split is visual: opinionated POV content in green, observer-register map content in neutrals, "where the industry missteps" callouts in umber.

## Through-line

AI's constraint moved from "can we build it" to "will the organization adopt it and can we prove it moved the business." Each spoke expresses that in its domain:

- Adoption & Change: the discipline itself, direct.
- GTM & BizDev: the discipline applied to revenue, direct.
- Data & Analytics: the lab-to-applied gap.
- AI Factory Stack: the infrastructure-to-applied gap, one layer down.

## Deploy

Static. Enable GitHub Pages on the default branch, root. No build step, no dependencies beyond the Google Fonts link in each page head.

## Cross-linking

Hub links every spoke. Every suite page's top-bar nav links the featured pair, AI Practice, every Insights page and the hub. Each spoke's "where to go" routes to one or two most-related siblings plus a conversation path. No dead ends.
