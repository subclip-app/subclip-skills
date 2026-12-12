---
name: subclip-self-critique
description: Score your own Subclip edit segment by segment before calling it done. Split the timeline, call review_segment for each range, look at the sheet and the numbers, score ten criteria from 1 to 10 with evidence, record the review, rebuild everything under 7, review again (three rounds at most), confirm full and fresh coverage, and tell the creator the scores and what is still weak. Use after every multi-step edit, before any report of completion and before any export.
---

# Subclip Self-Critique

An edit is not done until every segment has been looked at, scored and, where weak, rebuilt. The point is fewer fix-up rounds for the creator: find the problems they would find, first.

If `review_segment`, `record_segment_review` or `list_segment_reviews` is not available in this app version, do the same loop by hand: for each range call `get_timeline_contact_sheet`, `get_audio_timeline_sheet` and `analyze_timeline`, score with the rubric below, and write the scores per range into the director brief with `update_project_director_brief`.

## The loop

0. **Layout first (required for people and character videos).** Run `check_text_layout` on the whole timeline (see `subclip-layout-verifier`) and fix every error before the first review round (no segment of a people video passes before it is clean): text, captions or diagrams on the protected head zone (hair to chin, mouth and neck), any text overlapping other text (between layers or within one), captions clear of faces only by shrinking and reframing (`place_captions_off_faces`), not by moving them off bottom-centre, a callout repeating the spoken words, captions over burned-in captions, clipped text. Contact-sheet eyeballing missed exactly these before, with scores of 7 and more. For faceless videos the face part is skipped (`peopleVideo: false`), the other checks still run.
0b. **Cuts and zooms (required for talking-head, interview and podcast edits).** Run `check_cuts_and_zooms` on the whole timeline (see `subclip-cut-verifier`) and fix every error: clicks, level jumps and room-tone holes at dialogue cuts (`smooth_dialogue_cuts`), words said twice or chopped (`trim_media_item`), flash frames, instant zooms where the shot continues and faces cut by a zoom (`smooth_cut_zooms`). `record_segment_review` runs it again and caps audioMix, pacing or visualQuality at 5 while an error is left.
1. **Split.** `plan_timeline_segments` (auto mode splits at scene boundaries and speech pauses), or choose ranges of 8 to 20 s yourself that follow the story beats. If `plan_timeline_segments` is not available, use `analyze_timeline` `scenes` to pick the ranges. A video under 20 s is one segment plus a separate look at the first 3 s.
2. **Review.** For each segment call `review_segment` with `startTime`, `endTime` and a `label` ("hook", "demo 2"). It returns `sheet`, `audio`, `pacing`, `text`, `layout` (the verifier on this range), `cuts` (the cut and zoom verifier on this range), `items`, `rubric`, `reviewId` and `revision`.
3. **Look.** Open the sheet image and read the tiles. Read every entry in `audio.issues`, `pacing.issues`, `text` findings and `layout.issues`. For a motion graphic or title in `items`, also call `get_item_contact_sheet` (if it is not available in this app version, `get_timeline_contact_sheet` with `times` inside the item). A review without looking is not a review.
4. **Score.** One score per criterion, 1 to 10, or `null` when it does not apply (no captions in the segment, no music). Write the evidence first, then the number.
5. **Record.** `record_segment_review` with the `reviewId`, your `agentLabel`, `scores`, `issues` (each with `time` or `itemId`, `problem`, `fix`), `verdict` and a `summary` that is the segment's story card (see "Story cards"). It returns `overall`, `belowThreshold` and `nextAction`.
6. **Fix.** Every criterion in `belowThreshold` (under 7) gets fixed, using the skill that owns it: `subclip-pacing`, `subclip-sound-mix`, `subclip-taste`, `subclip-story-edit`, `subclip-motion-graphics`, `subclip-dynamic-captions`, `subclip-layout-verifier` (each layout issue carries its fix).
7. **Review again.** Call `review_segment` for that same range (the edit made the old review stale) and record a new review. At most three rounds per segment. After the third, stop, keep `verdict: "fix"`, and report what remains.
8. **Coverage.** `list_segment_reviews`: `coverage` must be 100, no review `stale`, `unreviewedRanges` empty. Edits to one segment can make its neighbours stale (a moved cut): review those again. A change to an item that spans many segments makes every review it touches stale, not just the neighbours: the music bed, a full-length voice track, the project-wide caption style, a canvas or background change, a global volume change. So do those long-item and project-wide changes first, before the first review round, and after the last round do not touch them. If you must change one late, say so, re-run `review_segment` on every stale range and record the reviews again; never report scores from stale reviews as current.
9. **Whole film.** Do the whole-video story check from "Story cards" (promise, payoff, loops, order). Then one last pass over the full timeline: `get_pacing_analysis` and `get_audio_analysis` without a range (older app: `analyze_timeline` and `get_audio_timeline_sheet`), for the arc, loudness consistency and the joins between segments.
10. **Report** (below). Only then export, and only if asked.

