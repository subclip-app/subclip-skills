---
name: subclip-taste
description: Art direction that keeps a Subclip video from looking AI-made. Rules for on-screen text (no long dashes, no dot or bullet separators between words, no ellipsis glyph, no sparkle emoji, sentence case, short plain copy, no stock AI phrases), typography, colour, motion, layout and consistency across the video, plus a ban list of generic looks. Uses lint_text_style and requires every finding fixed. Use whenever you write on-screen text, captions, titles or motion graphics, and when the creator says something looks generic, templated or like AI.
---

# Subclip Taste

Viewers spot machine-made work in a second: a long dash in a title, dots between words, a sparkle emoji, a purple gradient, everything fading in. These rules remove those tells. They apply to text overlays, captions, element text and every string inside Remotion, HyperFrames and HTML layers.

A measured creator style or a workspace brand (`subclip-creator-style`, `subclip-workspaces`) decides fonts, colours and voice. These rules still apply on top.

## Lint first, lint last

1. After writing or changing any on-screen text, call `lint_text_style` (whole project, or `startTime` and `endTime` for the range you touched). If `lint_text_style` is not available in this app version, read every text item, caption page and layer string yourself against the table below.
2. Fix every finding. Each has `itemId`, `rule`, `excerpt` and a `suggestion`. Fix text items with `update_text_item`, captions with `update_caption_words`, layer strings with `edit_layer_source` or `update_runtime_layer`.
3. Call it again. The target is zero findings, not fewer.
4. A finding may stay only when the creator's own wording needs it (a brand name, a quoted post, their approved script). Say which and why.

## Text rules

| Rule | Do not | Do |
|---|---|---|
| `em-dash` | a long dash joining two thoughts | two short sentences, or a comma |
| `en-dash-as-pause` | a short dash with spaces as a pause | a comma or a full stop; keep the dash only in number ranges |
| `middle-dot-separator` | dots or bullets between words ("Fast, dot, Simple, dot, Free") | separate lines, a comma list, or one idea per card |
| `ellipsis-char` | the single ellipsis glyph, or trailing dots for drama | finish the sentence |
| `arrow-glyphs` | arrow characters in copy | words ("then", "to"), or a drawn arrow element |
| `sparkle-emoji`, `emoji-heavy` | sparkles, rockets, more than one emoji per card | none by default; one only if the creator uses them |
| `all-title-case-sentence` | Every Word Capitalised In A Sentence | sentence case; capitals for names only |
| `trailing-period-in-title` | a full stop at the end of a title | no end mark on titles and labels |
| `double-space`, `straight-vs-curly-quote-mix` | sloppy spacing, mixed quote styles | one space, one quote style |
| `placeholder-text` | lorem ipsum, "Your text here" | real copy or remove the item |
| `ai-phrases` | "elevate", "unlock", "seamless", "game-changer", "dive into", "in today's fast-paced world", "revolutionise", "effortless", "supercharge" | the plain fact a person would say |

Copy:

- Short. A title is 2 to 6 words. A label is about 4. One line is read in about two seconds.
- Plain. Say what it is and who it is for. One hard fact beats three adjectives. A noun in every heading.
- Use the speaker's own words for text that echoes speech. Do not paraphrase them into marketing language.
- Nothing invented: no made-up numbers, reviews, quotes or customers.
- Buttons and calls to action are a verb and an object ("Start a free trial", "Watch part two").
- Read it aloud. If a person would not say it, rewrite it.

## House text style (default for text you add)

Unless the creator, a measured creator style or a workspace brand says otherwise, every piece of text you add (callouts, labels, number plates, lower thirds, quote cards, chapter and title cards, end-card points) uses one look:

- **Dark text on a white card with rounded corners.** Ink about `#111111` on `#FFFFFF`, no outline, no text shadow. One soft drop shadow under the card at most. When white does not suit the shot, the alternative is a near-black card (`#111111`) with white text; adapt the text colour for contrast. On a white background give white cards a subtle border or shadow, or use light grey (`#F2F2F2`), so they stay visible.
- **No blue by default.** No blue, navy, teal or brand-colour backgrounds for cards, captions, diagrams or motion graphics unless the creator or brand asks: white, or near-black.
- **Plain white canvas by default.** Remotion, HyperFrames and HTML canvases and full-screen graphic backgrounds are plain white (`#FFFFFF`), no tint or gradient (no turquoise, teal, green); near-black only when white does not work.
- **Padding and radius scale with the text**: horizontal padding about 0.4 of the font size, vertical about 0.2, corner radius about 0.3 of the font size. The same ratios on every card in the video.
- **The card hugs the text.** Short plates (a number, a name, a label of a few words) sit on one line, never wrapped onto two or three. If a plate does not fit on one line, shorten the words or lower the size; do not let it wrap. Quotes and sentences may wrap to at most three lines inside a set width (`maxWidthPercent` about 60 on 16:9).
- **How**: `add_text_overlay` makes this card by default (`look: "card"`: white card, dark ink, fitted to the text, padding and radius from the font size). Change size or place with `update_text_item`; `look: "card"` on `update_text_item` turns an existing plain text item into the house card. In HyperFrames, Remotion and HTML layers draw the same card in CSS: `background:#fff; color:#111; border-radius:0.3em; padding:0.2em 0.4em; white-space:nowrap` for plates and labels (see `subclip-motion-graphics`).
- **One accent at most** inside the card (a coloured number, an underline). The card stays white.
- **Animated by default.** Lower thirds, number count-ups, chapter and title cards, callouts, quote cards and key-phrase emphasis go in HyperFrames or Remotion layers with tasteful motion (word-by-word reveal, a springy entrance, a highlight sweep) in this card style; recipes in `subclip-hyperframes-layer` and `subclip-remotion-layer` (references/animated-text-recipes.md). A static text item only for a simple short-lived label.
- **Spoken-word captions** are not cards: bottom-centre (close to the bottom edge: on landscape video the bottom of the caption box sits on the title-safe line (about 5% from the bottom, about 50 px at 1080p) with no empty band under it; on vertical video it sits higher, above the platform UI), small, medium weight (Inter or Archivo at 500 to 600, never black or heavy), one short line, white text with a dark outline or a box that hugs the text (never a bar the frame width). They clear faces by shrinking, then by reframing the footage (`place_captions_off_faces`), and move to the top, a side or a corner only when the user asks.
- The face and focus-element rule below still decides where the card goes. A white card is bright: keep it off the whole head (hair to chin, mouth and neck), and over bright footage give it a soft shadow so its edge reads. Never default a card to the lower middle: that is the captions' band and the chin of a centred talking head. Pick the free area instead.

## Typography

- Text you add uses the house card above unless a brand or creator style replaces it.
- One or two families for the whole video. One for headings, one for body or captions at most.
- A fixed scale, reused: for example on 1920 x 1080, title 84 px, scene heading 60 px, body 28 px. On 1080 x 1920, title 96 px, captions 56 to 72 px. Do not invent a new size per card.
- Two weights are enough; captions medium (500 to 600), headings at most bold (700). No faux bold, no stretched text, no outline plus shadow plus glow together.
- Safe margins: at least 5 percent of the width on each side for 16:9. On vertical video keep text out of the top 10 percent and the bottom 20 percent, where platform buttons sit.
- Line length: 20 to 32 characters a line for captions on vertical, up to 42 on wide. Break lines at phrases, not mid-phrase.
- Confirm the font actually loads in the layer runtime before designing with it. A silent fallback font is a tell.

## Fonts for cloud renders and long videos

Subclip cloud render (`export_video` with `destination: "cloud"`) renders on Linux machines with a fixed set of fonts. **Prefer cloud-available fonts for long or cloud-rendered videos** (and for any video the creator may send to the cloud): then the cloud file looks exactly like the desktop export. Pick the open family itself rather than relying on a stand-in: Archivo Black, not Arial Black; Anton, not Impact; Inter, not SF Pro; EB Garamond, not Garamond or Sabon.

