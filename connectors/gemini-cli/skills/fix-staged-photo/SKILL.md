---
name: fix-staged-photo
description: 'Fix or correct a photo QuickStage already staged, in plain words: "make the sofa smaller", "move the plant", "remove the rug", a QuickFix.'
---

<!-- Generated from QuickStage's private source. To suggest a change, open an issue or pull request describing the change instead of editing this file by hand. -->

## Notes for this app (read before the rest)

This guide is shared by every app that connects to QuickStage. It was written first for ChatGPT, so apply these differences here:

- **Sending a photo.** Follow the shared photo-input rule. When you send `image_url`, a signed link is fine; a web page, a link that needs a login, or a link that redirects will not work. If the person only has a file on their computer and this app cannot attach it, say that QuickStage needs a direct link here and stop. Do not upload the photo to another service on your own.
- **Showing styles and results.** If this app does not show the style gallery or a result card, give the named links the tools return.
- **Connected email.** Where the guide says the connected email may differ from the person's ChatGPT email, read that as their email in this app.
- **Tools that may be missing.** Use only the tools and fields this connection lists. If a step needs a tool or field that is not listed (for example `same_room_as_job_id`), that feature is not available here. Say so plainly and continue with what is available.
- **Links.** The support and privacy pages under quickstage.io/integrations/chatgpt describe ChatGPT and Codex. In this app, give https://www.quickstage.io/support and https://www.quickstage.io/privacy instead. The access information link the tools return is the same for every app.

Before anything else, read the shared QuickStage rules in `../_shared/RULES.md` (credits, purchases, honesty, photo input, links and recovery); they apply to every step below.

# Correct a staged photo (QuickFix)

## Correct a photo already staged with QuickStage

When `instructions` is advertised, before QuickFix approval on a photo with style notes or a non-default furnished choice (keep everything, clear personal clutter or named items to keep), explain that QuickFix starts again from the original photo and does not automatically reapply earlier style notes or furnished choices. It uses the standard light tidy-up instead, so boxes, bins, trash, tools and loose cords may be removed even if they chose “Keep everything”. Offer to include the notes and things they still want kept in their words. Keep the combined correction within 2,000 characters. If it would be longer, propose a shorter correction that preserves their priorities and get approval for that text.

The user can describe what looks wrong and what they want corrected in everyday language. For example: “The added sofa is too large; make it smaller and keep the style” or “Move the added plant away from the doorway.” They do not need to know tool names or job IDs. Use saved conversation context to identify the completed result and its job reference. Ask which staged photo they mean only when the reference is unclear; never invent an identifier. If the requested correction is unclear, ask a brief question about the desired furnishing change.

Use `quickfix_staging_job` for that completed photo only when it was previously staged through QuickStage in the connected chat app and is owned under the connected QuickStage email. QuickFix generates a new version from its saved original photo and selected style, guided by the correction, rather than editing the earlier result. Explain before approval that other furnishings or structural details may change. Never promise an object-only change or guaranteed structural preservation. Compare the new version with the original, and check `quickfix_balance`. Summarize the concrete correction and explain that it uses **one free QuickFix** and **zero staging credits** while free QuickFixes remain. After the user confirms that action, submit the original `source_job_id`, specific `issue`, a new stable `idempotency_key` for this correction, and `confirm_quickfix_use: true`. When no free QuickFix remains, a QuickStage email with a plan or bought credits can use **one staging credit** for the correction instead: if the tool returns `quickfix_credit_confirmation_required`, explain that nothing was charged, ask whether to use one staging credit for this correction, and only after the user explicitly approves, call again with the same `source_job_id`, `issue` and `idempotency_key` plus `confirm_staging_credit_use: true`. Never set it without that approval. A free trial includes one QuickFix in total and cannot use a staging credit for another; report that refusal plainly without offering purchases. Do not upload the photo again for that correction. If the photo was originally staged on the QuickStage website, explain that its correction needs to be requested on that website. Mention this only when relevant, using plain language about where the photo was staged.

For a different uploaded photo or a different style, follow the staging workflow above and obtain confirmation to use one staging credit. Explain the distinction between staging another photo and correcting a previous result; do not present a QuickFix restriction as a limit on all QuickStage staging.

Retrieve the replacement using `get_staging_job`. Its `allowance_kind` identifies whether a returned allowance debit or restoration refers to staging or QuickFix. A correction uses zero staging credits when a free QuickFix remains; `funded_by: staging_credit` marks a correction paid with one staging credit, and a failed one returns that credit. The tool may reject a superseded, incomplete or unavailable source; report its actual response without starting a new staging job.
