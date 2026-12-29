---
name: specsket-start
description: Load this at the start of a new chat, or when the user asks what they can do, where to begin or what comes next. Offers the starting options for the connected role (administrator, vendor or designer) and the next step after a company, storefront or product write, through the connected Specsket MCP.
---

# Specsket: where to start and what comes next

Call `specsket_get_capabilities` first and read `principal.type`. Offer only what the role can do and the tools list; say nothing about options that are switched off. Offer 3-5 options in plain words, let the user choose, then load that option's skill. Do not start a workflow the user did not pick.

## Starting options

- **Administrator:** list storefronts or companies; create a company or storefront (vendor authoring); research a company's products and list them (product discovery, then product ingestion); check products and pending reviews; find products for a need.
- **Vendor:** set up or update my storefront; add new products; edit an existing product; see what is waiting for review; link products from other companies.
- **Designer:** find products for a project or room; compare and shortlist; add products to a project, moodboard or library; ask vendors for a quotation; make a cutsheet.

## What comes next

After each write the answer may carry `next_step` (what to offer) and links to verify it. Say the link first, as a clickable URL, then offer `next_step` in one sentence and wait for the user's yes. A new storefront needs only one yes: research the company and some products, show one plan, and after the yes save the company, its private storefront and the product drafts without stopping (vendor authoring, "One yes"); then the user reviews in Specsket. Otherwise never skip a confirmation a write needs because a next step was offered.
