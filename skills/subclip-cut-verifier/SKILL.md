---
name: subclip-cut-verifier
description: Check and fix how the cuts of a talking-head, interview or podcast edit sound and how its zooms move, with check_cuts_and_zooms, smooth_dialogue_cuts and smooth_cut_zooms. Covers clicks, level jumps and room-tone holes at dialogue cuts, words said twice or chopped across a join, flash frames, micro crossfades from the clips' own handles, J and L cuts, level matching of one speaker, eased "magic zoom" punch-ins where a shot continues versus instant reframes at scene changes, slow push-ins, and keeping the face framed after a zoom. Use after a rough or summary cut, after any trim or reframe, and before the segment reviews and export.
---

# Subclip Cut Verifier

A summary or rough cut of a conversation is made of many joins. Each one must feel like one continuous recording: the viewer should never hear the join (a click, a jump in level, a hole in the room, a word twice, half a syllable) or see it (a flash frame, the framing jumping on a shot that simply continues). You cannot hear or watch, so measure.

- `check_cuts_and_zooms` (read-only): finds every problem at every cut and every zoom, with time, item ids and a fix.
- `smooth_dialogue_cuts`: crossfades, J-cuts and level matching in one edit.
- `smooth_cut_zooms`: eased zooms where a shot continues ("magic zoom").

`review_segment` runs the verifier on its range and returns `cuts`; `record_segment_review` runs it again and caps the score each error belongs to at 5 (audioMix for sound at a cut, pacing for repeated or chopped words and flash frames, visualQuality for zooms and faces), so a segment with these problems cannot pass.

## Join kinds

| Kind | What it is | Sound | Picture |
|---|---|---|---|
| `continuous` | the next clip starts where the previous one stopped in the same file (a split) | one take: no fade at all (a fade would dip the voice), one volume on both halves | the framing may change only by easing |
| `jump` | same file, a little of the take removed (under 3 s) | 20 to 40 ms crossfade from the handle | ease a punch-in (1.0 to 1.08 to 1.15x) to hide the jump; no instant reframe |
| `scene` | another file, another part of the talk, a reordered piece | crossfade; a J or L cut if it helps the flow | an instant reframe is fine here (and only here, or for one deliberate punchline) |

## The codes

| Code | Severity | Fix |
|---|---|---|
| `click-at-cut` | error | `smooth_dialogue_cuts` (overlapping crossfade); or move the cut into a pause |
| `level-jump` | error over 6 dB (same speaker), warning over 4; inside one take any step of 1 dB or more | `smooth_dialogue_cuts` with `levelMatch` (default on) |
| `room-tone-dropout` | error over 80 ms | crossfade instead of a dip; close the gap |
| `cut-mid-phoneme` | warning | move the out-point to the word end or into the breath (`trim_media_item`) |
| `cut-mid-word` | error | trim to the word boundary |
| `repeated-word` | error | trim the second clip to start after the repeated word (or end the first before it) |
| `repeated-audio` | error | the second clip replays source the first already played: start it later |
| `flash-frame` | error | delete or extend a clip of under three frames; close a one or two frame gap |
| `silence-gap` | warning | close the gap, or cover it with b-roll and room tone |
| `jump-cut-no-reframe` | warning | eased punch-in (`smooth_cut_zooms` `reframeJumpCuts`), b-roll, or another take |
| `abrupt-zoom-continuing-shot` | error | `smooth_cut_zooms` |
| `zoom-too-fast` | error under 0.2 s, warning under 0.33 s | 0.4 to 0.8 s, or an instant cut at a scene change |
| `zoom-linear-easing` | warning | ease-in-out-cubic, ease-in-out-sine or spring |
| `zoom-too-large` | warning over 30 percent | keep zooms subtle |
| `zoom-lands-mid-word` | warning | land the zoom at a word end or in a pause |
| `face-cropped-by-zoom` | error | zoom less, or move the zoom focus (`sourceFocus`) to the face with room above the head |
| `face-lost-after-zoom` | warning | look at the frame (`view_frame`); refocus |

