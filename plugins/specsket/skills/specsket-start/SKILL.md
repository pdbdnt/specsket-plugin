---
name: specsket-start
description: Load this at the start of a new chat, or when the user asks what they can do, where to begin or what comes next. Offers the starting options for the connected role (administrator, vendor or designer) and the next step after a company, storefront or product write, through the connected Specsket MCP.
---

# Specsket: where to start and what comes next

Call `specsket_get_capabilities` first. Its `start_guide` has the options for the connected role, what each word (storefront, draft, review, publish) means, and the path a page or product takes. Offer 3-5 options in plain words, only what the tools allow; say nothing about options that are switched off. Let the user choose, then load that option's skill. Do not start a workflow the user did not pick.

## What comes next

After each write the answer may carry `next_step` (what to offer) and links to verify it. Say the link first, as a clickable URL, then offer `next_step` in one sentence and wait for the user's yes. A new storefront needs only one yes: research the company and some products, show one plan, and after the yes save the company, its private storefront and the product drafts without stopping (vendor authoring, "One yes"); then the user reviews in Specsket. Otherwise never skip a confirmation a write needs because a next step was offered.