- **Installed in the cloud** (open Google families, the same as the app's font picker): Noto Sans, Noto Serif, Roboto, Roboto Mono, Open Sans, Inter, Inter Tight, Manrope, Montserrat, Raleway, Poppins, Lato, Nunito, Nunito Sans, Quicksand, Source Sans 3 (also answers to "Source Sans Pro"), Source Serif 4, Ubuntu, Lexend Deca, Fira Sans Condensed, Sora, DM Sans, Outfit, Space Grotesk, Work Sans, Epilogue, Plus Jakarta Sans, Barlow, Rubik, Karla, Figtree, Gabarito, Geist, Geist Mono, JetBrains Mono, Google Sans, Archivo Black (the default caption font), Anton, Bebas Neue, Ultra, Cinzel, Cormorant Garamond, EB Garamond, Libre Baskerville, Libre Caslon Text, Playfair Display, Instrument Serif, Bodoni Moda, Gelasio, Jost, Bangers, Fredoka (also answers to "Fredoka One"), Righteous, Bungee, Monoton, Limelight, Story Script, Permanent Marker, Fredericka the Great, Fascinate Inline, Coral Pixels, Caveat, Dancing Script, Pacifico, Satisfy, Comic Relief, Courier Prime, Special Elite, Noto Sans JP, Noto Sans KR, Noto Sans SC, Noto Sans TC, Noto Sans Arabic, Noto Sans Devanagari, Noto Sans Hebrew, Noto Sans Thai; also Liberation Sans/Serif/Mono, Carlito, Caladea, DejaVu and Noto Color Emoji. Edu SA Hand is not installed but loads from Google at render time.
- **Not in the cloud, rendered with a stand-in.** Same metrics (line breaks stay): Arial and Helvetica as Liberation Sans, Times New Roman as Liberation Serif, Courier New as Liberation Mono, Georgia as Gelasio, Comic Sans MS as Comic Relief, Calibri as Carlito, Cambria as Caladea. Look only (widths differ, text can wrap or sit differently): Arial Black as Archivo Black, Impact as Anton, SF Pro / system-ui / -apple-system as Inter, Helvetica Neue as Liberation Sans, Verdana and Tahoma as DejaVu Sans, Trebuchet MS as Noto Sans, Menlo / Monaco / SF Mono / Consolas as DejaVu Sans Mono, Avenir as Nunito Sans, Futura as Jost, Didot and Bodoni 72 as Bodoni Moda, Baskerville as Libre Baskerville, Caslon as Libre Caslon Text, Garamond / Apple Garamond / Sabon as EB Garamond, American Typewriter as Special Elite, Lucida Handwriting and Bradley Hand as Caveat, Brush Script and Snell Roundhand as Pacifico / Dancing Script, Hiragino / PingFang / Yu Gothic / Apple SD Gothic Neo as Noto Sans CJK, komika-axis as Bangers. No stand-in (falls back to Noto Sans): harry-p, dans-disney-ui-regular and any font installed only on the creator's computer.

## Colour

- One system, taken from the workspace brand or the creator's footage: a background (white or near-black by default, never blue or navy), an ink, one accent. Write the hex values once and reuse them in every layer.
- The accent is for one thing per frame.
- No default violet or lavender gradients, no neon on black unless it is the brand, no rainbow text.
- Text contrast against its background of 4.5 to 1 or better. Over busy footage use a solid or blurred plate, not a heavier glow.
- Match graphics to the footage grade. Bright flat cards over moody footage look pasted on.

## Motion

- One hero move per video (two in a long one). Everything else is quiet.
- One easing language: ease out (expo or quart) for entrances, a plain ease in for exits, one overshoot on one hero moment at most.
- Entrances 0.25 to 0.5 s, exits 0.15 to 0.3 s. Then hold still. Text does not wobble, drift or breathe while being read.
- Do not stack effects: not scale plus rotate plus blur plus glow on the same element.
- Nothing lingers. A graphic leaves when its line is over (`subclip-pacing`, text on-screen time).
- Plain cuts between shots unless a transition is the moment. Not a different transition on every cut.
- **Zooms on people ease.** Where the shot continues (a split of one take, a jump cut inside one conversation), never jump the framing instantly: start from the previous framing and ease over 0.4 to 0.8 s (ease-in-out-cubic, or a spring that settles without a visible bounce), subtle 1.0 to 1.08 to 1.15x, landing between words, face kept in frame with room above the head. A slow push-in (3 to 6 percent over several seconds, sine) for long holds. An instant cut-zoom only at a scene change or one deliberate punchline. `smooth_cut_zooms` does it; `check_cuts_and_zooms` checks it.
- **Sound follows motion.** A soft click for a card or a next point that only appears, a quiet camera shutter for a still or screenshot, a whoosh only when something moves fast, nothing on ordinary dialogue cuts (`subclip-sound-mix`, "Which sound, or none").
- Motion has a reason: a cursor presses a button, a number counts to a real figure, a line draws to what it points at.

## Layout

- One idea per scene. If two things compete, make two scenes.
- Equal left and right edges across the whole video. Align to the same grid in every scene.
- Short plates and labels never wrap: one line, card fitted to the text.
- Never cover a face (hair to chin, mouth and neck), the focus element or the captions with text, a card or a graphic; never let two text items overlap (between layers or within one: caption lines, card stacks, diagram labels), and never put two text layers in one zone at once: see "Faces and the focus element stay clear" below for the placement order and checks.
- One graphic at a time unless they are one design.
- Leave empty space. A frame filled edge to edge reads as a template.
- **Keep the main footage full frame.** Shrinking the speaker footage into a rounded inset on a background (side bars) is a last resort, not a default fix for captions or graphics: it makes the video look like a template and the people small. Solve a conflict with the placement order below (smaller, one-line captions that stay bottom-centre, a slight upward reposition or punch-in that keeps the footage full frame, the free area for cards); use an inset or framed layout only where nothing else works, for a short stretch.

## Faces and the focus element stay clear

This is a hard rule for everything you put on screen, whatever made it: **spoken-word captions**, native text layers, callout cards, lower thirds, elements, HTML/CSS motion graphics, Remotion layers, HyperFrames layers and diagrams, stickers and logos.

**When the face part applies.** Only when people or characters are on screen: talking heads, interviews, podcasts, vlogs, acted scenes, animated or illustrated characters, mascots, avatars. A faceless video (screen recording, slides, product shots, maps, pure motion graphics, stock scenery without people) has no face to protect: skip the face part there (a contact sheet is enough to see that). The other rules below (one text layer per zone, no repeats of the spoken words, burned-in captions, nothing clipped) always apply.

**The protected zone of a person is the whole head from the hair to the chin, the mouth and the neck**, ear to ear, plus a margin: not only the eyes and forehead. A card across the mouth or chin is on the face. It holds for every person in the shot, in every frame the item is visible, including after a punch-in zoom or a cut while the item is still up.

**Never place text or a graphic on the focus element** either: the product, the hand doing the action, the UI control being clicked, the chart or number being discussed, the object the narration names.

Where to put a card, plate or graphic, in this order (whitespace first, the person last). Captions do not move: they shrink, then the footage is reframed (see "House text style").

1. **The free area of the frame**: measure where the face and focus are not (the side the speaker is not on, the top band, an empty wall, the band under the chin) and use it. On a centred talking head the top band or a side third is usually free; the band under the chin is often the captions' band.
2. **Shrink or reflow** the text or graphic until it fits that free area (fewer words, two short lines, a narrower diagram).
3. **Move the person, full frame**: nudge the full-frame footage up or punch in slightly with an offset so the face sits higher and the band below is free; the footage still fills the canvas. A split layout or a framed inset only where nothing else works, for a short stretch.
4. **A full-screen card with an opaque background**: cut away from the person entirely.
5. **Last resort, a dim over the person**: even dimmed, no text, box or line may sit on the face. Text between the subject and the background (`subclip-text-behind-subject`) is only for a deliberate look after 1 to 4.

Never solve it by lowering the item's opacity over the face, and never by a backing plate that itself covers the face.

**No text on text, one text layer per zone at a time.** No two text items overlap, between layers or within one. A callout never touches the captions or sits in the same third of the frame at the same moment: keep the captions in place and move the callout, or stagger them in time.

**When captions are on, callouts add NEW information** (a number, a name, a claim, a chapter promise). A card that repeats the words being spoken at that moment is a second copy of the captions: rewrite it or drop it.

**Burned-in captions.** Many sources already have captions or subtitles in the picture. Before you caption, run `detect_burned_in_captions` (and look at the lower third and top of a few frames). If they are there, do not add captions unless the user asked, and keep all added text away from that band.

**Nothing clipped.** Every text box sits fully inside the 5% title-safe margin. Check the captions with two lines, not one: a second line that drops past 95% of the height is cut off on many screens.

**Inside a motion graphic the same rule applies to its own contents.** A graphic has one key element per scene (the product shot, the chart line, the big number, the logo, the screenshot region being discussed). Labels, titles, captions and decorations go beside it, in the reserved margin, or on a callout line pointing at it. A diagram laid over a person counts as text over the face wherever its boxes, titles or connector lines cross the head.

How to check, every time:

1. Before placing: look at the frames across the item's whole time range (`detect_faces`, `get_timeline_contact_sheet` with `times`, or `view_frame`), not one frame. People move and shots change.
2. Decide the free area first, then give the item that area (position and size), then write its content.
3. After placing, for any video with people or characters: captions go through transcribe, `assign_caption_speakers_from_timeline` (several people), `arrange_dynamic_caption_pages` `byPhrase`, framing, `place_captions_off_faces`; then run `check_text_layout` (see `subclip-layout-verifier`) and fix every error until it reports `clean: true`. Eyeballing a contact sheet is not enough here; it has missed text on a chin before. For faceless videos the contact sheet is enough for the face part, but run the verifier for collisions, repeats and clipped text.
4. If any frame shows text or a graphic on the protected zone or on the focus element, it is not done. Move it and check again.

## Consistency

Check across the video, not per card: `get_timeline_contact_sheet` with `at: "layer-starts"`, and `get_item_contact_sheet` for each graphic (if it is not available in this app version, use `get_timeline_contact_sheet` with `times` inside the item). Same fonts, sizes, colours, corner radius, margins, entrance direction and caption style from the first frame to the last. A lower third at 0:10 and one at 2:40 must be the same design.

## Ban list

- Generated images or clips standing in for the real product, person or place when real footage or a capture exists.
- Stock footage passed off as the creator's own product or team.
- A fake dashboard or invented UI where the real product should be shown.
- A redrawn look-alike of a real logo. Use the real file.
- A card that fades in on every scene; motion on everything; parallax on text.
- A whoosh on every cut or transition, or a whoosh where nothing moves (`subclip-sound-mix`).
- Captions at the top or in a corner, full-width caption bars, black or heavy caption fonts.
- Blue or navy default cards and diagram backgrounds; speaker footage shrunk into an inset on a background.
- Creator-style presets nobody asked for.
- Glassmorphism panels, floating 3D blobs and gradient orbs as decoration.
- Captions under every image explaining what it shows.
- Emoji as icons. Use a real icon set or the product's own icons.
- Word-by-word captions with a new colour on every word.
- Three exclamation marks, all caps for whole sentences, hashtags on screen.
- A final card that lists five calls to action. One.

## Checklist

- `lint_text_style` returns zero findings, or each remaining one is the creator's own wording.
- Added text uses the house card (dark on white, or white on near-black, rounded, fitted to the text, animated where it helps); short plates on one line; nothing blue by default.
- Captions bottom-centre and low (box bottom on the title-safe line on landscape, no empty band below), small, medium weight, one line, box hugging the text; `place_captions_off_faces` run after framing.
- One or two font families, one size scale, one colour system.
- One hero move; consistent easing; nothing stacked; nothing lingers.
- Text inside safe margins and clear of faces and UI.
- No text, caption or graphic on the protected zone (hair to chin, mouth and neck) or on the focus element in any frame of its range; for people videos `check_text_layout` reports `clean: true`; inside motion graphics, labels sit beside the key element, not on it.
- One text layer per zone at a time; no callout repeating the words being spoken while captions are on; no captions added over burned-in captions; nothing clipped or outside title-safe.
- First and last graphic match.
- Nothing from the ban list on screen.

Adapted for video from taste-skill by Leon Lin (MIT), https://github.com/Leonxlnx/taste-skill, and from the ban list and real-visuals rule of ai-video-editor-cooked by NextWork (MIT), https://github.com/nextwork-projects/ai-video-editor-cooked.
