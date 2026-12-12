# Summary edit recipe: templates and checklists

## Captions file to word cues

YouTube `json3` automatic captions hold one event per line with word pieces (`segs`) and their offsets. A word ends where the next one starts (or at the event end). With your host tools (Python shown; any language works), build `words.json` and a readable transcript:

```python
import json, sys
data = json.load(open(sys.argv[1]))
words = []
for event in data.get("events", []):
    start = event.get("tStartMs", 0)
    for seg in event.get("segs") or []:
        text = seg.get("utf8", "").strip()
        if not text or text == "\n":
            continue
        words.append({"start": start + seg.get("tOffsetMs", 0), "text": text})
for i, word in enumerate(words):
    nxt = words[i + 1]["start"] if i + 1 < len(words) else word["start"] + 400
    word["end"] = min(nxt, word["start"] + 1200)
json.dump(words, open("words.json", "w"))
# readable transcript: a [mm:ss] stamp every 20 words
for i in range(0, len(words), 20):
    chunk = words[i:i + 20]
    m, s = divmod(chunk[0]["start"] // 1000, 60)
    print(f"[{m:02d}:{s:02d}] " + " ".join(w["text"] for w in chunk))
```

The readable transcript is for you (selection and clip boundaries). For the captions you do not need to convert anything: `import_caption_file_for_media_items` reads the `.json3` (or `.vtt`, `.srt`) file itself and captions every clip of the source in one call. Only when you must pass cues by hand, use `import_caption_cues_for_media_item` per clip with one cue per word `{startMs, endMs, text}` in source milliseconds.

Cleaning (never change what was said):

- drop `>>`, `[Music]`, `[Applause]` and similar markers;
- fix names and terms (check the spelling on the tool's or person's own website), numbers as said ("1.1 million");
- sentence capitals and end punctuation where the speaker clearly ends a sentence; commas at clear phrase breaks (these also drive the phrase pages);
- leave fillers and repeats in the captions: the cleanup pass cuts them together with the video.

## Moment log row

```
| 12:19-12:31 | Guest | "the backlink profile is relatively new" | new sites rank on content first | number: domain age | high |
```

## Storyboard row (story card)

```
| 3 | Ch2 Then you hit a wall | "Steady gains on easy terms" | "you'd need links from three sites" | why growth stalls | so what is authority, really? | split shot, count-up plate "12.7M keywords", soft click into card |
```

## Visual beat sheet (one per chapter)

```
| Time | On the word | Change | Tool | Notes |
| 1:02 | "job board" | punch in guest 1.15 | update_media_item scale | face side, plate moves to the free side |
| 1:05 | "Indeed" | screenshot indeed.com as card, 3.5 s | inspect_public_website, import_generated_media_to_timeline | left half, speaker right |
| 1:09 | "1.1 million clicks" | count-up plate "1.1M clicks a month" | HyperFrames layer (count-up recipe) | one line, free area off the head zone (top band on a centred shot), not in the captions' band |
| 1:13 | (new clip) | cut to host wide | timeline order | |
```

Rule of thumb: count the rows per minute. Under 10, add punch-ins and proof; any two rows more than 8 s apart while someone talks is a gap to fill.

## House card settings (16:9, 1920 x 1080)

| Item | Text | Card |
|---|---|---|
| Number plate | 72 to 90 px, weight 700 | white card, count-up in a HyperFrames or Remotion layer (or `add_text_overlay` look `card` for a static one), one line |
| Label or lower third name | 48 to 56 px, weight 700 | white card; role on a second, smaller card below |
| Quote card | 56 to 64 px, weight 700, up to 3 lines | white card, `maxWidthPercent` 60 |
| Chapter card title | 84 to 110 px, weight 700 | white card over a blurred still, or over white or near-black (never blue or navy) |
| Takeaway points | 56 to 64 px | one white card per point, left aligned, same x |

Animate plates, lower thirds and chapter cards in HyperFrames or Remotion layers (`subclip-hyperframes-layer` references/animated-text-recipes.md); `add_text_overlay` (the house card, fitted to the text) for a simple static label, then `update_text_item` only for size, position or `maxWidthPercent`. In HyperFrames or Remotion layers draw the same card: `background:#fff; color:#111; border-radius:0.32em; padding:0.2em 0.42em; white-space:nowrap` for plates and labels.

## Chapter card recipe

1. Background: a moment of the speakers, blurred and darkened (a short media item with a blur effect and lower brightness), or white or near-black (not blue or navy).
2. Title on the house card in the centre: "Part 2" on a smaller card above, the promise below ("Then you hit a wall").
3. 2 to 3 s, with a springy entrance (chapter card recipe in `subclip-hyperframes-layer` references/animated-text-recipes.md). A soft click on the card (a whoosh 0.1 to 0.25 s before it only when it slides or flies in); the music changes section or track under it.
4. All chapter cards share one design; only the words change.

## Counting for the report

- Clips: media items on the main lane.
- Cleanup cuts: `cuts` and `removedSeconds` from `apply_script_cleanup`, plus your `cut_script_words` calls.
- Visual changes per minute: cuts between clips + punch-in changes + graphic and B-roll starts, divided by minutes.
- Loudness before and after: `normalize_audio_loudness` results, or `get_audio_analysis`.
