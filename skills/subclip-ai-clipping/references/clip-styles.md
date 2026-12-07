# Clip styles

The four named clip styles creators pick on subclip.app (free AI Clipping tool, "Pick your clip style") and in the AI Video Clipping setup, each in 9:16 Vertical and 1:1 Square. The three streaming styles (Stream: Face Top, Face Bottom, Face Bubble, 9:16 only, for a face cam inside gameplay or a screen recording) are in [stream-styles.md](stream-styles.md). On the web tool every clip can switch template, caption style, captions and hook text on its own, so one batch can mix styles. When a creator names one, build exactly this look. Every screenshot is the same 10 second Alex Hormozi moment. Open the screenshot for the style and canvas before you build, then compare your frame with `view_frame`.

| Style | Layout mode | CTA | Best for |
| --- | --- | --- | --- |
| Scale to Fit (default) | `fit_canvas` / `default` | no | Slides, demos, any footage where every pixel must stay visible |
| Podcast Face Tracking | `fill_face` | no | One talking head, podcast shot dominated by one speaker, no screen share |
| Customised | `fit_canvas` / `customised` | yes | Landscape footage with a bold hook and a call to action on black |
| Aura Fill | `fit_canvas` / `blurred_background_fill` | yes | Landscape podcasts and talks where black bars would look empty |

## Units

Native media geometry uses canvas width = 1. A 1080 x 1920 canvas is `1 x 1.7778`; a 1080 x 1080 canvas is `1 x 1`. `positionX/positionY` is the item's top-left corner. Text and caption `x/y` are percentages of the canvas (centre of the text). A 16:9 source at full width is `0.5625` tall.

## Screenshots

| | 9:16 | 1:1 |
| --- | --- | --- |
| Scale to Fit | ![](clip-styles/scale-to-fit.jpg) | ![](clip-styles/scale-to-fit-square.jpg) |
| Podcast Face Tracking | ![](clip-styles/face-tracking.jpg) | ![](clip-styles/face-tracking-square.jpg) |
| Customised | ![](clip-styles/customised.jpg) | ![](clip-styles/customised-square.jpg) |
| Aura Fill | ![](clip-styles/aura-fill.jpg) | ![](clip-styles/aura-fill-square.jpg) |

## Geometry

| Style | Canvas | Media items (x, y, width, height) | Hook | Captions | CTA |
| --- | --- | --- | --- | --- | --- |
| Scale to Fit | 9:16 | `0.0778, 0.6514, 0.8444, 0.475`, radius 22 | Montserrat 800, 72 px, y 28%, max width 72% | y 70% | none |
| Scale to Fit | 1:1 | `0.0519, 0.17, 0.8963, 0.5042`, radius 30 | Montserrat 800, 52 px, y 9% | y 80% | none |
| Face Tracking | 9:16 | `0, 0, 1, 1.7778`, cover, focus on face (about `x 0.6`) | Montserrat 800, 78 px, y 14%, strong shadow | y 70% | none |
| Face Tracking | 1:1 | `0, 0, 1, 1`, cover, focus `x 0.62, y 0.45`, no extra zoom | Montserrat 800, 56 px, y 8% | y 80% | none |
| Customised | 9:16 | `0, 0.6076, 1, 0.5625`, radius 0 | Inter 800, 78 px, y 26%, max width 72% | y 70% | Inter 700, 46 px, y 91% |
| Customised | 1:1 | `0, 0.155, 1, 0.5625` | Inter 800, 56 px, y 7.5% | y 80% | Inter 700, 32 px, y 95.5% |
| Aura Fill | 9:16 | background `0, 0, 1, 1.7778` + foreground `0, 0.6076, 1, 0.5625` | Montserrat 800, 78 px, y 26% | y 70% | Montserrat 700, 46 px, y 91% |
| Aura Fill | 1:1 | background `0, 0, 1, 1` + foreground `0, 0.155, 1, 0.5625` | Montserrat 800, 56 px, y 7.5% | y 80% | Montserrat 700, 32 px, y 95.5% |

Captions are the Bold preset (`bold-clean`): 78 px on 9:16, 54 px with max width 92% on 1:1. For Face Tracking the caption `y` in the table is only the starting point: captions move below the face (lowest face edge plus 6%, between 70% and 80%, top anchored), see the face no-caption zone in [selection-and-layout.md](selection-and-layout.md). Hook and CTA are plain white text with a soft black shadow (opacity 55 to 70, blur 12 to 20).

## Tool calls

