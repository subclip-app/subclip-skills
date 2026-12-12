---
name: subclip-layout-verifier
description: Check where every added text, caption, card, element and motion graphic (diagrams included) sits before calling an edit done, with check_text_layout, place_captions_off_faces and detect_burned_in_captions. Covers the protected head zone (hair to chin, mouth and neck) for people and characters, bottom-centre captions that shrink to clear faces, no text overlapping other text, one text layer per zone, callouts that repeat the spoken words, burned-in captions in the source, and clipped or out-of-title-safe text. Says when the check is required, how to read each finding and how to fix it. Use before captioning, after placing text or graphics, and before every segment review of a talking-head, interview, podcast, vlog or character video.
---

# Subclip Layout Verifier

Looking at a contact sheet is not enough: an agent once put a white card across a speaker's mouth and chin, with the same words in the captions underneath, and still scored the segment 7 or more. Faces and text are measured now. Two tools do it:

- `detect_burned_in_captions`: does the footage already have captions or subtitles burned into the picture? Run it **before you add captions**.
- `check_text_layout`: renders every added layer alone, finds the people in the footage, and reports each problem with its time, items, boxes and a fix. It sees text inside HyperFrames, Remotion and HTML layers too, including the cards and labels of full-screen diagrams.
- `place_captions_off_faces` (writes): keeps every caption page bottom-centre and shrinks it until it clears faces, title-safe and other text (see "Captions" below).

`review_segment` runs the same verifier on its range and returns `layout`. `record_segment_review` runs it again and caps scores when errors remain, so a segment with these problems cannot pass.

## When it is required

| Video | Face rules | Collisions, repeats, burned-in, title-safe |
|---|---|---|
| People or characters on screen (talking head, interview, podcast, vlog, acted scene, animated character, mascot, avatar) | **Required**: run `check_text_layout` on the whole timeline and get `clean: true` before you report done or export | Required |
| Faceless (screen recording, slides, product, map, pure motion graphics) | Skip (no tool needed: the contact sheet shows there is no one; `peopleVideo: false` confirms it) | Required |

## The rules it checks

1. **Protected zone.** For every person, the whole head from the hair (headphones included) to the chin, the mouth and the neck, ear to ear, plus a margin. The zone is the detected face box grown up, down and sideways. No text, caption, card, sticker or graphic may cover it. **Spoken-word captions count.** Pass the focus element (product, chart, UI control) as `focus` boxes to protect it the same way.
2. **Placement order** for cards, plates and graphics when the usual area is taken (captions: see "Captions" below):
   1. The free area of the frame: where the face and focus are not (the side the speaker is not on, the top band, an empty wall, the band under the chin).
   2. Shrink or reflow the text or graphic so it fits that area (fewer words, two short lines, a narrower diagram).
   3. Move the person, keeping the footage full frame: a slight upward reposition or punch-in with an offset so the face sits higher. Shrinking the footage into a framed inset on a background (side bars) is the last resort for a short stretch, never the default way to clear the caption band.
   4. A full-screen card with an opaque background: cut away from the person entirely.
   5. Last resort: a dim over the person. Even then, no text or shape may sit on the face.
   Text between the subject and the background (`subclip-text-behind-subject`) is only for a deliberate look, after 1 to 4.
3. **No text on text, one text layer per zone.** No two text items overlap, between layers (caption and card, plate, lower third, motion-graphic or diagram text) or within one (caption lines or pages, card stacks, diagram labels). A callout must not touch the captions or share their third of the frame. Keep the captions in place and move the callout, or stagger them in time.
4. **No repeats of the spoken words.** When captions are on, a callout adds new information (a number, a name, a claim, a chapter promise). A card that says what the captions already say goes. Number plates are allowed (the verifier does not flag text with a digit).
5. **Burned-in captions.** If the source already has captions, do not add captions unless the user asked. Keep all added text away from the burned-in band.
6. **Nothing clipped.** Every text box ends inside the 5% title-safe margin. A caption whose second line drops past 95% of the height is an error.

## Reading the result

`check_text_layout` returns `clean` (true when there is no error), `errors`, `warnings`, `counts` by code, `peopleVideo`, `burnedIn` per source and `issues[]`. Each issue has `code`, `severity`, `start` and `end`, `times`, `itemIds`, `kinds`, `boxes` (0 to 1 fractions of the canvas, x and y from the top left), `zone` (the protected or burned-in box), `overlap` (share of the zone covered) and `fix`.

