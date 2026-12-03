---
name: stage-room-set
description: 'Same furniture across several photos of one room: "match the furniture in both kitchen photos", Multi-angle room sets.'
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

# Stage several angles of one room

### Different angles of one room

Multi-angle is QuickStage's name for staging several photos of the same room so the furniture matches: one photo, the lead, is staged first, and its furniture is then matched in the other photos of that room.

Check whether the current `stage_room` schema advertises `same_room_as_job_id`. **Field absent:** stage independently. If the user asks for matching, explain that each angle may get different furniture. Offer the strongest single angle or selected angles staged independently. Wait for their choice. Do not offer matching, group a lead for spending, or show the Multi-angle acknowledgment.

**Field present:** when 2–6 selected photos may include several views of the same interior, name the candidate photos and ask once. For example: “Photos 2 and 3 look like the same living room from different angles. Want the furniture to match? I’ll stage one first so you can see it, then stage the others to match it. Or I can stage each on its own (the furniture may differ).” Offer **Match the furniture** / **Stage each on its own**. Offer independent staging for visibly furnished angles before approval. Use at most three choices for a Multi-angle decision; the style question still shows the full compatible catalog.

For matching, suggest the widest view as the lead and let the user change it. Use one interior room type and one style for the confirmed room. Before charging the lead, name each photo, style, one credit per photo and the total: “I’ll stage Photo 2 first in Modern: 1 credit. If you like it, I’ll stage Photos 3 and 4 to match: 1 credit each, 3 credits total.” Include the following exact acknowledgment and empty-room disclosure in that same spending approval:

**Multi-angle rooms: what to expect.** We stage your lead photo first, then match the same furniture in your other photos of that room. Each photo can only show what its camera saw: doors, windows, corners and walls that appear in one photo but not another can't always be matched, so a piece may sit, face or look a little different between angles, and walls behind the camera can come out wrong. Results won't be identical every time. Check each photo against the real room before you use it, and use QuickFix if one looks off.
☐ I understand Multi-angle results may not match perfectly across every photo.

Match the furniture works on empty rooms. Any follow-up angle that already has furniture in it will be refused and refunded; I can stage those on their own instead.

Wait for explicit acknowledgment and spending approval. Earlier approval without the acknowledgment does not cover any grouped photo. Stage the lead first, without the reference field. Show its completed result and ask “Use this furniture in Photos 3 and 4?” Offer **Yes, match them** / **Try a different style** / **Stop**. A different style needs a new lead with a new request key and a revised, approved cost summary. If the lead fails, cannot be shown or has not been accepted, pause its followers without spending their credits and ask what to do. Unrelated photos continue under their own approval.

After the customer sees and accepts the lead, call `stage_room` for each approved follower using the lead’s returned public `job_id` as `same_room_as_job_id`. Keep the lead as the reference for every follower. A follower often takes 40–60 seconds; check the same job until it finishes. Deliver a fresh labeled result link/card, e.g. “Photo 3, matched to Photo 2.” Say “I asked QuickStage to reuse the furniture from Photo 2. Please look at each one; matching is attempted, not guaranteed.” If one looks off, a separately approved QuickFix creates a new version. It does not see the lead and may change other details. Report a refund only when confirmed by the tool. For an unconfirmed refund, use the original request key to look it up.

**Correcting a lead that still has followers.** A QuickFix on the lead creates a new version and retires the old one as a reference, so followers can no longer match the original lead. Before the QuickFix, pause every unstaged follower of that room and spend nothing on them. After it completes, show the corrected result and ask whether to use its furniture for the remaining photos. Only after the user accepts, stage each remaining follower with the corrected job's `job_id` as `same_room_as_job_id` (not the original lead's ID); the follower plan and credits stay as approved. While the correction is still processing or its outcome is unknown, keep the followers paused. If the correction ends failed and QuickStage confirms the QuickFix or credit that paid for it was restored, the original lead is a usable reference again: offer to resume the followers on the original lead's `job_id`, and do so only after the user agrees. If the user does not accept it, or `stage_room` refuses the corrected photo as a lead (`reference_not_usable`, or the lead is not found), stop before spending another credit and explain the options: stage the remaining photos on their own (their furniture may differ), or stage a new lead with a new, approved credit.

**When asked about Multi-angle:** It stages real photos of one room, using the lead's furniture as a reference. Recommend 2–4 photos per room, wide and level at chest height from different corners, lights on. Suggest a lead showing two walls, most of the floor, doors and windows. Avoid tight crops and overlap a door or window across views. Aim to show each wall at least once. Same-side views usually match best; an opposite view may show a wall the lead never showed, so placement there is a best guess. A door, window or fireplace shown in just one view may be missed or added; name the issue if requesting a QuickFix. Mirrors and glass change with the viewpoint, making reflections especially inconsistent. This is not a 3D model; the camera positions come from the real photos. Multi-angle works best on empty rooms. For a listing, disclose virtual staging and follow the applicable local and MLS rules using the listing-photo guidance below.
