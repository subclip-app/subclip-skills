---
name: subclip-rough-cut
description: Build a clean first-draft spoken-video sequence by ordering uploaded clips, conservatively removing dead air from the actual media, transcribing each surviving item, and ripple-cutting standalone filler words such as um, uh, ah, and erm. Use for rough cuts, first assemblies, talking-head cleanup, silence removal from video, or filler-word removal. Do not use for audio-only enhancement or highlight/viral clip selection.
---

# Subclip Rough Cut

Produce an editable first assembly, not a polished social edit. Read [references/workflow.md](references/workflow.md) before analyzing waveforms or making cuts.

## Invariants

- Keep the requested order in one compact media lane 0 with no overlaps or unexplained gaps.
- Cut actual media with `trim_media_item`, `split_timeline_item`, and `delete_timeline_item`; deleting captions alone never cleans video.
- When you already know the keeper ranges (a summary or highlight cut of a long source, a paper edit), place them all with ONE `place_source_ranges` call: `ranges: [{fileId, sourceStartTime, sourceEndTime}, ...]` in story order, no `startTime`, so they pack gaplessly on lane 0. It is all or nothing and one undo step; 57 clips is one call, not 114. Use `place_source_range` for a single clip.
- Treat normalized waveform peaks as boundary evidence, not semantic truth.
- Apply cut ranges latest-to-earliest and re-list after each ripple deletion; IDs and later times may change.
- Preserve MediaPanel sources and original file durations. Do not add polish that was not requested.

## Workflow

1. Inspect the active project and asset inventory; resolve/import every requested source in creator order.
2. Build the compact lane-0 sequence, then perform the conservative waveform silence pass from the reference.
3. Re-list the surviving items. For a source fetched from a link that came with a transcript (`fetch_linked_media` `transcript`), import its cues with `import_caption_cues_for_media_item` and skip recognition for that item. Transcribe each remaining exact `mediaItemId`, sequentially. Follow normal Cloud authorization and local-only-on-request rules; persist pending IDs before each background callback.
4. Derive only high-confidence standalone filler ranges from the saved words, refine them at nearby quiet boundaries, and merge adjacent ranges. `propose_script_cleanup` lists fillers, stutters and restarts (`repeats`: a cut-off word, a word or phrase said twice in a row; the earlier copy is listed) and long pauses; review it, exclude emphasis and real words with `excludeIndexes`, then `apply_script_cleanup`.
5. Split and delete those media ranges latest-to-earliest. Let native ripple deletion remove and shift owned captions; do not delete the same captions separately first.
6. Re-read state, set duration to the final surviving content end, and verify representative joins and the final frame.
7. Update the director brief with ordered sources, transcription mode, removed ranges/count, and uncertain fillers deliberately retained for review.

Favor a slightly human pause over an over-cut, robotic sentence. When confidence is low, leave the interval and identify it for manual review.

## After the rough cut

A rough cut removes what is wrong; it does not choose the story. When the creator wants a finished video, continue with `subclip-story-edit` (take log with last take wins, paper edit before reordering), then `subclip-pacing` and `subclip-sound-mix`. Check pause lengths and dead air with `get_pacing_analysis` (if it is not available in this app version, use `analyze_timeline` and the waveform pass above), and score the result with `subclip-self-critique`.
