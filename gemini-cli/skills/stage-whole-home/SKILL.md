---
name: stage-whole-home
description: 'A whole home or a batch of up to 10: "do my whole home", "every room", sample rooms approved first, then the rest in one look, ending with one ZIP download.'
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

# Stage a whole home

This skill only plans and orders the existing QuickStage tools (`get_account_status`, `list_staging_styles`, `check_photo` when listed, `stage_room`, `get_staging_job`, `quickfix_staging_job`). Every staged photo is a normal `stage_room` call with its own stable `idempotency_key`, and every credit is confirmed before it is used.

## 1. Ask how much to stage

When the request does not already say, ask once: **One photo**, **A batch** (up to 10 photos) or **The whole home** (every interior photo in one interior style; outside photos in Curb Appeal or Twilight). One photo follows the normal single-photo staging flow. A batch follows the normal batch flow: one style throughout or a style per room. The rest of this skill covers the whole home.

## 2. Collect the photos

Explain plainly that ChatGPT cannot open a folder on their computer. Ask them to open their listing folder, select all the photos and attach them to the chat. If the app limits how many photos one message can carry, they can attach them in rounds; say you will wait until they say all photos are in. Do not state an exact limit. If the photos are online, they can share direct image links instead, where `stage_room` accepts `image_url` (see the photo-input rule). Number every photo in the order received and keep that mapping for the whole conversation.

## 3. Sort the photos

Look at each attached photo and sort it:

- **Interior** photos, each with its room type from the catalog.
- **Exterior** photos (front, back, yard, street views).
- **Same-room angles**: photos that show one interior room from different spots. When `stage_room` advertises `same_room_as_job_id`, offer Multi-angle for them and follow the stage-room-set skill for its acknowledgment and approval. Otherwise say each angle may get different furniture.
- Photos that are not of the property (personal photos, screenshots, documents): say so and leave them out entirely. Never send them to any QuickStage tool, `check_photo` included, and keep them out of the credit plan.
- Property photos that may be too small, dark or blurry to stage well: say so, and use `check_photo` on them when it is listed, before any credit question.

Show the sorted list back in one compact message so the person can correct a room type or move a photo.

## 4. Choose the looks

For an exterior-only listing, skip the interior-style question. When interiors are present, call `list_staging_styles` and show the interior styles with their descriptions and example links. The whole home uses **one** interior style for every interior photo. If the catalog omits Auto Pick, ask the person to choose a named style for the samples unless they already chose one. Use that style for every interior. If the catalog lists Auto Pick (`auto`), you may recommend it in the plan: QuickStage picks the best-fit style from the first interior sample. It is only a recommendation; the person can decline it and choose any listed style. In a whole home, Auto Pick runs **once**: send `style: "auto"` only for the first interior sample with confirm_credit_use=false (with `style_group` whenever the style list you showed was filtered to American or international styles, whether the person chose the group or you picked it from the address, photo cues or language, and `stage_room` lists `style_group`). Show the returned style and reason before approval. Stage the first sample with the approved concrete style and confirm_credit_use=true. When the recommendation is accepted, use its approval_key as the first sample’s idempotency_key. For a different style, use the returned alternate_style_key as the new idempotency_key. For a standalone sample without an alternate key, request a fresh preview. Send the approved style, by name, for every other interior photo, samples and remainder alike, so the whole home matches. For a Multi-angle follower, the preview style is locked to the lead. To use a different style, stage the follower without Multi-angle matching.

For the exterior photos, offer **Curb Appeal** (natural daytime refresh) or **Twilight** (day-to-dusk look). Before the plan is approved, say plainly that both treatments can alter plantings, the lawn, the sky, lighting and small trim or fence details, and can even shift the shape of walkways, driveways, paving edges, windows and window grids, so each result must be checked against the original photo. QuickFix cannot correct an exterior result; it is for interior furnishings only. If the person has named CRMLS or any other destination that does not allow altered landscaping or property, warn them before they approve the credits, not only at export; if they approved first, warn them and ask whether to go on before anything is staged.

### Furnished rooms

If any interior photo already shows furniture or belongings, run the stage-property-photo skill's furnished-room intake here, once, before the plan and before any sample is approved. Follow that skill for which fields `stage_room` lists and what to ask: the declutter level (`none`, `light` as the recommended default, or `full`) and anything to keep exactly as it is. Ask once for the whole home unless the person wants per-photo choices; empty rooms and exteriors get no question, and if `stage_room` lists neither `declutter` nor `keep_items` (nor `instructions`), ask nothing. Record each furnished photo's choice in the plan. Send the approved `declutter` and `keep_items` on every staged call they cover, samples and the remainder alike, including each Multi-angle lead. A photo matched to a lead with `same_room_as_job_id` carries neither: it takes the lead's furniture, so settle the choices on the lead before the lead is approved. A photo showing furniture cannot be a follower; offer staging it on its own.