## Story cards

Scores alone do not show whether the video tells a story. For every segment (scene, storyboard row, chapter), whatever the format, write a story card in the review `summary`, in this form:

`Starts: <what it opens with>. Ends: <what it closes on>. Pays off: <which earlier question or promise it answers, or "none">. Leaves open: <the question that carries the viewer on, or "none, this is the end">.`

Rules:

- Take the planned card from the storyboard in the director brief (`subclip-story-edit`, "Story first") and compare it with what the segment actually does. A difference is an issue to record.
- A segment that pays off nothing and leaves nothing open has no job. `story` is 5 at most until it is cut, merged or given one.
- Any segment before the last with "Leaves open: none" drops the thread: `story` is 6 at most. Fix by ending it on the question the next part answers, or by reordering.
- A segment that needs something the viewer has not seen yet (mixed-up order) caps `story` at 5.
- Whole-video check, after all segments, written in the report: (1) the hook's promise in one line; (2) where it is paid off, with the time; (3) the list of loops, each with where it opens and where it closes; any loop never closed, and any stretch with no loop open, is a defect; (4) the biggest payoff or twist is in the final part, not the middle; (5) reading only the "Starts" and "Ends" lines top to bottom gives one continuous story.
- This applies to motion graphics, product demos, music videos and explainers as much as to spoken video: their segments are scenes or storyboard frames, and their loops are visual or musical questions (what is this building toward, what does the product do next).

## Rubric

`review_segment` returns the live `rubric`; it wins over this table when they differ.

| Criterion | What a 9 looks like | Evidence to use |
|---|---|---|
| `hook` | first words and motion inside 1 s, the promise clear by 3 s (score only in the opening segment, else `null`) | `pacing.hook` |
| `story` | every shot has a job, the line of thought is easy to follow, nothing repeats, the segment pays off or opens a question and hands the viewer to the next one | transcript, sheet order, the story card against the storyboard |
| `pacing` | shot lengths fit the content, cuts on beat or word, no dead air, variation | `pacing` numbers and issues |
| `audioMix` | voice clear everywhere, no masked speech, peaks safe, levels steady | `audio` speech gap, peaks, issues |
| `musicFit` | energy follows the script beats, lift on the reveal, clean start and end | `audio` music sections against the words |
| `soundEffects` | effects on the events that matter, on the frame, varied, never loud | `audio` sfx and cut sync |
| `motionGraphics` | each graphic serves a line, adds information the captions do not, enters with it, leaves on time, sits in the free area off the head zone, one motion language; animated proof (diagram, chart, count-up, annotation, lower third) where a point needs it, white or near-black cards, never blue by default | item sheets, `pacing.textItems`, `layout` |
| `captions` | correct words, bottom-centre, small, medium weight, one short line, box hugging the text, good line breaks, fully inside title-safe, clear of the head zone and UI, no overlap with any other text, not on top of burned-in captions | caption tiles, transcript, `layout` |
| `visualQuality` | sharp, well framed, nothing clipped or empty, colour consistent | sheet tiles |
| `taste` | no AI tells, one type and colour system, plain copy | `text` findings, sheet |

Score meaning:

- 9 to 10: you would change nothing. A professional editor would ship it.
- 7 to 8: good. Small things you can name but that a viewer would not notice.
- 5 to 6: a viewer notices. Must be fixed.
- 3 to 4: clearly broken in places.
- 1 to 2: missing or wrong.

## Rules against grade inflation

