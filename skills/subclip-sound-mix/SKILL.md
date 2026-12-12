---
name: subclip-sound-mix
description: "Mix and sound-design a Subclip video by the numbers. Loudness targets in LUFS and dB, delivery mastering at export (-14 LUFS, true peak at most -1 dBTP), smooth dialogue cuts (micro crossfades, J and L cuts, level matching), voice against music gap, ducking under speech and lifting in gaps, music whose energy and mood fit what is being said, sound effects placed on visual events from a cue sheet (which sound: a soft click, a camera shutter, a whoosh, or none), silence as a tool, and a fix for every audio issue code from get_audio_analysis and check_cuts_and_zooms. Use after any audio change, when music buries the voice, when a video feels flat or silent, when effects are missing on cuts, and before delivery."
---

# Subclip Sound Mix

You cannot hear. `get_audio_analysis` gives the numbers a listener feels, and `get_audio_timeline_sheet` gives the picture. Measure, fix, measure again. If `get_audio_analysis` is not available in this app version, use the JSON summary and `warnings` of `get_audio_timeline_sheet` (loudness, peaks, voice against music, silences, `cutSync`).

Read `subclip-audio-editing` for the editing tools (`update_audio_item`: volume, fades, pan, trim) and `subclip-music-generation` to make music or effects.

## Targets

| What | Target |
|---|---|
| Whole mix, `mix.integratedLufs` | about -16 LUFS for spoken online video; -14 for music-led shorts |
| True peak, `mix.truePeakDb` | at or under -1 dBTP |
| Voice lane, `lanes.voice.integratedLufs` | -16 to -18 LUFS, steady across speakers (within 2 LU) |
| Music under speech, `speech.segments[].gapDb` | 12 to 18 dB under the voice (use `speech.targetGapDb` when given) |
| Music in gaps longer than 1.5 s | raise 4 to 8 dB, back down 0.3 s before the next word |
| Music alone (intro, outro, montage) | -16 to -18 LUFS |
| Whoosh, riser, transition effects | peaks 6 to 10 dB under the voice peak |
| UI clicks, typing, small foley | peaks 10 to 16 dB under the voice peak |
| Soft mouse click on a "next point" or a card | about 22 to 26 dB under the dialogue level (item volume around 0.05 to 0.1 for a normal click file), under 0.15 s |
| Camera shutter on a still, a screenshot, a freeze or a new chapter card | quieter still: about 24 to 28 dB under the dialogue (item volume around 0.04 to 0.08), trim it to 0.15 to 0.3 s |
| Impact on a reveal | may reach the voice peak, never above -3 dB |
| `overlap.ranges[].headroomDb` | 1 dB or more everywhere |
| `mix.loudnessRangeLu` | 4 to 10 LU; more means the level jumps around |

Reach a loudness target in one call with `normalize_audio_loudness`: `target: "dialogue"` first (default -16 LUFS; video clip sound and voice items, music left alone), then set the music under it, then `target: "mix"` (default -14; pass `targetLufs: -16` for spoken video). It measures with EBU R128, keeps the true peak at or under -1 dBTP, keeps the balance inside the group, and returns before/after. `limitedBy` says when a peak or the volume limit stopped it short. When a few loud transients in some clips stop the whole group (`limitedBy: ["true-peak"]`, typical for a cut made of many clips of one recording), run it again with `perItemPeaks: true`: every clip gets the gain or what its own peak allows, so quiet clips still come up. `dryRun: true` only measures. If the tool is not available in this app version, scale volumes by hand as below.

Volume to dB: multiplying `volume` by 0.7 is about -3 dB, by 0.5 is -6 dB, by 0.35 is -9 dB, by 0.25 is -12 dB. To move a level by N dB, multiply the current volume by 10^(N/20).

## Never bury speech

1. Read `speech.segments[]`. Each has `start`, `end`, `speaker` (when known), `voiceLufs`, `musicLufs`, `gapDb` and `masked`.
2. Every segment with `masked: true` is a defect. Lower the music for that range until `gapDb` reaches the target. Do not raise the voice to win: that leads to clipping.
3. Check each speaker. A guest 4 LU quieter than the host needs their own items raised, not the whole mix.
4. Two voices at once (see `overlap.ranges[].layers`) is a defect unless it is a deliberate L or J cut: mute the duplicate (`set_all_video_audio`, `remove_timeline_audio`).

## Ducking

Music sits low while someone talks and comes up when they stop.

1. Call `duck_audio_under_speech` (one call for every music bed): it takes speech from the captions (or detects it from the dialogue, or your `speechRanges`), merges ranges under 1.5 s apart, and writes volume keyframes on each music item: `duckDb` lower (default 12) from 0.2 s before speech to 0.3 s after, with 0.35 s ramps. Run it again to change the amount (it replaces the old ducking); `remove: true` clears it. No splits needed; the keyframes survive later splits.
2. Without that tool (older app versions): take the speech ranges from `speech.segments[]` and merge any that are less than 1.5 s apart.
3. Then split the music item at those points (`split_timeline_item`) and set each piece's `volume`, with `fadeIn` and `fadeOut` of 0.2 to 0.4 s on the pieces that change level, so there is no step.
4. Do not pump: no duck for a gap under 1.5 s, and a lift of no more than 8 dB.
5. Re-run `get_audio_analysis` with `include: ["speech", "overlap", "issues"]` on the range. All `masked` must be false.