The calls below build one clip in each style. Replace `P` (project), `F` (file id from `list_editor_assets`), `IN`/`OUT` (source seconds) and `T` (timeline start). Do one call at a time and keep the explicit `projectId`. Captions come from `import_caption_cues_for_media_item` on the audible item, then `apply_dynamic_caption_preset` once per project.

### Scale to Fit, 9:16

```json
[
  {"tool": "place_editor_asset", "args": {"projectId": "P", "kind": "media", "fileId": "F", "startTime": "T"}},
  {"tool": "trim_media_item", "args": {"projectId": "P", "itemId": "<new item>", "sourceStartTime": "IN", "sourceEndTime": "OUT", "timelineStartTime": "T"}},
  {"tool": "update_media_item", "args": {"projectId": "P", "itemId": "<new item>", "fitMode": "cover", "positionX": 0.0778, "positionY": 0.6514, "width": 0.8444, "height": 0.475, "borderRadiusPx": 22, "zIndex": 1}},
  {"tool": "add_text_overlay", "args": {"projectId": "P", "text": "<hook>", "look": "plain", "font": "Montserrat", "fontSize": 72, "startTime": "T", "duration": "<clip length>", "x": 50, "y": 28}},
  {"tool": "update_text_item", "args": {"projectId": "P", "itemId": "<hook item>", "fontWeight": 800, "maxWidthPercent": 72, "lineHeight": 1.08, "textAlign": "center"}},
  {"tool": "update_caption_style", "args": {"projectId": "P", "fontSize": 78, "positionY": 70}}
]
```

### Podcast Face Tracking, 9:16

```json
[
  {"tool": "update_media_item", "args": {"projectId": "P", "itemId": "<item>", "fitMode": "cover", "positionX": 0, "positionY": 0, "width": 1, "height": 1.7778, "focusX": 0.6, "focusY": 0.5, "zIndex": 1}},
  {"tool": "set_media_source_focus", "args": {"projectId": "P", "itemId": "<item>", "x": 0.6, "y": 0.45}},
  {"tool": "add_text_overlay", "args": {"projectId": "P", "text": "<hook>", "look": "plain", "font": "Montserrat", "fontSize": 78, "startTime": "T", "duration": "<clip length>", "x": 50, "y": 14}},
  {"tool": "update_text_item", "args": {"projectId": "P", "itemId": "<hook item>", "fontWeight": 800, "maxWidthPercent": 84, "shadowColor": "#000000", "shadowColorOpacity": 70, "shadowBlur": 20}}
]
```

Check the face on the first, middle and last frame; split at a real shot change and refocus, never animate the crop. For 1:1 use height `1`, focus `0.62, 0.45`, hook 56 px at y 8%.

### Customised, 9:16

```json
[
  {"tool": "update_media_item", "args": {"projectId": "P", "itemId": "<item>", "fitMode": "cover", "positionX": 0, "positionY": 0.6076, "width": 1, "height": 0.5625, "zIndex": 1}},
  {"tool": "add_text_overlay", "args": {"projectId": "P", "text": "<hook>", "look": "plain", "font": "Inter", "fontSize": 78, "startTime": "T", "duration": "<clip length>", "x": 50, "y": 26}},
  {"tool": "update_text_item", "args": {"projectId": "P", "itemId": "<hook item>", "fontWeight": 800, "maxWidthPercent": 72, "letterSpacing": -1, "textAlign": "center"}},
  {"tool": "add_text_overlay", "args": {"projectId": "P", "text": "<CTA, for example Follow for more business lessons>", "look": "plain", "font": "Inter", "fontSize": 46, "startTime": "T", "duration": "<clip length>", "x": 50, "y": 91}},
  {"tool": "update_text_item", "args": {"projectId": "P", "itemId": "<cta item>", "fontWeight": 700, "maxWidthPercent": 86, "textAlign": "center"}}
]
```

### Aura Fill, 9:16

Two copies of the same file and the exact same source range. The background goes first (lower `zIndex`) and is muted.

