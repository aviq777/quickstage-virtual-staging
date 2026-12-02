---
name: prepare-photo
description: Check a photo before staging, free: "is this photo good enough", "this photo is too dark", blurry, low-resolution or colour cast photos.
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

# Check a photo before staging

Use this when the person asks whether a photo is good enough to stage, or says it is too dark, too small, blurry or tinted.

## Check a photo (free)

Only when `check_photo` is listed, call it with the photo, using one photo input as the shared photo-input rule says. It is free, uses no credits and stores nothing. Report its issues in plain words: small (under about 1600 pixels on the long side), dark, flat (low contrast), blurry, or a colour cast, and pass on its advice for a better original, such as more light, the largest original they have, or a steadier retake. If `check_photo` says the check is not available right now, say so and continue with staging as usual. A check never blocks staging: the person can always stage the photo as it is.

QuickStage does not brighten, enhance or enlarge photos. If asked, say so plainly and suggest a better original.

If `stage_room` answers `prep_unavailable`, nothing was charged. Ask whether to stage the photo as is, and if yes, call `stage_room` again without `prep` and with a **new** `idempotency_key`.