Music boundaries: fade in 0.3 to 1 s unless it starts on a downbeat at 0, fade out 1 to 3 s or end on a downbeat. `music-ends-abruptly` means a missing fade or a cut mid-phrase.

## Music that fits the words

The vibe has to match what is being said. Line the script up against `music.tracks[].sections`:

1. From `get_script`, mark the story beats: hook, explanation, problem, reveal, payoff, call to action.
2. From `sections`, read `energy` per range.
3. Compare. Explanation and detail want `low` or `mid`. A reveal, result or payoff wants a lift to `high`, landing on a downbeat. A serious or sad line under bright `high` energy is a mismatch, and so is a big reveal over a `low` section.
4. Fix: slide the music so a section change meets the reveal (trim the head of the track), swap the track, cut the music to its own sections (split on downbeats and reorder), or drop the music for a line that should land alone.
5. Tempo: 70 to 100 bpm for calm explanation, 100 to 125 for upbeat talk, 120 to 150 for promos and montage. A track faster than the speech feels nervous under a tutorial.
6. Vocals in music fight speech. Under dialogue use instrumental tracks.

Choosing or making it: `get_asset_options` or `search_public_audio` to pick, `generate_music` after a quote (name mood, tempo, instruments, length, "instrumental", and where the lift should come in seconds). Offer choices when the creator has not picked (`subclip-asset-options`).

## Sound effects on visual events

Effects make cuts and graphics feel real. Work from a cue sheet, not by ear.

1. List the events from the picture: `get_pacing_analysis` `scenes` (cuts) and `textItems` starts (text and graphic entrances; if it is not available in this app version, use `analyze_timeline` scenes and item start times), plus UI clicks, typing, transitions, reveals and the end card seen on the contact sheet.
2. Read `sfx.cutSync`: `percentWithSound` and `cutsWithoutSound[]`. Aim for 70 percent or more of the cuts that matter (scene changes, reveals, graphic entrances); ordinary dialogue cuts get no sound. Not every cut needs a sound, and speech-led jump cuts need none.
3. Write the cue sheet before placing anything:

| Time | Event | Sound | Length | Level |
|---|---|---|---|---|
| 0:03.2 | title slides in | soft whoosh | 0.5 s | 8 dB under voice |
| 0:07.9 | button press | UI click | 0.08 s | 12 dB under voice |
| 0:14.0 | reveal | riser into impact | 2 s + 0.6 s | impact near voice peak |

4. Place so the loudest moment lands on the frame: a whoosh starts 0.2 to 0.6 s before the cut, a riser ends on the reveal frame, an impact starts about 0.2 s before its frame, a click lands on the press.
5. Source: `search_public_audio` (source `sfx`) then `import_public_asset_to_timeline`, or `generate_music` with `modelId: "elevenlabs-sound-effects"` after a quote.
6. Vary repeated sounds (different takes, small level changes). Never the same whoosh on every cut. Do not make an effect louder to make it better.
7. Check `sfx.items[]`: every cue exists at its `time` with a sane `peakDb`, and no two effects stack in `overlap.ranges`.

### Which sound, or none

The size of the sound follows the size of the change on screen. Most cuts need no sound at all.

| Moment | Sound | Level and length |
|---|---|---|
| Plain dialogue cut, jump cut, splits of one take | **none** | (smooth the dialogue instead, see "Dialogue cuts") |
| Flow transition or "next point" where nothing flies in: a new list item, a numbered card, a chapter title fading in, a quiet cut to the next topic | **soft mouse click** | 22 to 26 dB under the dialogue, 0.05 to 0.15 s, on the frame the card appears |
| A still, screenshot, quote card, freeze frame, before/after, a "snapshot" of a result | **camera shutter** | the quietest of all: 24 to 28 dB under the dialogue, trimmed to 0.15 to 0.3 s, on the frame the still appears |
| Something actually moves fast: a slide, a swipe, a whip pan, a graphic flying across, a big scene change | **whoosh** (short, soft) | 6 to 10 dB under the voice peak, starting 0.2 to 0.6 s before the frame |
| A reveal or payoff that should land | riser into a soft impact | impact near the voice peak, never above -3 dB |

Rules: a whoosh without motion feels like a cheap template, so default to a click (or nothing) for cards that only appear or fade. Never put the shutter or click under a word the viewer needs (place it in the breath or just before the line). No more than one effect every 8 to 10 s in a talking-head video unless the edit is a fast montage. Vary takes when a sound repeats. Find them with `search_public_audio` (source `sfx`, queries "mouse click soft", "camera shutter", "whoosh soft"); the recorder's click sound is also a soft click.

