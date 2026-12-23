---
name: instagram-feed-approval-handoff
description: "Validate an Instagram static-image or carousel posting package, including exact assets, captions, rights, accessibility, claim substantiation, account/format assumptions, and human approval before any publishing action."
---

# Feed post preflight and approval handoff

## Workflow

1. Inventory the exact final image files and carousel order, intended account label (no credentials), caption and CTA, disclosures, alt text and supported source claims. Identify the precise approved version rather than assuming latest file names are final.
2. Review mobile feed/grid crops, slide consistency, file compatibility, readable terms, image rights, customer consent, accessibility and real destination. Verify date, price, units, currency and geography against supplied authoritative evidence.
3. Separate creative readiness from technical publishing readiness. For API-related questions check the current Meta documentation and chosen login method/account eligibility. Do not infer approval from a successful draft or a different tool; exact upload constraints and permissions vary. Never request tokens or expose a private media URL.
4. Provide a draft-only handoff table: artifact, version, reviewer, status, blocker, required correction and verification method. Treat unknowns as unknown, not pass. Use a reproducible checklist and keep unsupported actions out of the handoff.
5. Require explicit approval of exact final assets and account before any separate publishing workflow. This skill never publishes, creates containers, schedules, tags people, opens accounts, sends DMs, or runs provider writes. If asked, explain that the host and authorized publishing tool require a separate reviewed workflow.

## Deliverable

Return a review status (ready for human review or blocked), exact draft package manifest, approval checklist, verified vs missing evidence, safe human next action, and a post-publication measurement plan only when requested. Do not claim published success.

## Worked fictional example

Fictional North Pier: slide 1 says “20% off”, but slide 4 says “$4 off one $20 item”. Confirm both describe the same eligible item and market. Verify final alt text for each actual slide and the code expiration timezone. Mark blocked if final link or rights are missing. Approval requires exact files, caption, destination and account; no upload occurs.

## Data and action boundaries

Use only user-provided or authorized evidence needed for this task; prefer fictional examples or sanitized summaries. Do not request passwords, tokens, personal customer data, scrape Instagram, or infer private account access. The host may process prompts/files according to its own policy; optional authorized tools may send data to their destination under that provider's terms. Explain such data transfer before using a connector; do not claim offline processing or a particular Automations.app connection is available. Produce drafts/review notes only: never post, schedule, send messages, tag accounts, or upload media through this skill.

Check current [Meta Instagram content publishing documentation](https://developers.facebook.com/documentation/instagram-platform/content-publishing) and the chosen surface when a technical constraint matters. It describes platform capability, not permission to publish or proof that a host implements it.