```json
[
  {"tool": "update_media_item", "args": {"projectId": "P", "itemId": "<background>", "fitMode": "cover", "positionX": 0, "positionY": 0, "width": 1, "height": 1.7778, "blurPx": 34, "brightness": 1.25, "saturate": 1.4, "sourceZoom": 1.3, "muted": true, "zIndex": 0}},
  {"tool": "update_media_item", "args": {"projectId": "P", "itemId": "<foreground>", "fitMode": "cover", "positionX": 0, "positionY": 0.6076, "width": 1, "height": 0.5625, "zIndex": 1}},
  {"tool": "add_text_overlay", "args": {"projectId": "P", "text": "<hook>", "look": "plain", "font": "Montserrat", "fontSize": 78, "startTime": "T", "duration": "<clip length>", "x": 50, "y": 26}},
  {"tool": "add_text_overlay", "args": {"projectId": "P", "text": "<CTA>", "look": "plain", "font": "Montserrat", "fontSize": 46, "startTime": "T", "duration": "<clip length>", "x": 50, "y": 91}}
]
```

Brightness 1.25 suits dark footage like the example; on bright footage use 0.45 to 0.7 so the hook stays readable. For 1:1 use the square row of the geometry table.

## HTML and CSS

The same layouts as HTML, for a HyperFrames or HTML motion layer, a web preview, or a thumbnail. Swap the `aspect-ratio` and the `--*` values for 1:1 from the geometry table.

```html
<div class="clip clip--aura" style="--hook-y:26%; --video-top:34.2%; --caption-y:70%; --cta-y:91%">
  <video class="clip__bg" src="clip.mp4" muted autoplay loop playsinline></video>
  <video class="clip__video" src="clip.mp4" autoplay loop playsinline></video>
  <p class="clip__hook">Your worst person sets the bar</p>
  <p class="clip__caption">that becomes your <b>bar</b></p>
  <p class="clip__cta">Follow for more business lessons</p>
</div>
```

```css
.clip { position: relative; aspect-ratio: 9 / 16; width: 360px; overflow: hidden; background: #000; font-family: Montserrat, Inter, system-ui, sans-serif; color: #fff; }
.clip--square { aspect-ratio: 1 / 1; }
.clip__video { position: absolute; left: 0; top: var(--video-top); width: 100%; aspect-ratio: 16 / 9; object-fit: cover; }
.clip__bg { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; transform: scale(1.3); filter: blur(12px) brightness(1.25) saturate(1.4); }
.clip__hook, .clip__caption, .clip__cta { position: absolute; left: 50%; transform: translate(-50%, -50%); margin: 0; text-align: center; text-shadow: 0 2px 8px rgba(0, 0, 0, 0.55); }
.clip__hook { top: var(--hook-y); width: 84%; font-weight: 800; font-size: 26px; line-height: 1.08; }
.clip__caption { top: var(--caption-y); width: 80%; font-weight: 700; font-size: 26px; line-height: 1.05; letter-spacing: -0.03em; }
.clip__cta { top: var(--cta-y); width: 86%; font-weight: 700; font-size: 15px; }

/* Scale to Fit: inset video with rounded corners, no CTA. */
.clip--fit .clip__video { left: 7.78%; width: 84.44%; border-radius: 7px; }
.clip--fit .clip__bg, .clip--fit .clip__cta { display: none; }
/* Customised: Aura without the blurred background, Inter hook. */
.clip--customised .clip__bg { display: none; }
.clip--customised .clip__hook { font-family: Inter, system-ui, sans-serif; letter-spacing: -0.02em; }
/* Face Tracking: one full-bleed crop centred on the face, no CTA. */
.clip--face .clip__video { top: 0; height: 100%; aspect-ratio: auto; object-position: 60% 50%; }
.clip--face .clip__bg, .clip--face .clip__cta { display: none; }
```

Sizes in the CSS are for a 360 px wide preview (one third of 1080). Multiply by 3 for full resolution.

## Checks for every style

- Exactly one audible copy. Background and duplicate copies are muted.
- Hook, captions and CTA never overlap each other or a face. When a caption page wraps to extra lines, lower the caption size before moving the CTA out of the safe area.
- Look at the first spoken frame, the middle and the last frame with `view_frame` and compare with the screenshot.
- Example videos with sound (9:16): [Scale to Fit](https://subclipweb.subclip.app/tools/ai-clipping/styles/scale-to-fit.mp4?v=4d6e47c7b3), [Podcast Face Tracking](https://subclipweb.subclip.app/tools/ai-clipping/styles/face-tracking.mp4?v=dbd50c93ba), [Customised](https://subclipweb.subclip.app/tools/ai-clipping/styles/customised.mp4?v=807275e183), [Aura Fill](https://subclipweb.subclip.app/tools/ai-clipping/styles/aura-fill.mp4?v=5cfcdd9462). Footage: Alex Hormozi, "If I could start over in business, I'd do this sooner" (clipping allowed by the creator).