## Dialogue cuts

A summary or rough cut of a conversation joins many pieces of speech. Each join must sound like one continuous recording: no click, no jump in level, no hole in the room, no word twice, no syllable chopped.

1. Cut on word boundaries or in the breath between words, never mid-phoneme; check that the last word before the cut is not said again after it.
2. `smooth_dialogue_cuts` in one call: a micro crossfade at every cut (default 30 ms, rounded to whole frames; the export ramps the volume inside each frame, so a one-frame fade is a real crossfade). The incoming clip's sound starts one frame early from its own handle and fades in under the outgoing one (an overlapping crossfade, not a dip). Splits of one continuous take get no fade. `levelMatch` (default on) brings every piece of a speaker to that speaker's median level, within 1.5 dB, by at most 6 dB, and keeps the halves of one take on one volume.
3. J and L cuts where they help: let the next speaker's voice start under the end of the previous shot (`jCuts: [{itemId, leadSeconds: 0.2 to 0.5}]`) when the previous clip ends on a pause; this makes a conversation flow. Do not lead into a clip whose handle holds other words.
4. Keep room tone continuous: no gap between dialogue clips (close it, or cover it with room tone at the same level).
5. `check_cuts_and_zooms` after it: `click-at-cut`, `level-jump`, `room-tone-dropout` must be gone; trim what it says for `repeated-word`, `cut-mid-word` and `cut-mid-phoneme` (`trim_media_item`), then run `smooth_dialogue_cuts` again.

## Delivery loudness (export mastering)

`export_video` masters agent exports by default (`masterLoudness: true`): after the render it measures the file, applies one gain to reach -14 LUFS integrated and catches peaks with a 4x oversampled limiter at -1.5 dB (AAC encoding overshoots by up to 0.5 dB), then measures again and corrects if needed, so the delivered file reads about -14 LUFS with true peak at most -1 dBTP. The picture is copied untouched. `get_export_status` reports `loudness.before` and `loudness.after`; quote them in the report. Mix to the targets above first (the mastering is a final level, not a fix for a bad balance), and set `masterLoudness: false` only when the user wants the mix exactly as rendered (a stem for another mixer).

## Silence as a tool

Not every gap is a fault. Cut the music for one beat before a punchline or reveal, or drop to voice alone for a line that matters, then bring the music back on the downbeat. Keep such a gap under 1.5 s or cover it with room tone so it does not read as an error. A `long-silence` issue is a fault only when nothing was meant there.

## Issue code to action

| Code | Action |
|---|---|
| `music-masks-voice` | duck the music for that range to the target gap |
| `voice-too-quiet` | raise the voice items (or that speaker), then re-check peaks |
| `mix-too-loud` | scale music and effects down together; voice last |
| `clipping` | lower the loudest item in that range, not everything |
| `long-silence` | add a bed, room tone or effect, tighten the cut, or keep it on purpose |
| `no-music-under-section` | extend or add a bed, unless the section is meant to be dry |
| `sfx-missing-on-cut` | add a cue from the sheet for cuts that matter; skip plain jump cuts |
| `music-ends-abruptly` | fade out 1 to 3 s or end on a downbeat |
| `click-at-cut`, `room-tone-dropout` (check_cuts_and_zooms) | `smooth_dialogue_cuts` (crossfade from the handle); close timeline gaps |
| `level-jump` (check_cuts_and_zooms) | `smooth_dialogue_cuts` with `levelMatch`; for a continuous take, give both halves one volume |
| `cut-mid-phoneme`, `cut-mid-word`, `repeated-word` | move the cut to the word boundary or breath (`trim_media_item`), then crossfade |

Other codes: read the issue's `suggestion`.

## Report

Tell the creator the numbers: mix loudness, true peak, voice to music gap during speech, who was hard to hear and where, how many cuts carry a sound. Say plainly that loudness and timing are measured and that taste (is this whoosh harsh, does this track feel right) needs their ears.

## Checklist

- Mix near -16 LUFS, true peak at or under -1 dBTP; the export masters it to -14 LUFS / -1 dBTP (check `loudness.after` in `get_export_status`).
- Every dialogue cut crossfaded and level-matched; `check_cuts_and_zooms` has no audio error.
- No `masked` speech segment; every speaker at a similar level.
- Music lifts in gaps and returns before the next word.
- Music energy matches the script beats; lift on the reveal.
- Cue sheet written; effects land on their frames; no repeated whoosh; soft clicks and shutters (quiet, short) for cards and next points, whooshes only with motion, nothing on plain dialogue cuts.
- `get_audio_analysis` run again after the last audio change and its `issues` read.

Cue-sheet method, effect timing and "verify by looking at the sound" adapted from earshot by Leon Lin (MIT), https://github.com/Leonxlnx/earshot.

## Credits

Stock music and effects from `search_public_audio` are cleared for use. Record each one's attribution as you import it and hand the creator the credits block at the end; when Subclip publishes for them, it goes at the end of the description. See `subclip-public-assets`, "Licences and credits".
