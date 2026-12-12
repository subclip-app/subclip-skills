---
name: subclip-summary-edit
description: Turn a long talk, podcast, interview, webinar or lecture (20 minutes to several hours) into a 5 to 15 minute long-form summary in the Starter Story / documentary-recap style. Covers the transcript-first moment log, chapter structure with a promise per chapter, selection by story cards, clip boundaries on word times, a stutter and restart cleanup pass, a visual change every 3 to 6 seconds while people talk (cutaways, punch-ins, proof graphics for numbers, names, tools, websites and quotes), animated proof graphics (HyperFrames or Remotion diagrams, count-ups, annotations, lower thirds), chapter cards with sound (soft click or shutter; a whoosh only when something moves), smooth dialogue cuts (crossfades, J and L cuts, level matching), eased zooms where a shot continues, full-frame footage, a takeaway end card, long-form captions that hold across cuts, export mastering to -14 LUFS, pacing counts and verification with check_cuts_and_zooms, check_text_layout, contact sheets and segment reviews. Use for "summarize this podcast", "make a 10 minute version", "recap this talk". Not for vertical shorts (use subclip-ai-clipping).
---

# Subclip Summary Edit (long source to a 5 to 15 minute summary)

A summary cut is a new video with its own story, told with the speakers' own words. Two webcams talking for nine minutes is not a summary edit, it is a shorter podcast. The viewer must get the ideas faster than in the original and see proof of every claim.

Read `subclip-story-edit` ("Story first") once; this skill is its recipe for long sources. Text and graphics follow `subclip-taste` (house text style: dark text on a white rounded card). Sound follows `subclip-sound-mix`. Scoring follows `subclip-self-critique`. Tool details: `subclip-video-editor/references/tool-map.md`. The worked checklists and templates are in [references/summary-recipe.md](references/summary-recipe.md).

## Targets (check them, do not eyeball)

| Measure | Target for a 10 minute summary |
|---|---|
| Length | the requested length within 10 percent |
| Chapters | 4 to 6 after a 20 to 40 s hook and setup; each 60 to 150 s |
| Clips | 6 to 25 s each, one complete thought; 40 to 80 clips in total |
| Visual change while someone talks | every 3 to 6 s; no stretch over 8 s on the same framing without a change |
| Proof graphics | every number, named tool, website, company, person or quote the story leans on gets one; about 3 to 6 per minute together with cutaways; an animated proof graphic or annotation (HyperFrames or Remotion) in most chapters, not only static plates |
| Chapter cards | one per chapter, 2 to 3 s, with the chapter's promise, a sound and a music change |
| Stutters, restarts, fillers | none left inside kept clips (the cleanup pass below) |
| Loudness | -14 LUFS integrated (YouTube), true peak under -1 dBTP; music 18 to 24 dB under the voice while people talk; sound effects audible but under the voice |
| Captions | burned-in check first, phrase pages, cleaned words, no word or phrase split; bottom-centre, small, medium weight, one line, box hugging the text; fully inside title-safe, off the head zone (`place_captions_off_faces`) |
| Layout | `check_text_layout` clean: no text on the head zone (hair to chin, mouth, neck), no text overlapping other text, one text layer per zone, no plate repeating the spoken words |
| Framing | speaker footage **full frame** (fills the canvas); no shrunken inset on a background as a default |
| Cuts and zooms | `check_cuts_and_zooms` clean: every dialogue cut crossfaded and level-matched, no word twice or chopped, zooms eased where the shot continues |

## 1. Words first, cheaply

1. Follow the transcription policy in `subclip-transcription`: a video from YouTube or similar has automatic captions. Fetch only the captions (for example `yt-dlp --skip-download --write-auto-subs --sub-langs en --sub-format json3 <url>` with your host tools, or the `transcript` from `fetch_linked_media`). Retry later if the site rate-limits. Do not transcribe hours of audio when captions exist, and do not turn on speaker detection without asking.
2. Turn the captions into word cues (start, end, text) and a readable transcript with a timestamp every sentence or every 20 words (recipe in the reference). Read the whole transcript in chunks. Do not pick clips from a keyword search.
3. Keep the word list on disk next to your notes: you need it for exact clip boundaries, captions and the cleanup pass.