## 5. One plan, one approval

**Rounds of at most 10.** However the photos arrive, one approval covers at most 10 photos. With more than 10 (or more than 10 left after the samples), split them into rounds of up to 10: show each round's photos and credits, get approval for that round, stage it, then move to the next. The plan can show the overall total, but never stage beyond the round that was approved.

Call `get_account_status`. Give one compact plan: the connected QuickStage email and its balance; every photo by number with its room type and style or treatment, plus the declutter level and keep list for each furnished photo; same-room groups; one credit per photo; and the **total credits**. If the balance is lower than the total, say so and ask which photos to stage first; never start more than the balance allows. **Refresh due:** if `get_account_status` says a scheduled monthly refresh is due (the shared rules' exception), explain it, get approval for one identified sample and its one credit, and stage only that photo: the approved call checks the refresh. For exterior-only listings, use the first approved exterior as the refresh sample. For listings with interiors, use the first interior sample with the approved concrete style. Keep its photo number, its `idempotency_key`, its `job_id` and its resolved style (the job's `style`) for the rest of the conversation: it already counts as that sample. Then call `get_account_status` again and plan further photos only from the balance it reports. Ask for approval of the whole plan. Nothing is staged before that approval.

## 6. Samples first

After approval, stage only the samples, starting with the first interior sample when present or the first approved exterior otherwise. If a refresh-due check already staged a sample, do not stage it again: retrieve it with `get_staging_job` using its kept `job_id`, use its resolved style for every other interior photo, and stage only the remaining sample slots. The samples are up to 3 representative interior photos (different rooms, ideally the main living area, kitchen and primary bedroom) plus the first exterior photo in the approved treatment. Retrieve each with `get_staging_job` and show the real results. Then build the next-step choices from what is done and what is left, and offer only those that apply:

- **Proceed with the rest** in the approved choices, only when unstaged photos remain.
- **Switch the exterior** to the other option (Curb Appeal or Twilight), only when unstaged exterior photos remain.
- **QuickFix a sample**, only for a completed interior sample (exterior results cannot be corrected). Before approval, follow the fix-staged-photo skill for the correction: it explains that QuickFix starts again from the original photo, and it carries forward, in the correction text, the keep requests the person confirmed and any style notes for that photo. If that sample is a Multi-angle lead with followers still to stage, then apply the lead-correction steps in the stage-room-set skill: a QuickFix replaces the lead, so its followers must wait and be matched to the corrected photo instead.
- **Add custom instructions** for the remaining interior photos (style notes, when `stage_room` lists `instructions`), only when an unstaged interior photo can carry them: one staged on its own or as a Multi-angle lead. If the only interiors left are followers matched to a lead that is already staged, do not offer it. They apply only to photos staged on their own or as a Multi-angle lead; a photo matched to a lead with `same_room_as_job_id` takes the lead's furniture and cannot carry its own notes, so put the notes on the lead.

If the samples were every photo in the listing, offer no continuation choices (no proceed, exterior switch or custom instructions): give the step 7 summary with the final results, and alongside it still offer a QuickFix for each completed interior result that is eligible.

If the first sample was auto-picked, name the style QuickStage chose (the job's `style`); every other interior photo already uses that style. Any change to the photos, choices or total needs approval of the changed plan.

## 7. Stage the rest and summarize

Stage the remaining photos one at a time under the approved plan, one approved round of at most 10 at a time, each with its own key. Recover any interrupted call with `get_staging_job` using its original key, never a new one. When all are done, retrieve each job again for fresh links and give a short summary: each photo number with its result link, any photo that failed (with its returned status and credit outcome), the credits used, and a reminder to compare each result with the original and disclose virtual staging.

## 8. Download all (ZIP)

When `export_listing_zip` is listed, finish with the prepare-listing-photos skill's “Download all (ZIP)” section: after the last photo and any final QuickFix offer, ask its finishing questions (MLS resizing, the Virtually Staged / Digitally Altered label and, when offered, listing file names) once for the whole home, then make one `export_listing_zip` call and give a single “Download all (ZIP)” link with a short list of what is inside. Send the completed jobs with their approved photo numbers and room occurrences, preserving gaps for failed photos and retaining both numbers for each QuickFix replacement or single re-export. With more than 30 photos, build one ZIP per 30 in listing order. When it is not listed, use that skill's per-photo finishing instead.
