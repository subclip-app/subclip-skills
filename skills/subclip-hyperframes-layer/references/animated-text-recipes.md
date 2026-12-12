# Animated text recipes (house style)

Four small HyperFrames compositions for the animated text a talking-head or summary edit needs most: a lower third, a number count-up plate, a highlight-word callout and a chapter card. All use the house card (`subclip-taste`, "House text style"): near-black text on a white rounded card sized to its text, one line for plates and labels, a smooth settle (`power3.out`), no bounce, no blur on text. Swap to a near-black card with white text when white does not suit the shot; never a blue or navy card by default.

Each recipe is the `body` content, CSS and timeline of the standalone document in [authoring-contract.md](authoring-contract.md) (same `head`, pinned GSAP, paused timeline registered under the composition id). Set `data-width`/`data-height` to the item's box, keep the root transparent, and give the Subclip item the smallest rectangle in the free area of the frame (off the protected head zone, out of the captions' band). Verify the font in the runtime first (Inter here). After adding: `check_text_layout`, then `get_item_contact_sheet` for the entrance, hold and exit.

Shared CSS for every recipe:

```css
html, body { margin: 0; width: 100%; height: 100%; overflow: hidden; background: transparent; }
#scene { position: relative; overflow: hidden; font-family: Inter, sans-serif; }
.card { display: inline-block; width: max-content; white-space: nowrap; background: #fff; color: #111;
  border-radius: 0.3em; padding: 0.2em 0.4em; box-shadow: 0 6px 18px rgba(0,0,0,0.18); }
```

## Lower third (name and role)

Box about 40 x 14 percent of the canvas, bottom-left third above the captions' band or the side the speaker is not on. 4 to 5 s.

```html
<div id="scene" data-composition-id="lower-third" data-start="0" data-duration="4.5" data-width="768" data-height="160">
  <div class="card name" style="position:absolute; left:0; top:0; font-size:48px; font-weight:700;">Ada Lovelace</div>
  <div class="card role" style="position:absolute; left:0; top:88px; font-size:30px; font-weight:500;">Founder, Analytical Co</div>
</div>
<script>
  const v = window.__hfVariables || {};
  if (v.name) document.querySelector('.name').textContent = v.name;
  if (v.role) document.querySelector('.role').textContent = v.role;
  const tl = gsap.timeline({paused: true});
  tl.fromTo('.name', {autoAlpha: 0, x: -40}, {autoAlpha: 1, x: 0, duration: 0.5, ease: 'power3.out'}, 0.1)
    .fromTo('.role', {autoAlpha: 0, x: -30}, {autoAlpha: 1, x: 0, duration: 0.45, ease: 'power3.out'}, 0.25)
    .to(['.role', '.name'], {autoAlpha: 0, x: -20, duration: 0.25, ease: 'power2.in', stagger: 0.05}, 4.1);
  window.__timelines['lower-third'] = tl;
</script>
```

## Number count-up plate

One line, counts from 0 to the real figure while the plate settles; the unit fades in after the count lands. 3 to 4 s.

```html
<div id="scene" data-composition-id="count-up" data-start="0" data-duration="3.5" data-width="640" data-height="140">
  <div class="card plate" style="position:absolute; left:0; top:0; font-size:72px; font-weight:700;">
    <span class="num">0</span><span class="unit" style="font-weight:500;"> clicks a month</span>
  </div>
</div>
<script>
  const v = window.__hfVariables || {};
  const target = Number(v.value ?? 1100000), decimals = Number(v.decimals ?? 0);
  if (v.unit) document.querySelector('.unit').textContent = ' ' + v.unit;
  const num = document.querySelector('.num'), state = {value: 0};
  const fmt = (n) => n >= 1e6 ? (n / 1e6).toFixed(1) + 'M' : n.toLocaleString('en-US', {maximumFractionDigits: decimals});
  const tl = gsap.timeline({paused: true});
  tl.fromTo('.plate', {autoAlpha: 0, scale: 0.85}, {autoAlpha: 1, scale: 1, duration: 0.45, ease: 'power3.out', transformOrigin: '0% 50%'}, 0)
    .fromTo(state, {value: 0}, {value: target, duration: 1.2, ease: 'power2.out', onUpdate: () => { num.textContent = fmt(state.value); }}, 0.15)
    .fromTo('.unit', {autoAlpha: 0}, {autoAlpha: 1, duration: 0.3}, 1.3)
    .to('.plate', {autoAlpha: 0, duration: 0.25, ease: 'power2.in'}, 3.2);
  window.__timelines['count-up'] = tl;
</script>
```

## Highlight-word callout

A short claim with one key word swept by a highlight. New information only, never the words being spoken. 3 to 4 s.

```html
<div id="scene" data-composition-id="callout" data-start="0" data-duration="3.5" data-width="720" data-height="120">
  <div class="card line" style="position:absolute; left:0; top:0; font-size:52px; font-weight:600;">
    Content ranks <span class="key" style="position:relative; display:inline-block;">
      <span class="sweep" style="position:absolute; left:-0.08em; right:-0.08em; bottom:0.08em; height:0.42em; background:#FFE27A; border-radius:0.1em; transform-origin:0% 50%;"></span>
      <span style="position:relative;">before links</span></span>
  </div>
</div>
<script>
  const tl = gsap.timeline({paused: true});
  tl.fromTo('.line', {autoAlpha: 0, y: 24}, {autoAlpha: 1, y: 0, duration: 0.45, ease: 'power3.out'}, 0)
    .fromTo('.sweep', {scaleX: 0}, {scaleX: 1, duration: 0.5, ease: 'power2.inOut'}, 0.5)
    .to('.line', {autoAlpha: 0, y: 12, duration: 0.25, ease: 'power2.in'}, 3.2);
  window.__timelines['callout'] = tl;
</script>
```

The yellow sweep is the one accent; keep it off the card edge and behind the text.

## Chapter card

Full-frame item on an opaque white or near-black background (it cuts away from the speaker). Part label, then the promise word by word. 2 to 3 s, with a soft click on the entrance (`subclip-sound-mix`).

```html
<div id="scene" data-composition-id="chapter" data-start="0" data-duration="2.8" data-width="1920" data-height="1080"
     style="background:#111; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:28px;">
  <div class="card part" style="font-size:40px; font-weight:600;">Part 2</div>
  <div class="card title" style="font-size:96px; font-weight:700;"></div>
</div>
<script>
  const v = window.__hfVariables || {};
  const title = document.querySelector('.title');
  (v.title || 'Then you hit a wall').split(' ').forEach((word, i) => {
    const span = document.createElement('span'); span.className = 'w'; span.style.display = 'inline-block';
    span.textContent = (i ? ' ' : '') + word; title.appendChild(span);
  });
  const tl = gsap.timeline({paused: true});
  tl.fromTo('.part', {autoAlpha: 0, y: 20}, {autoAlpha: 1, y: 0, duration: 0.4, ease: 'power3.out'}, 0.1)
    .fromTo('.title', {autoAlpha: 0, scale: 0.92}, {autoAlpha: 1, scale: 1, duration: 0.5, ease: 'power3.out'}, 0.25)
    .fromTo('.w', {autoAlpha: 0, y: 18}, {autoAlpha: 1, y: 0, duration: 0.35, ease: 'power3.out', stagger: 0.08}, 0.3)
    .to(['.title', '.part'], {autoAlpha: 0, duration: 0.25, ease: 'power2.in'}, 2.5);
  window.__timelines['chapter'] = tl;
</script>
```

Use `#fff` as the background (with the cards' shadow, or `#F2F2F2` cards) when the video is light. Never blue or navy unless the brand asks.
