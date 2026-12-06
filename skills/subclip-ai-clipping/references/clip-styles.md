# Clip styles

The four named clip styles that creators pick on subclip.app (free AI Clipping tool, "Pick your clip style") and in the AI Video Clipping setup. When a creator names one of these styles, build exactly this look. Each screenshot is the same 10 second Alex Hormozi moment in that style, on a 1080 x 1920 canvas. Open the screenshot with your image viewer before building so you match it, then compare your own frame with `view_frame`.

Geometry uses native media units: canvas width = 1, so a 9:16 canvas is 1 wide and 1.7778 tall. Positions are the top-left corner of the item. Text and caption positions are percentages of the canvas.

| Style name | Layout mode | Best for |
| --- | --- | --- |
| Aura Fill | `fit_canvas` with an Aura background (`blurred_background_fill`) | Landscape podcasts, interviews and talks where the whole frame matters and black bars look empty |
| Podcast Face Tracking | `fill_face` | One talking head or a podcast shot dominated by one speaker, no screen sharing |
| Customised | `fit_canvas` (`customised`) | Landscape footage with a bold hook and a call to action on a clean black canvas |
| Scale to Fit | `fit_canvas` (`default`) | Slides, demos and footage where every pixel of the source must stay visible |

## Aura Fill

![Aura Fill](clip-styles/aura-fill.jpg)

The full landscape video sits edge to edge in the middle, on top of a blurred, brightened copy of itself that fills the whole canvas. Hook above the video, captions below it, CTA near the bottom.

- Background copy: same file and exact source range, `fitMode: cover`, full canvas (`0, 0, 1, 1.7778`), `blurPx` about 34, `brightness` about 1.25 on dark footage (0.45 to 0.7 on bright footage), `saturate` about 1.4, `sourceZoom` 1.3, `zIndex` 0, **muted**.
- Foreground copy: `fitMode: cover`, `x 0`, `y 0.6076`, `width 1`, `height 0.5625` (a 16:9 frame, vertically centred), `zIndex` 1, audible.
- Hook: plain text, Montserrat 800, about 78 px, white, soft black shadow, centred at `y 26%`, max width about 84%.
- Captions: Bold preset (`bold-clean`), about 78 px, `y 70%`.
- CTA: plain text, Montserrat 700, about 46 px, white, `y 91%`, for example "Follow for more business lessons".

## Podcast Face Tracking

![Podcast Face Tracking](clip-styles/face-tracking.jpg)

The speaker fills the vertical frame. No black space, no second copy.

- One copy: `fitMode: cover`, full canvas (`0, 0, 1, 1.7778`), `set_media_source_focus` on the face (eyes around the upper third). One stable focus per shot; split only at a real shot or speaker change.
- Hook: the opening Dynamic Caption page carries it by default. A separate hook is allowed only in clear space at the top (`y` about 14%) and must never cover the face.
- Captions: Bold preset, `y 70%`, below the chin.

## Customised

![Customised](clip-styles/customised.jpg)

Edge-to-edge landscape video on the black canvas, with a bold hook above and a CTA at the bottom. Like Aura Fill without the blurred background.

- One copy: `fitMode: cover`, `x 0`, `y 0.6076`, `width 1`, `height 0.5625`, no corner radius.
- Hook: Inter (or SF Pro Display for an Apple-clean look) 800, about 78 px, white, `y 26%`, max width about 72% so it breaks into two even lines.
- Captions: Bold preset, `y 70%`.
- CTA: Inter 700, about 46 px, white, `y 91%`.

## Scale to Fit

![Scale to Fit](clip-styles/scale-to-fit.jpg)

The whole frame stays visible with padding around it and rounded corners. Hook above, captions below, no CTA.

- One copy: `fitMode: cover`, 84 px padding on a 1080 canvas: `x 0.0778`, `y 0.6514`, `width 0.8444`, `height 0.475`, `borderRadiusPx` 22 (30 on a 1:1 canvas, with 56 px padding).
- Hook: Montserrat 800, about 72 px, white, `y 28%`, max width about 72%.
- Captions: Bold preset, `y 70%`.

## Checks for every style

- Exactly one audible copy. Background and duplicate copies are muted.
- Hook, captions and CTA never overlap each other or a face. A three-line caption page must still clear the CTA; lower the caption size before moving the CTA off the safe area.
- Look at the first spoken frame, the middle and the last frame with `view_frame` and compare them with the screenshot above.
- Example videos with sound: [Aura Fill](https://subclipweb.subclip.app/tools/ai-clipping/styles/aura-fill.mp4?v=5cfcdd9462), [Podcast Face Tracking](https://subclipweb.subclip.app/tools/ai-clipping/styles/face-tracking.mp4?v=dbd50c93ba), [Customised](https://subclipweb.subclip.app/tools/ai-clipping/styles/customised.mp4?v=807275e183), [Scale to Fit](https://subclipweb.subclip.app/tools/ai-clipping/styles/scale-to-fit.mp4?v=4d6e47c7b3). Footage: Alex Hormozi, "If I could start over in business, I'd do this sooner" (clipping allowed by the creator).
