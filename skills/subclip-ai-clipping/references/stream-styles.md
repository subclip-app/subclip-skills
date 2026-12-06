# Stream styles (face cam + gameplay or screen)

The three streaming clip styles on subclip.app (free AI Clipping tool and AI Video Clipping setup). They are for sources where a face cam overlay sits inside a gameplay stream or a screen recording: Twitch/Kick/YouTube streams, let's plays, IRL streams with a picture-in-picture cam, coding streams. All three are 9:16 only. For a plain talking head use Podcast Face Tracking; for a tutorial with a presenter outside the screen use the `tutorial` mode in [selection-and-layout.md](selection-and-layout.md).

Each style places two copies of the same source range: the gameplay copy (audible, owns the captions) and the face cam copy (muted). Both are fixed `cover` panels whose `focusX/focusY` and `sourceZoom` show one region of the source frame.

| Style | Layout id | Canvas split | Captions | Best for |
| --- | --- | --- | --- | --- |
| Stream: Face Top | `stream_face_top` | face cam band on the top 40%, gameplay below | on the seam, y 40% | Reaction-first clips: the streamer's face sells the moment (IShowSpeed screaming at a GTA 6 chase, Kai Cenat losing it on stream) |
| Stream: Face Bottom | `stream_face_bottom` | gameplay on the top 60%, face cam band below | on the seam, y 60% | Gameplay-first clips: the play is the hook and the face is the payoff (a clutch, a speedrun skip, a boss kill) |
| Stream: Face Bubble | `stream_face_bubble` | gameplay fills the canvas, face cam in a round bubble in an upper corner | y 68% | Wide action or a busy screen that needs every pixel; small cams; screen recordings and coding streams |

Choosing between them: if the clip's best second is a face (a scream, a laugh, a stare), use Face Top. If it is something on screen, use Face Bottom. If cropping the gameplay into a 60% band would lose the action, or the cam is too small or low quality to fill a 40% band, use Face Bubble.

## Geometry (1080 x 1920 canvas)

Native media geometry uses canvas width = 1, so the 9:16 canvas is `1 x 1.7778`. Position is the top-left corner.

| Style | Face cam panel (x, y, width, height) | Gameplay panel | Notes |
| --- | --- | --- | --- |
| Face Top | `0, 0, 1, 0.7111` | `0, 0.7111, 1, 1.0667` | no radius, no border |
| Face Bottom | `0, 1.0667, 1, 0.7111` | `0, 0, 1, 1.0667` | no radius, no border |
| Face Bubble | `0.0444, 0.1759, 0.3889, 0.3889` (left) or `0.5667, 0.1759, 0.3889, 0.3889` (right) | `0, 0, 1, 1.7778` | `borderRadiusPx 210`, `borderWidthPx 8`, `borderColor #FFFFFF`; the bubble goes to the upper corner on the same side as the face cam in the source |

The face cam panel is above the gameplay panel (`zIndex 1`, own overlap lane). Captions use the chosen Dynamic Captions preset, centred at the caption y of the style, and must not cover the face.

## Choosing the regions

Regions are rectangles in the SOURCE frame, normalized 0 to 1 (`x, y` = top-left corner).

- Face cam region: where the cam overlay sits in the source. On the web tool the creator picks a corner preset (default bottom left, 25% x 25% of the frame) or drags a box over a frame of the video. In the editor, find it with `detect_faces` and the frames themselves (below). Use the cam overlay's own rectangle, not just the face box: include the whole cam so the face is not cropped at the chin.
- Gameplay region: the full frame by default. Narrow it only to drop chrome that adds nothing (stream alerts, a chat box, black bars) or to aim at the action. It may include the cam overlay; it is cropped by the panel's aspect anyway. For Face Top and Face Bottom the gameplay band is wider than tall, so a 16:9 source loses its sides: centre the gameplay region on the action (the car, the crosshair, the player), not on the frame centre.
- Panel math: `sourceZoom` = how much larger than a plain cover fill the region must be to fill the panel (the renderer caps it at 5; past that more of the frame shows), and `focusX/focusY` places the region centre in the panel centre, like `object-position`. A cam that is 25% of the frame needs about `sourceZoom 2` to `4` depending on the panel.

### The face cam can move: detect it per clip

The face cam position is not fixed across a stream. Streamers move, resize or hide the cam between scenes, switch scene layouts (gameplay, just chatting, full cam), and a cam can jump mid-clip. So:

- Detect the face region separately for every clip, by sampling frames inside that clip's own source range: `detect_faces` with `from` = clip in, `to` = clip out and `everySeconds` 2 to 3, plus `get_media_contact_sheet` or `view_frame` over the same range to see the overlay edges. Never reuse one region found once for the whole source, and never reuse clip 1's region for clip 2.
- If the samples show the cam in one place for the whole clip, use that one region.
- If the cam moves inside the clip (a scene switch, the streamer drags the cam, the cam goes full screen), split the clip at the frame where it moves and give each part its own face region (and, if needed, its own gameplay region). Keep the split on a hard scene change; do not animate the crop between regions.
- If the cam disappears for part of the clip (full-screen gameplay, a cutscene), switch that part to a single full gameplay panel or Face Bubble with no bubble, rather than showing an empty or wrong crop.
- A face box that is far larger than the cam (the streamer fills the frame in a just chatting scene) means the scene is a talking head: use Podcast Face Tracking geometry for that part.
- Check every part with `view_frame` at its first frame, middle and last frame: the face must sit fully inside the face panel, eyes in the upper half of the band, and the gameplay panel must not show a half-cut cam overlay at its edge.

## Tool calls (one clip, Face Top)

Replace `P`, the item ids and the numbers. Place the same file twice over the exact same source range with `place_editor_asset` and `trim_media_item`, then:

```json
[
  {"tool": "detect_faces", "args": {"projectId": "P", "itemId": "<gameplay item>", "from": "IN", "to": "OUT", "everySeconds": 2.5}},
  {"tool": "update_media_item", "args": {"projectId": "P", "itemId": "<gameplay item>", "fitMode": "cover", "positionX": 0, "positionY": 0.7111, "width": 1, "height": 1.0667, "focusX": 0.5, "focusY": 0.5, "sourceZoom": 1, "muted": false, "zIndex": 0}},
  {"tool": "update_media_item", "args": {"projectId": "P", "itemId": "<face cam item>", "fitMode": "cover", "positionX": 0, "positionY": 0, "width": 1, "height": 0.7111, "focusX": 0.05, "focusY": 0.95, "sourceZoom": 3.2, "muted": true, "zIndex": 1}},
  {"tool": "update_caption_style", "args": {"projectId": "P", "positionY": 40}}
]
```

For Face Bottom swap the two panels' `positionY` (gameplay `0`, face cam `1.0667`) and use caption y 60. For Face Bubble the gameplay panel is full canvas and the face cam panel uses the bubble row above with its border. When a clip was split because the cam moved, repeat the face cam `update_media_item` per part with that part's focus and zoom.

## References

There are no stream example videos on the CDN yet; build one clip and compare with `view_frame`. Good references for the look and the moment picks: IShowSpeed GTA 6 stream clips, Kai Cenat stream clips, xQc reaction clips. For podcast styles the references are Alex Hormozi and MrBeast podcast clips (see [clip-styles.md](clip-styles.md)).

## Checks

- One audible copy (the gameplay item). The face cam copy is muted.
- Face region found from samples inside this clip, every 2 to 3 seconds; parts split where the cam moved.
- The face is inside its panel on the first, middle and last frame of every part; captions sit on the seam (or y 68% for the bubble) and never cover the face or the key action.
