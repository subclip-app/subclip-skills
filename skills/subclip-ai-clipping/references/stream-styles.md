# Stream styles (face cam + gameplay or screen)

The four streaming clip styles on subclip.app (free AI Clipping tool and AI Video Clipping setup). They are for sources where a face cam overlay sits inside a gameplay stream or a screen recording: Twitch/Kick/YouTube streams, let's plays, IRL streams with a picture-in-picture cam, coding streams. All four are 9:16 only. For a plain talking head use Podcast Face Tracking; for a tutorial with a presenter outside the screen use the `tutorial` mode in [selection-and-layout.md](selection-and-layout.md). Geometry, captions and headings follow the NeonClipping method (adapted, no NeonClipping code).

Each style places two copies of the same source range: the gameplay copy (audible, owns the captions) and the face cam copy (muted). Both are fixed `cover` panels whose `focusX/focusY` and `sourceZoom` show one region of the source frame.

| Style | Layout id | Canvas split | Captions | Opening heading | Best for |
| --- | --- | --- | --- | --- | --- |
| Stream: Face Top | `stream_face_top` | face cam band on top (face size, default 32% of the height), gameplay below | y 75% | 1.5% under the band | Reaction-first clips: the streamer's face sells the moment (IShowSpeed screaming at a GTA 6 chase, Kai Cenat losing it on stream) |
| Stream: Face Bottom | `stream_face_bottom` | gameplay on top, face cam band below (default 32%) | 6% of the height above the band (y 62% at 32%) | centred at y 13.5% | Gameplay-first clips: the play is the hook and the face is the payoff (a clutch, a speedrun skip, a boss kill) |
| Stream: Face Bubble | `stream_face_bubble` | gameplay fills the canvas, face cam in a round bubble in an upper corner | y 75% | 1.5% under the bubble | Wide action or a busy screen that needs every pixel; screen recordings and coding streams |
| Stream: Face Corner | `stream_face_corner` | gameplay fills the canvas, face cam in a small rectangle in an upper corner | y 75% | 1.5% under the cam | Like the bubble, for a rectangular cam that should keep its shape |

Choosing between them: if the clip's best second is a face (a scream, a laugh, a stare), use Face Top. If it is something on screen, use Face Bottom. If cropping the gameplay into a band would lose the action, use Face Bubble or Face Corner.

**No face cam in a clip.** If face detection inside a clip finds no face cam (no face, or a face in fewer than 20% of the sampled frames, which is a stray detection in the gameplay), do not crop gameplay as a fake face: use Blurred fill (Aura Fill, `fit_canvas` with the blurred background) for that clip and tell the creator ("No face cam found in this clip, using Blurred fill"). The web tool does this per clip; drawing the face cam box by hand brings the stream style back.

## The face panel: whole face, centred, nothing else

The face must be whole and centred in the face panel (band, bubble or corner) in every frame. Never show stream overlays (sub goals, alerts, chat, logos) or gameplay there: the face panel only shows pixels from inside the face cam box.

- Crop around the face centre (from `detect_faces` samples inside the clip), not around the box centre. Without samples, assume the face sits at 45% from the top of the box, centred across.
- Small cam: when the cam cannot fill the panel at the 2.5x cap, show the whole cam at that scale, centred on the face, over a blurred, darkened copy of the same cam crop (a second muted copy behind it, blur about 30 px, brightness about 0.55). Never zoom the crop out to show the frame around the cam. A shorter band comes first when that gives a clean fill.
- Face near the edge of the cam box: never let the face centre come within 10% of a band or corner edge (30% for the bubble). Move the cam inside the panel instead and let the blurred copy fill the gap.
- Verify per clip: run `detect_faces` on the face panel crop (and on the source frames) inside the clip, plus extra frames where the cam moves. Every face box must lie inside the shown crop with its centre in the middle 70% of the panel. If not, rebuild the cam box around the detected face (about 3x the face width, 2.6x its height, face at 45% from the top) and check again. No face in the panel at all: use Blurred fill for that clip.
- A hand-drawn or preset cam box that does not hold the face: tell the creator ("The face is outside the face cam box, adjust it") instead of shipping it.

## Face size

One setting, the face size `f`, from 0.20 to 0.50 (default 0.32), per clip:

- Face Top and Face Bottom: the face band height as a share of the canvas height. The cam box covers the band (overflow trimmed from the sides, or from the top and bottom around the face). The cam is never scaled up more than 2.5x (source px to canvas px): a small cam gets a shorter band, down to 20% of the height, and the gameplay gets the rest.
- Face Corner: the cam width as a share of the canvas width (height 0.9 f).
- Face Bubble: the bubble scales with it (420 px across at 0.32).