- Evidence per score: a tile number, a time, or a measured value. No evidence, no score above 6.
- A 9 means there is nothing you would change. If you wrote an issue for that criterion, it is not a 9.
- An open `error` issue from the tools caps that criterion at 5. An open `warn` caps it at 7.
- **Layout caps (measured; `record_segment_review` applies them itself from `check_text_layout`):** any text, card or diagram over the protected zone (hair to chin, mouth and neck) caps `motionGraphics` and `visualQuality` at 4; any caption over it caps `captions` and `visualQuality` at 4; any text-on-text overlap, between layers or within one (caption pages, card stacks, diagram labels), caps the criteria of both layers at 4; a callout repeating the spoken words caps `motionGraphics` and `taste` at 4; captions added over burned-in captions cap `captions` and `taste` at 4; clipped text, or a caption outside the 5% title-safe margin, caps its criterion and `visualQuality` at 4. Any of these makes the verdict `"fix"`. A layout `warning` (grazing the margin, same zone, outside title-safe for a plate) caps the criterion at 7 when you score it.
- **Cut and zoom caps (measured; `record_segment_review` applies them from `check_cuts_and_zooms`):** a click, level jump or room-tone hole at a cut caps `audioMix` at 5; a word said twice or chopped, a repeated stretch of audio or a flash frame caps `pacing` at 5; an instant zoom on a continuing shot, a zoom faster than 0.2 s or a face cut by a zoom caps `visualQuality` at 5.
- **House rule caps (score them yourself):** captions moved to the top, a side or a corner without the user asking, a caption box or bar the frame width, or a black or heavy caption weight cap `captions` at 6. Footage shrunk into an inset on a background when reframing would do caps `visualQuality` at 6. A blue, navy or brand-colour default card, caption box or diagram background caps `taste` at 6. A whoosh where nothing moves or a sound on ordinary cuts caps `soundEffects` at 6; music not ducked under speech caps `audioMix` at 6. A long-form summary chapter whose proof is only static text (no animated graphic or annotation where a number, tool or claim needs one) caps `motionGraphics` at 6. A creator-style preset nobody asked for caps `taste` at 6. No story set up when the creator gave no direction (theme, storyboard, hook) caps `story` at 5. Public assets without their attribution kept caps `taste` at 6.
- Any `masked` speech caps `audioMix` at 5. Any `too-long` or `too-short` text overlay or graphic caps `motionGraphics` at 6. Caption pages are judged by the realistic minimum for speech (0.3 s for one word, never more than 0.8 s): only pages under it cap `captions` at 6 (the tool applies it), and a fast speaker (170+ words a minute) with pages at or above it is not a reason to score captions down. Fix short pages and one-word orphans by re-paging (`arrange_dynamic_caption_pages` `byPhrase`, which holds a page across a tight cut when the same speaker carries on). Any lint finding left caps `taste` at 6. Any text or graphic on a face or on the focus element in any tile caps `captions` or `motionGraphics` (whichever owns the item) and `visualQuality` at 4, and the verdict is `"fix"`; the same cap applies to a label sitting on the key element inside a motion graphic.
- Do not score what you did not look at. Use `null` and say why.
- Score the segment as it is, not the effort spent or the plan for it.
- Do not raise a score on re-review unless the measured value or the tile changed.
- `verdict: "ship"` only when nothing is below threshold. Otherwise `"fix"`.
- All tens across a segment is a signal that you did not look. Check again.

## Worked examples

Bad review (inflated, no evidence):

```json
{
  "scores": {"hook": 9, "story": 9, "pacing": 9, "audioMix": 9, "musicFit": 9, "soundEffects": 9, "motionGraphics": 9, "captions": 9, "visualQuality": 9, "taste": 9},
  "issues": [],
  "verdict": "ship",
  "summary": "Great segment, dynamic pacing and polished audio."
}
```

Nothing is measured, nothing is pointed at, and effects are scored in a segment that has none.

Good review (same segment, honest):

```json
{
  "agentLabel": "editor-1",
  "scores": {"hook": 6, "story": 8, "pacing": 6, "audioMix": 5, "musicFit": 7, "soundEffects": null, "motionGraphics": 5, "captions": 8, "visualQuality": 8, "taste": 6},
  "issues": [
    {"time": 0, "problem": "first speech at 1.4 s, frame is still until 2.2 s", "fix": "trim 1.2 s from the head, add a punch-in at 0.8 s"},
    {"time": 6.1, "problem": "music 5 dB under the voice from 6.1 to 11.8 s, segment marked masked", "fix": "duck the music to 14 dB under for that range"},
    {"itemId": "title-2", "problem": "4 words on screen for 7.2 s, comfortable maximum 3.4 s", "fix": "end the title at 5.9 s"},
    {"itemId": "title-2", "problem": "em dash in the title text", "fix": "rewrite as two short lines"},
    {"time": 9.5, "problem": "three shots of 3.0 s in a row, cuts 180 ms after the beat", "fix": "move cuts to 9.32 and 12.31, shorten the middle shot"}
  ],
  "verdict": "fix",
  "summary": "Clear story and captions; slow first second, buried voice mid-segment and an overstaying title."
}
```

Each number has a reason, each issue has a place and a fix, and the missing effects lane is `null`, not a guess.

## Reporting to the creator

Say it plainly, lowest first:

- Overall score and the range of segment scores ("7.8 overall; segments from 6.9 to 8.6").
- The weakest segments from `lowestSegments`, each with the criterion and the reason.
- What you fixed after scoring, and what is still under 7 after three rounds and why (missing footage, a choice only they can make).
- What was not checked (taste of sound needs a listen).

Do not round up, and do not hide a weak segment in an average. Write the same summary into `write_session_summary` (`openIssues` for what remains). Before reporting done, check that `video-summary.md` (`update_video_summary`; read it with `get_video_summary`) matches the saved timeline (chapter times, graphics, credits, the Publishing section with chapter timestamps and credits, open issues) and refresh it if not.

## Checklist

- People or characters on screen: `check_text_layout` on the whole timeline reports `clean: true`.
- Every segment reviewed with `review_segment` at the current revision.
- Sheet opened and issues read for each.
- Scores carry evidence; `null` where not applicable.
- Everything under 7 fixed and reviewed again, three rounds at most.
- `list_segment_reviews`: coverage 100, nothing stale.
- Scores and remaining weaknesses told to the creator.