## 2. Moment log

While reading, log every usable moment in the director brief (`update_project_director_brief`), one row each:

| Source in to out | Speaker | What is said (short quote) | Claim or idea | Proof on screen (number, name, tool, website, quote, example) | Energy |
|---|---|---|---|---|---|

Mark ads and sponsor reads, housekeeping ("can you hear me"), and anything that needs context the summary will not give. Those are out.

## 3. Story and chapters (before any cut)

1. Theme, overall story, hook candidates: `subclip-story-edit` "Story first". When nobody can be asked, score two or three story versions yourself (hook, through-line, loops, payoff, material) and take the best.
2. Chapters: 4 to 6. Each chapter has a **promise** (the question it answers, said as the viewer would ask it: "Can content grow without links?") and a **payoff** (the answer, in the speaker's words). The chapter card shows the promise; the chapter's last clip pays it off and opens the next chapter's question.
3. Storyboard rows are story cards: starts with, ends with, pays off, leaves open, picture and sound. Pick clips by these cards, not by "good quotes". A clip with no job on its card is cut.
4. Order for the story, not the source: the strongest result can open the video and be earned later. Remove "as I said before" and other references to dropped context.
5. Takeaway end card: up to three short points in the speakers' words, then one ask (watch the full episode, a link). It must pay off the hook's promise.

Write the theme, chapters and storyboard into the director brief before cutting.

## 4. Cut on words, then clean the words

1. Clip boundaries come from the word list: start about 0.08 s before the first word's start, end about 0.15 s after the last word's end, and never inside a word. Prefer a boundary where the gap to the neighbouring word is at least 0.2 s. Automatic caption times can be off by up to about 0.3 s: when a boundary has no gap, move it to the nearest pause instead of trusting the cue.
2. Place the whole paper edit with one `place_source_ranges` call (one lane, in story order). Re-read the outline and check the total length against the target.
3. Captions for the kept clips, in one call: `import_caption_file_for_media_items` with the captions file `path` and the source `fileId`. Every clip gets the words inside its source window (a word mostly outside the window is left out), `>>` and `[Music]` are dropped, and `replacements` fixes names the automatic captions got wrong (section 7). Do not transcribe the cut again unless the captions were missing. (`import_caption_cues_for_media_item` does one clip from cues you pass.)
4. **Stutter and restart cleanup pass** (every summary, every clip):
   1. `propose_script_cleanup` with `repeats: true`, `fillers: true`, `pauses: true`, `minPauseSeconds: 0.6`, `paddingSeconds: 0.12`, chapter by chapter with `startSeconds`/`endSeconds`. It lists fillers (um, uh, you know), stutters and restarts (a cut-off word like "compet- competition", a word or phrase said twice in a row like "I I think" or "so the first, so the first thing": the earlier copy is listed, the last complete take stays) and long pauses.
   2. Review the list against the words. Exclude the pause candidates that are your own chapter-card gaps (2 to 3 s pauses exactly where you left room for a card). Then keep repeats said for emphasis ("very, very slow") and a "like" that is a real word; pass their indexes in `excludeIndexes`. Also look in `get_script` for restarts the tool cannot see (a sentence abandoned and started over with different words) and cut the abandoned part with `cut_script_words`.
   3. `apply_script_cleanup` with the same options and the returned `revision`.
   4. Listen and look around each cut: `get_audio_timeline_sheet` or `get_audio_analysis` for the range (no clipped word, no click, no doubled breath), a contact sheet either side of a visible jump, and a short segment export of one chapter when the plan allows. A cut that clips a word is restored with `restore_script_cut` and redone on a wider range. A visible jump inside one shot is covered by a punch-in change or a cutaway (section 5).
   5. Count what was removed (number of cuts, seconds) for the report.
5. **Smooth every join** (after the cleanup pass, before graphics): `smooth_dialogue_cuts` (30 ms crossfades from each clip's handle, no fade inside a continuous take, `levelMatch` so every piece of a speaker sits at one level; `jCuts` with 0.2 to 0.5 s where a new speaker or a new point should be heard under the end of the previous shot). Then `check_cuts_and_zooms`: fix `repeated-word`, `cut-mid-word` and `cut-mid-phoneme` with `trim_media_item` on word boundaries or breaths, and run both again until the audio codes are gone.

## 5. A visual change every 3 to 6 seconds

Write a **visual beat sheet** for each chapter before adding anything: one row per change, with the time, the word it lands on, and what changes. Kinds of change, from cheapest to richest:

- **Speaker cut or reframe**: switch between the speakers' shots, or reframe. How the zoom moves depends on the join:
  - **The shot continues** (the next clip is a split of the same take, or a jump cut inside the same conversation): never an instant zoom change. The next clip starts at the framing the previous one ended on and eases to the new one over 0.4 to 0.8 s (ease-in-out-cubic, or `spring` for a soft settle), subtle 1.0 to 1.08 to 1.15x, landing at a word end. `smooth_cut_zooms` does this for every continuing join, and with `reframeJumpCuts` gives jump cuts an eased punch-in that hides the jump.
  - **A slow continuous push-in** (3 to 6 percent over 4 s or more, ease-in-out-sine) on long holds: `smooth_cut_zooms` `pushIn`.
  - **An instant cut-zoom** only at a scene change (another file, another part of the talk, a new chapter) or for one deliberate emphasis on a punchline where the next clip is not a continuation.
  - Keep the face framed after every zoom: zoom toward the face (`sourceFocus`), room above the head. `check_cuts_and_zooms` checks the face after each zoom landing.
  Tools: `smooth_cut_zooms`, `add_media_keyframe` (easing `ease-in-out-cubic`, `spring`, `spring-smooth`, `ease-in-out-sine`), `update_media_item`.
- **Proof graphic** on the word that names it:
  - a number: an animated count-up plate (house card, one line: "1.1M clicks a month", HyperFrames or Remotion, recipes in `subclip-hyperframes-layer` references/animated-text-recipes.md), or a bar or chart when the number is the point of the chapter;
  - a person, company or show: an animated lower third (house card name, smaller card for the role);
  - a thing on screen (a UI control, a line in a chart, a part of a screenshot): an annotation (arrow, circle, highlight, callout pointing at it);
  - a tool or website: a real screenshot of the public site (`inspect_public_website` returns page and logo PNGs; import with `import_generated_media_to_timeline`), shown full frame (`fitMode: "cover"`, a cutaway of 3 to 5 s) with a house-card label naming the site; a scaled-down screenshot in the middle of the frame lands on the speakers' faces. Only public pages, no logins, nothing invented. Many large sites refuse automated captures (HTTP 403 or a timeout): then use a stock shot of the place or product, or a house-card label alone;
  - a quote or a rule of thumb: a quote card (the speaker's exact words, short, house card), full frame or on the free side;
  - a concept or comparison: a simple HyperFrames diagram (two columns, a timeline, an arrow from cause to effect) built with `subclip-motion-graphics`.
- **B-roll** that shows what is being named: the creator's own footage first, then stock from `search_public_media` / `import_public_asset_to_timeline` with the search `query` and `attribution` (credits in the description and the director brief). Never generated images or AI video in a summary of real people, and never stock passed off as their product.

Rules: one graphic at a time; time on screen about 0.5 s plus 0.3 s a word and never longer than the pacing check allows (a 4-word plate 4 s, 6 words about 5 s; `get_pacing_analysis` lists every plate that is too short or too long, and a review caps pacing at 6 while any is left); it enters on the word and leaves when the speaker moves on (2.5 to 5 s); every graphic in the video uses the same house card, radius, font and margins. A full-frame graphic (quote card, screenshot, diagram) on an opaque background may cover the speakers for up to 5 s while the voice continues.

**Placement (hard rules, `subclip-taste` and `subclip-layout-verifier`).**

- **Keep the speaker footage full frame.** Shrinking the main footage into a rounded inset on a background (with side bars) to clear room for captions is a last resort, never the default fix. Captions stay bottom-centre; solve a face and caption conflict in this order: make them smaller and one line (`place_captions_off_faces`), nudge the full-frame footage up or punch in slightly so the face sits higher (it stays full frame), and only then, for a short stretch, a framed or inset layout. Never move captions to the top or a side unless the user asks.

- The protected zone of each speaker is the whole head from the hair (headphones included) to the chin, the mouth and the neck, with a margin. No plate, label, caption or diagram touches it. Never default a plate to the lower middle: on a centred podcast shot that is the chin and the captions' band. Measure the free area first (`detect_faces` on the clip, or a contact sheet): usually the top band, or the side third the speaker is not on.
- Placement order: the free area, then shrink or reflow into it, then move the person (punch-in with an offset; the footage stays full frame), then a full-screen card on an opaque background. A diagram on a dimmed shot of the speaker is the last resort, and even then its boxes, titles and lines stay off the face.
- No text on text, one text layer per zone: a plate never overlaps or shares the captions' band at the same moment.
- With captions on, a plate adds information (a number, a name, a claim, a chapter promise). A plate that repeats the words being said ("Thousands to millions of clicks" while the captions say it) is cut or rewritten.
- Everything inside the 5% title-safe margin, captions with both lines.
- After placing all graphics run `check_text_layout` on the whole cut and fix every error before the segment reviews.

## 6. Chapter cards, end card, sound

- Chapter card: chapter number and the promise as a short question or claim ("Part 2. Then you hit a wall"), on a full-frame background that belongs to the video (a blurred still of the speakers, or white or near-black; not blue or navy), the title on the house card with a springy entrance. 2 to 3 s. A soft click (a whoosh only when the card slides or flies in) and a music change: a new section or a new track, or a lift.
- Music: two or three tracks or clearly different sections across a 10 minute video, not one loop. Royalty-free public tracks with credits (`subclip-public-assets`: keep the attribution, tell the creator to add the credits; Subclip appends them when it publishes), or the creator's own. Fade in and out around chapter cards.
- Sound effects, by what happens on screen (`subclip-sound-mix` "Which sound, or none"): a **soft mouse click** for a flow transition or a "next point" (a chapter card or a number plate that simply appears), a **camera shutter** for a screenshot, a still or a quote card (the quietest: 24 to 28 dB under the dialogue, 0.15 to 0.3 s), a **whoosh** only where something moves fast (a slide, a swipe, a graphic flying in), and **nothing** on ordinary dialogue cuts. Not on every graphic; vary the takes.
- Mix: `normalize_audio_loudness` with `target: "dialogue"` first. A cut from one long source usually has a few transients at 0 dBTP that stop the whole group (`limitedBy: true-peak`): run it again with `perItemPeaks: true` so every clip with headroom is raised. Then set the music alone (about -27 LUFS before ducking), `duck_audio_under_speech` for every music bed (8 to 10 dB), and check `normalize_audio_loudness` `target: "mix"` with `dryRun` and `get_audio_analysis` (clipping, masked speech, effects too loud or inaudible). Lower a clip that clips. The mix of a podcast source usually lands around -17 to -18 LUFS: that is fine, because `export_video` masters agent exports to -14 LUFS with true peak at most -1 dBTP (`masterLoudness`, on by default). Report `loudness.before` and `loudness.after` from `get_export_status`, and measure the file.
- End card: the takeaway points (house cards, one per line) and one ask, with the music resolving.

## 7. Long-form captions

0. Before captioning, `detect_burned_in_captions`: a source with captions already in the picture gets no added captions unless the user asked.
1. Clean the words: `import_caption_file_for_media_items` drops markers (">>", "[Music]") and applies `replacements` for names and terms the captions got wrong (check the spelling of every tool, company and person on its website). Afterwards fix what is left with `update_caption_words` (sentence capitals, a missing full stop at a clip end). Never change what was said.
2. Several people on screen: `assign_caption_speakers_from_timeline` first, so no page joins two speakers. Then pages by phrase: `arrange_dynamic_caption_pages` with `byPhrase` (for 16:9 about `maxWords: 7`, `maxChars: 38`). Pages end at sentence ends, commas, pauses and clip changes, never split a word, and never end on "the", "of", "to" and similar. `holdAcrossCuts` (default on) lets a page continue across a tight cut when the same speaker carries on mid-sentence, and a single word left alone at a cut ("And", "Just") joins its phrase. Read time is judged realistically for fast speech: a page needs 0.3 s for one word and never more than 0.8 s; pages at or above that are fine at 170+ words a minute, and only pages below it cap captions (at 6).
3. Readable and quiet: bottom-centre, white with a dark outline (stroke about 8) or on a dark box that hugs the text (never a full-width strip), medium weight (Inter or Archivo at 500 to 600, not black or heavy). Judge the size on a contact sheet: small, cap height at most about 4 to 5 percent of the frame height (`fontSize` about 84 on 1080p is the upper end). Keep each page on one line (`byPhrase` `maxChars` about 32) and the whole block inside title-safe: the caption position puts the centre of the block, so a centre at y 90 percent with a second line drops it off the frame; one line at about y 86 to 88 percent. After the zooms and reframes are final, run `place_captions_off_faces` (pages stay bottom-centre and shrink to clear faces and other text; reframe the shots it lists as `unplaced`), then `check_text_layout` (`clipped-at-edge`, `outside-title-safe`, `caption-over-face`, `text-collision`) until clean. Captions and graphics never overlap or share a band: plates go to the free area away from the face (usually the top band or the free side) and full-frame cards cover the speaker, not the captions.

## 8. Pacing and verification

1. `get_pacing_analysis` for the whole cut and per chapter: shot lengths, longest hold, text on-screen time, dead air. Count visual changes per minute from the beat sheet and the timeline (layer starts plus cuts): at least 10 a minute, no gap over 8 s.
2. `get_timeline_contact_sheet` for each chapter with `times` every 3 s: the picture must change across the sheet. Also `at: "layer-starts"` for consistency of every card.
3. `check_cuts_and_zooms` on the whole cut: clean (no click, level jump, room-tone hole, repeated or chopped word, flash frame, instant zoom on a continuing shot, face cut by a zoom). Its errors cap audioMix, pacing and visualQuality at 5 in the reviews.
4. `check_text_layout` on the whole cut (2 to 3 minute ranges): required for a video of people. Fix every error (text, caption or diagram on the head zone, collisions, repeated spoken words, clipped captions) until `clean` is true.
5. `lint_text_style` and fix every finding.
6. `review_segment` and `record_segment_review` per chapter with a story card in the summary; fix every criterion under 7; three rounds at most.
7. Before export, refresh `video-summary.md` (`update_video_summary`; read it with `get_video_summary`): the chapters with their real start-end times (mm:ss), what each covers and why, key claims and numbers shown, graphics and cutaways per chapter, music, sound and credits owed, Publishing (when the user may publish: ready-to-paste metadata per platform from the story and chapters: YouTube title options, description with chapter timestamps and a credits block, tags, thumbnail text idea; Instagram, TikTok and Shorts caption, hashtags and hook line; LinkedIn and X short post; the credits owed for public assets always included), open issues. Write the first version right after the storyboard and update it after each major edit.
8. Export with `export_video` (1080p MP4 for 16:9) only when asked; mastering is on by default. Check the file: duration, resolution, audio stream, loudness (about -14 LUFS, true peak at most -1 dBTP), and a contact sheet of the export.

## Report

The chapters with times, the story in one sentence, counts (clips, cuts, cleanup cuts and seconds removed, graphics and cutaways per minute, cards), loudness before and after, segment scores, credits for stock and music (ask the creator to add them; Subclip appends them when it publishes), what is still weak.