On the web tool it is the "Face size" slider in the edit panel's Template tab.

## Geometry (1080 x 1920 canvas, default face size 0.32)

Native media geometry uses canvas width = 1, so the 9:16 canvas is `1 x 1.7778`. Position is the top-left corner. `H` = 1.7778.

| Style | Face cam panel (x, y, width, height) | Gameplay panel | Notes |
| --- | --- | --- | --- |
| Face Top | `0, 0, 1, f*H` = `0, 0, 1, 0.5689` | `0, 0.5689, 1, 1.2089` | no radius, no border |
| Face Bottom | `0, (1-f)*H, 1, f*H` = `0, 1.2089, 1, 0.5689` | `0, 0, 1, 1.2089` | no radius, no border |
| Face Bubble | `0.0444, 0.1759, 0.3889, 0.3889` (left) or `0.5667, 0.1759, 0.3889, 0.3889` (right) | `0, 0, 1, 1.7778` | `borderRadiusPx 210`, `borderWidthPx 8`, `borderColor #FFFFFF`; size scales with `f / 0.32` |
| Face Corner | `0.033, 0.0667, f, 0.9*f` (left) or `1-f-0.033, 0.0667, f, 0.9*f` (right) | `0, 0, 1, 1.7778` | `borderRadiusPx 18`, no border |

The bubble and the corner cam go to the upper corner on the same side as the face cam in the source. The face cam panel is above the gameplay panel (`zIndex 1`, own overlap lane).

**Dark gameplay.** When the gameplay is very dark (horror games; mean luma under about 0.16), lift the gameplay copy only with `brightness` 1.2 to 1.3. Never lift the face cam.

## Opening heading (the hook)

The hook is drawn as an opening heading for the first 8 s (never longer than the clip) in the Box look: white, bold (800), uppercase, on a black rounded box (`backgroundColor #000000`, opacity about 88%, radius about 24 px), at most 90% of the width, 2 to 3 short lines, font size about 64. Place it about 1.5% of the height under the face cam when the cam is at the top (Face Top, Bubble, Corner), otherwise centred at 13.5% of the height. It never covers the face or the captions. The heading text follows the stream heading rules in [selection-and-layout.md](selection-and-layout.md).

## Captions

- At most 4 words per caption page; break after `.`, `?`, `!`, `,`, `;` or `:` once a page has 2 words, and at every pause longer than 0.45 s. A lone last word moves up (4 + 1 becomes 3 + 2).
- A page disappears about 0.8 s after its last word when the next word is far away, so no caption hangs through screaming, game sound or silence. A word stays lit at most about 0.9 s.
- Centre at 75% of the height, or about 6% above the face cam when it sits at the bottom. Inside the platform safe zones: never in the bottom 20% (y at most 80%) and clear of the right 12% (centred, at most 76% wide).
- Caption style: the creator's choice. NeonClipping's GTA Neon look (cyan `#43FFEF` words, hot pink `#FF45A8` spoken word, deep purple `#310C56` outline) is not a Dynamic Captions preset yet; recreate it with `update_caption_style` when asked.

## Choosing the regions

Regions are rectangles in the SOURCE frame, normalized 0 to 1 (`x, y` = top-left corner).

- Face cam region: where the cam overlay sits in the source. On the web tool the creator picks a corner preset (default bottom left, 25% x 25% of the frame) or drags a box over a frame of the video. In the editor, find it with `detect_faces` and the frames themselves (below). Use the cam overlay's own rectangle, not just the face box: include the whole cam so the face is not cropped at the chin.
- Gameplay region: the full frame by default. Narrow it only to drop chrome that adds nothing (stream alerts, a chat box, black bars) or to aim at the action. It may include the cam overlay; it is cropped by the panel's aspect anyway. For Face Top and Face Bottom the gameplay band is wider than tall, so a 16:9 source loses its sides: centre the gameplay region on the action (the car, the crosshair, the player), not on the frame centre.
- Panel math: `sourceZoom` = how much larger than a plain cover fill the region must be to fill the panel, and `focusX/focusY` places the region centre in the panel centre, like `object-position`. A cam that is 25% of the frame needs about `sourceZoom 2` to `4` depending on the panel. The renderer caps `sourceZoom` at 5; for a smaller cam make the item larger than the panel and mask it back with `crop`, never let the zoom cap show the frame around the cam.