| Code | Severity | What to do |
|---|---|---|
| `text-over-face`, `graphic-over-face` | error (warning when it only grazes the margin, under 3%) | Move it to the area the fix names (`update_text_item` position x, y in percent; for a HyperFrames, HTML or Remotion graphic, edit its layout so its boxes sit in the free area, or shrink it). If nothing fits: move the person or cut to a full-screen card. |
| `caption-over-face` | error | Keep the captions bottom-centre: `place_captions_off_faces` shrinks the page (smaller font, narrower line, one line, fewer words per page); for pages it lists as `unplaced`, reframe the shot by its `reframeUp` (move the footage up or punch in with the face higher) and run it again. Move captions elsewhere only when the user asked. |
| `text-over-focus` | error | Same placement order as the face. |
| `text-collision` | error, between layers and within one layer | Keep the captions and move or retime the other layer; inside one layer, re-page the captions or re-space the cards or labels. |
| `same-zone` | warning | Prefer another band, or stagger in time. Fine when the two are clearly apart and do not compete. |
| `repeats-spoken-words` | error (warning for a diagram, which adds structure) | Rewrite it as new information, delete it, or move it to a moment where it is not said. |
| `double-captions` | error | Turn the added captions off for that footage (`set_caption_segment_visibility`) unless the user asked for them. |
| `near-burned-in-text` | error | Move the added text away from the burned-in band. |
| `clipped-at-edge` | error | It is cut off: move it in, shrink it, or for captions raise them and limit them to the lines that fit. |
| `outside-title-safe` | error for captions, warning for other text | Bring it inside 5% from every edge. |
| `dimmed-over-face` | warning | A scrim over a person is the last resort; try the free area, a smaller graphic, or a full-screen card first. |

## The loop

1. Before captioning: `detect_burned_in_captions`. Likely means do not add captions; possible means look at a contact sheet of that band first.
2. Place text and graphics in the free area from the start (`detect_faces` or a contact sheet shows where the person is).
3. Captions: `place_captions_off_faces` once pages and framing are final. Then `check_text_layout` on the whole timeline (or 2 to 3 minute ranges on a long video; renders are cached, so a re-run is quick).
4. Fix every error with its fix, save, and run it again on the same range until `clean` is true. Then deal with the warnings that matter.
5. Run the segment reviews (`subclip-self-critique`). For people videos no segment passes until this check is clean. Caps: text or a graphic on the protected zone caps motionGraphics and visualQuality at 4; a caption on it caps captions and visualQuality at 4; any text-on-text overlap (between or within layers) caps both layers' criteria at 4; clipped or outside title-safe caps its criterion at 4 (a plate grazing the margin at 7); a callout repeating the spoken words and captions over burned-in captions cap taste at 4. Each forces verdict fix. Captions moved off bottom-centre without a request, a caption box the frame width, or heavy caption weight cap captions at 6.
6. Before export, look at a few fixed moments yourself with `view_frame`.

## Captions

Captions are bottom-centre (close to the bottom edge: on landscape video the bottom of the caption box sits on the title-safe line (about 5% from the bottom, about 50 px at 1080p) with no empty band under it; on vertical video it sits higher, above the platform UI), small, medium weight, one short line, any box hugging the text; they are never moved to the top, a side or a corner unless the user asks. Order: transcribe; several people, `assign_caption_speakers_from_timeline`; `arrange_dynamic_caption_pages` `byPhrase`; frame the footage; `place_captions_off_faces`; `check_text_layout`, fix, re-run until clean. `place_captions_off_faces` works per page (the camera can switch inside one clip), gives the pages of one shot one size and keeps sizes stable; a page it cannot clear keeps the smallest bottom size and comes back in `unplaced` with a `reframeUp`: reframe that shot (slight upward move or punch-in, footage full frame) and run it again. Number plates and cards move out of the caption band (the side third, the top band).

## Multi-camera sources (podcasts that switch cameras)

On a full-frame podcast the face height changes with the camera: one speaker sits low and reaches into the caption band, another sits high. Run `assign_caption_speakers_from_timeline` before paging so no page spans a switch between two people, then let `place_captions_off_faces` size each page for the shots it is on, and reframe the low shots it reports. Run `check_text_layout` on ranges that start at different offsets (it samples once a second from the range start) before calling it clean.

## Cuts and zooms

Text placement is half of a talking-head check. The other half is how the cuts sound and how the zooms move: run `check_cuts_and_zooms` too (see `subclip-cut-verifier`). A punch-in moves the face, so after `smooth_cut_zooms` run `check_text_layout` again on the ranges it changed.

## Limits

- The face detector needs a visible face. A head turned fully away or very small (under about 5% of the frame height) is not protected; check those shots on a contact sheet.
- Burned-in detection is a heuristic without OCR (changing text-like edges in one band). A `possible` verdict needs your eyes.
- Repeats are measured on words; a callout that paraphrases the line closely may pass. Still ask: does this card add anything?
