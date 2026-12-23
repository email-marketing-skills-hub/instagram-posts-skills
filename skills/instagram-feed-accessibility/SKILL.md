---
name: instagram-feed-accessibility
description: "Review static Instagram images and carousels for visual accessibility, faithful alt text, readable typography, contrast, caption support and mobile cropping."
---

# Accessibility and alt text

## Workflow

1. Inspect the actual image(s) if supplied; if not, state that alt text is a draft from the storyboard, not verified visual description. Identify the essential meaning of each slide and any words or chart data important to understanding it.
2. Write concise, specific alt text in natural language. Include meaningful visual content and essential on-image wording; avoid stuffing keywords, irrelevant decoration, guessed identities or describing sensitive traits. Distinguish chart trend from unsupported inference.
3. Check whether essential information is communicated solely by color, tiny text, image placement or emoji. Propose text labels, readable contrast, larger type and an alternate caption summary. Check content at phone-thumbnail size and plausible crop.
4. For carousels, review correct slide order and provide per-image text, including needed context. If the actual upload surface cannot attach individual alt text, flag that limitation and provide a concise accessible caption fallback, not a false claim of compliance.
5. Verify file format and placement against the actual publishing path. Meta documents image alt-text support in its publishing guide, but product/API support varies. Do not upload, publish or edit the live post.

## Deliverable

Return a per-image accessibility checklist, observed versus assumed issues, concise alt text drafts, essential caption summary, visual revisions, and a final human preview requirement.

## Worked fictional example

Fictional slide shows a weekly pad with three numbered priority boxes, and headline “Pick three priorities.” Alt text: “Weekly pad with three numbered blank priority boxes under the heading Pick three priorities.” If the box labels differ from the final artwork, update the text after inspecting the real export. Do not infer the customer’s mood or disability.

## Data and action boundaries

Use only user-provided or authorized evidence needed for this task; prefer fictional examples or sanitized summaries. Do not request passwords, tokens, personal customer data, scrape Instagram, or infer private account access. The host may process prompts/files according to its own policy; optional authorized tools may send data to their destination under that provider's terms. Explain such data transfer before using a connector; do not claim offline processing or a particular Automations.app connection is available. Produce drafts/review notes only: never post, schedule, send messages, tag accounts, or upload media through this skill.

Check current [Meta Instagram content publishing documentation](https://developers.facebook.com/documentation/instagram-platform/content-publishing) and the chosen surface when a technical constraint matters. It describes platform capability, not permission to publish or proof that a host implements it.