### The face cam can move: detect it per clip

The face cam position is not fixed across a stream. Streamers move, resize or hide the cam between scenes, switch scene layouts (gameplay, just chatting, full cam), and a cam can jump mid-clip. So:

- Detect the face region separately for every clip, by sampling frames inside that clip's own source range: `detect_faces` with `from` = clip in, `to` = clip out and `everySeconds` 2 to 3, plus `get_media_contact_sheet` or `view_frame` over the same range to see the overlay edges. Never reuse one region found once for the whole source, and never reuse clip 1's region for clip 2.
- If the samples show the cam in one place for the whole clip, use that one region.
- If the cam moves inside the clip (a scene switch, the streamer drags the cam, the cam goes full screen), split the clip at the frame where it moves and give each part its own face region (and, if needed, its own gameplay region). Keep the split on a hard scene change; do not animate the crop between regions.
- If the cam disappears for part of the clip (full-screen gameplay, a cutscene), switch that part to a single full gameplay panel or Blurred fill, rather than showing an empty or wrong crop. No face cam in the whole clip: Blurred fill for the clip.
- A face box that is far larger than the cam (the streamer fills the frame in a just chatting scene) means the scene is a talking head: use Podcast Face Tracking geometry for that part.
- Check every part with `view_frame` at its first frame, middle and last frame: the face must sit fully inside the face panel, eyes in the upper half of the band, and the gameplay panel must not show a half-cut cam overlay at its edge.

## Tool calls (one clip, Face Top)

Replace `P`, the item ids and the numbers. Place the same file twice over the exact same source range with `place_editor_asset` and `trim_media_item`, then:

```json
[
  {"tool": "detect_faces", "args": {"projectId": "P", "itemId": "<gameplay item>", "from": "IN", "to": "OUT", "everySeconds": 2.5}},
  {"tool": "update_media_item", "args": {"projectId": "P", "itemId": "<gameplay item>", "fitMode": "cover", "positionX": 0, "positionY": 0.5689, "width": 1, "height": 1.2089, "focusX": 0.5, "focusY": 0.5, "sourceZoom": 1, "muted": false, "zIndex": 0}},
  {"tool": "update_media_item", "args": {"projectId": "P", "itemId": "<face cam item>", "fitMode": "cover", "positionX": 0, "positionY": 0, "width": 1, "height": 0.5689, "focusX": 0.05, "focusY": 0.95, "sourceZoom": 3.2, "muted": true, "zIndex": 1}},
  {"tool": "update_caption_style", "args": {"projectId": "P", "positionY": 75}},
  {"tool": "arrange_dynamic_caption_pages", "args": {"projectId": "P", "maxWordsPerPage": 4}},
  {"tool": "add_text_overlay", "args": {"projectId": "P", "text": "<hook>", "startTime": "CLIP_START", "endTime": "CLIP_START + 8"}}
]
```

Then `update_text_item` on the heading for the Box look (white, bold, uppercase, black background about 88% opacity, rounded, max width 90%) at about y 37% (under a 32% band). For Face Bottom swap the two panels' `positionY` (gameplay `0`, face cam `1.2089`), captions at y 62 and the heading at y 13.5. For Face Bubble and Face Corner the gameplay panel is full canvas and the face cam panel uses its row above. When a clip was split because the cam moved, repeat the face cam `update_media_item` per part with that part's focus and zoom. Check the live schemas for the exact argument names.

## References

There are no stream example videos on the CDN yet; build one clip and compare with `view_frame`. Good references for the look and the moment picks: IShowSpeed GTA 6 stream clips, Kai Cenat stream clips, xQc reaction clips. For podcast styles the references are Alex Hormozi and MrBeast podcast clips (see [clip-styles.md](clip-styles.md)).

## Checks

- One audible copy (the gameplay item). The face cam copy is muted.
- Face region found from samples inside this clip, every 2 to 3 seconds; parts split where the cam moved.
- No face cam found in a clip: that clip uses Blurred fill, and the creator is told.
- The face is whole and centred (middle 70%) in its panel on the first, middle and last frame of every part and wherever the cam moves, never scaled up more than 2.5x; `detect_faces` on the panel crop confirms it.
- No overlay, alert, sub goal or gameplay pixel in the face panel; a small cam sits on a blurred copy of itself.
- The heading sits under a top face cam (or at 13.5%) for its 8 s and never covers the face or the captions.
- Captions at 75% (or 6% above a bottom face cam), at most 4 words, and no page hangs through a quiet gap longer than 2 s.
