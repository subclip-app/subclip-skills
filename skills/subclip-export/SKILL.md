---
name: subclip-export
description: Configure and run Subclip video or frame exports when container, codec, quality, alpha transparency, output location, timeline range, or rendering in Subclip cloud render matters.
---

# Subclip export

Choose the export from the delivery requirement rather than guessing a container.

## Export inside Subclip only

A project edited in Subclip is exported with Subclip (`export_video`); do not rebuild or re-render it with other tools to get the video out, and do not extract its layer sources or templates for that (Terms of Service 5.2, 6.2; full rules in `subclip-video-editor`). When export reports that a paid plan is needed, tell the creator the monthly and lifetime plans include unlimited exports and call `open_upgrade_page`; never work around the check or enter payment details. The exported file is the creator's to share anywhere.

## Required flow

1. Call `get_export_configuration` when the user has not explicitly chosen a format or when transparency matters.
2. Confirm that the saved project and requested timeline range are valid.
3. Call `export_video` only after the user explicitly asks to export. If they want to see the video first ("show me before you render"), call `open_live_preview`, open the page it returns, and wait for their go-ahead. Never use a HyperFrames or Remotion preview for this.
4. Use the request ID with `get_export_status` when the client is not automatically resumed.

## One shared render queue

Every render in Subclip goes through one queue: the creator's exports, yours, and recording exports. One project render runs at a time (a recording export may run next to it), in the order they were requested.

- Waiting is normal. While other renders are ahead, `get_export_status` reports `state: "queued"` with `queuePosition`; keep waiting (in-app agent runs are resumed automatically). `etaSeconds` appears once the render runs.
- The export renders a snapshot of the project as saved when `export_video` was called. Edits made afterwards, by you or the creator, do not change that file. Export again after further edits.
- Do not start a second export of the same unchanged project. Call `list_render_queue` first: it lists what runs, what waits and the latest finished renders with their files.
- `cancel_job` with the export's request ID cancels it: a queued render is removed, a running one is stopped and its partial file deleted.
- If the app quits or restarts during a render, that render is reported as failed ("The app closed during this render") and a waiting one as canceled; export again.

## Cloud render (when the account has it)

`export_video` with `destination: "cloud"` renders on Subclip cloud render instead of this computer. It is only there when the user's account has it enabled (otherwise the tool answers with an error: use `"local"`). MP4 only, no transparency.

- **When to suggest it** (suggest, never decide): long exports (over about 10 minutes of video), heavy projects (3D layers, WebGL, many HyperFrames layers), a slow or busy computer, a laptop on battery, or when the user wants to keep working while it renders. Short, light exports are fine locally.
- **Always ask the user, never decide for them.** Every cloud export needs `sync` from the user: `just_export` (media uploaded for this render only, deleted 24 h after its last use), `sync_and_export` (the project is first pushed to their cloud sync, their shared project link, then rendered from there) or `use_synced` (only when the project is already synced and up to date: nothing big is uploaded). Sync is never automatic. Without `sync` the tool returns `requiresChoice: "sync"` with the options: ask, then call again.
- **A cloud render of this project already running**: the tool returns `requiresChoice: "running_job"` (with `sameAsRequested` when it is the same saved version and settings). Ask the user: keep it running and start another (`whenRunning: "keep"`), cancel it and start the new one (`"replace"`), or don't start (`"cancel"`).
- **A finished render with the same settings less than 7 days old**: `requiresChoice: "existing_render"`. Ask: use the existing file (`whenFinished: "use"`, no new credits) or render again (`"new"`).
- **Credits**: tell the user that credits are reserved when the render starts; a finished render is charged its actual cost; a render the user cancels is charged the compute it used until the cancel (Cloudflare cost so far, at most the reservation, nothing if it had not started rendering) and the rest is released; a render that fails (or that the app gives up before it starts) is never charged. Choosing "cancel it and start the new one" (`whenRunning: "replace"`) is a cancel too. `tier` sets speed and price (`saver`, `economy`, `standard` default, `fast`; default: the tier the user last exported with). Quality `2k` = 1440p, `4k` = 2160p.
- **Follow it** with `get_export_status` and the returned `cr-...` id (every 15 to 30 seconds is enough): `phase` (uploading, copying, queued, preparing, rendering, stitching, downloading, ready, failed, cancelled, expired), `percent`, `etaSeconds`, `credits` (reserved, charged, released), `link`, `outputExpiresAt`. It runs in the cloud and survives the app closing; the file is downloaded and checked (SHA-256) into the export folder. `cancel_job` with the same id cancels it: the compute used so far is charged and the rest released (`credits.usedSoFar` in the status is the current estimate; say it to the user before canceling).
- **Kept 7 days**: the output and its download link (works on any device where the user is signed in) are kept 7 days after the render finished, then deleted.
- Fonts: the cloud has a fixed font set; for a cloud render prefer the families listed in `subclip-taste`, "Fonts for cloud renders and long videos".

## Missing Remotion elements

If the user reports missing elements in an exported video, identify their owning layer. For an affected Remotion layer, convert it to HyperFrames and match the original design and animation exactly; client-side Remotion export can omit elements visible in preview. Read `subclip-remotion-layer` with `resourcePath: "references/export-recovery.md"`, then `subclip-hyperframes-layer`. Verify the repaired export at the reported timestamps, not just the editor preview.

## Format decisions

- Use `mp4` for ordinary delivery, browser playback, social publishing, and maximum compatibility. It uses H.264 and never preserves alpha.
- Use `webm` for transparent client-rendered video when the destination supports VP9 WebM.
- Use `mkv` for VP9 transparency in production workflows that accept Matroska.
- Use `mov` for ProRes 4444 editing or compositing deliverables. Subclip renders an alpha WebM intermediate and converts it with bundled FFmpeg.
- Use `export_current_frame` for a PNG still at the current playhead.

## Transparency

- Set `transparent=true` only with `webm`, `mkv`, or `mov`.
- First verify that `currentCanvas.alphaAvailable` is true.
- If alpha is required but unavailable, use `set_canvas_background_visibility` to hide the full background track, or use `set_canvas_background` to create a timed transparent segment when only part of the video should expose alpha.
- Never claim that MP4 contains transparency.

## Quality and range

- Default to `1080p` unless the user requests another resolution or the downstream workflow requires 2K/4K.
- Preserve the project aspect ratio at every quality.
- Omit `startTime` and `endTime` for a complete export.
- For a segment, provide both values and a meaningful `outputFileName`.
- Do not include an extension in `outputFileName`; Subclip applies the selected format.

## Output behavior

- Use `outputDirectory` only when the user specifies an absolute destination.
- Otherwise allow Subclip to open its native save picker after rendering.
- Completed video exports are revealed in Finder or Explorer automatically.

## Publish individual clips

If the user requests uploading the generated clips, read `subclip-youtube` (or `subclip-social-media` for other platforms). Use each candidate's saved OUTPUT timeline start/end range with a meaningful filename, preserve the reel, and export sequentially. Publish the resulting files directly with `youtube_upload_file` / `publish_video_file_to_social`, or publish the exact ranges with the segment tools. Do not clone one project per clip, delete other clips, or import/delete exported files in a temporary upload timeline. Obtain an exact per-item or reviewed batch publishing confirmation, including schedule mechanism and timezone, and keep operation/publication IDs for safe resume.

## Credits for stock assets

If the project uses stock music, sound effects, footage or images from Subclip's public libraries, end the export report with the ready-to-paste credits block and tell the creator to add it to the description wherever they post. See `subclip-public-assets`, "Licences and credits".