## How the zoom should move (the "magic zoom" rule)

DaVinci Resolve and Premiere editors make talking-head zooms with an eased scale animation (the Magic Zoom / Seamless Zoom macros, Dynamic Zoom with ease in and out, keyframes shaped in the curve editor), not a hard crop on every cut:

- **Smooth punch-in**: 0.4 to 0.8 s (12 to 24 frames at 30 fps), ease-in-out-cubic; `spring` for a soft settle (about 1.5 percent overshoot) or `spring-smooth` for none. Scale 1.0 to 1.08 to 1.15x. Under about 0.3 s a zoom reads as a jolt.
- **Slow push-in**: 3 to 6 percent over 4 s or more, ease-in-out-sine, on long holds (`pushIn`).
- **Hard cut-zoom** (instant): only at a scene change or for one deliberate punchline where the next clip is not a continuation. A change under about 10 percent at a hard cut reads as a mistake.
- Pivot on the face (`sourceFocus`), eyes around the upper third, room above the head. Use zooms sparingly: not on every cut.

`smooth_cut_zooms` plans this for every continuing join: the second clip starts at exactly the framing the first ended on and eases to its own framing, landing at a word end. Generated keyframes (`smooth-zoom-...`) are replaced on every run. The same easings are available on `add_media_keyframe` for hand-made zooms; they play the same in the preview and the export.

## How the sound should join

`smooth_dialogue_cuts` gives every non-continuous cut a micro crossfade (default 30 ms, rounded to whole frames; the export ramps the volume inside each frame, so a one-frame fade is a true crossfade): the outgoing clip fades out over its last frame and the incoming clip's sound starts that frame early from its own handle, fading in under it. Without a handle (a clip that starts at 0 s of its file) it fades in only. `levelMatch` moves every piece of a speaker to that speaker's median level (groups of continuous splits share one gain), within 1.5 dB, by at most 6 dB. `jCuts` lead the next clip's sound under the previous picture by 0.2 to 0.5 s where the previous clip ends on a pause.

It does not move cut points. Words said twice, chopped words and cuts inside a phoneme are trims: `trim_media_item` on the word boundary or the breath (the caption word times say where), then run `smooth_dialogue_cuts` again.

## The loop

1. After the rough or summary cut and the cleanup pass: `smooth_dialogue_cuts`, then `smooth_cut_zooms`.
2. `check_cuts_and_zooms` on the whole timeline (`checkFaces` on for people).
3. Fix every error with its fix. Trims change the joins: run `smooth_dialogue_cuts` and `smooth_cut_zooms` again after them.
4. Run it again until `clean` is true; deal with the warnings that matter.
5. A punch-in moves the face: run `check_text_layout` on the changed ranges (`subclip-layout-verifier`).
6. Segment reviews (`subclip-self-critique`).
7. Look at a few zoom landings with `view_frame` and analyse the sound around a few cuts with `get_audio_analysis` on a short range.

## Caps in the segment reviews

Required for talking-head, interview and podcast edits: no segment passes before `check_cuts_and_zooms` is clean. `record_segment_review` caps at 5 (verdict fix): a click, level jump or room-tone hole at a cut (`audioMix`); a word said twice, a chopped word, repeated audio or a flash frame (`pacing`); an instant zoom on a continuing shot, a zoom under 0.2 s or a face cut by a zoom (`visualQuality`). Score by hand too: a sound effect on an ordinary dialogue cut or a whoosh where nothing moves caps `soundEffects` at 6 (a soft click or quiet shutter for flow transitions, `subclip-sound-mix`); music not ducked under speech or a mix that will not master to -14 LUFS at -1 dBTP caps `audioMix` at 6; a zoom left unverified (no `view_frame` on its landing) is not scored above 7.

## Limits

- Sound checks read the clips' sources at volume and fade settings; music and effects are not part of the cut check (use `get_audio_analysis` for the mix).
- Repeated and chopped words need caption words (transcribe first). Automatic caption times can be off by up to 0.3 s.
- The face check needs a visible face; a head turned away is not found.
