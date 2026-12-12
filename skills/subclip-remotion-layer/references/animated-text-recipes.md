# Animated text recipes (house style)

Four small Remotion components for the animated text an edit needs most: a lower third, a number count-up plate, a highlight-word callout and a chapter card. House card (`subclip-taste`, "House text style"): near-black text on a white rounded card sized to its text, one line for plates and labels, a soft spring with no visible bounce. Swap to a near-black card with white text when white does not suit the shot; never a blue or navy card by default. Each follows [authoring-contract.md](authoring-contract.md): one default-exported function, values from `useCurrentFrame()`, copy in props, export-safe CSS only ([client-side-rendering.md](client-side-rendering.md): ordinary shadows are fine, no `z-index`).

Give the item the smallest rectangle in the free area (off the protected head zone, out of the captions' band), verify the font first (Inter here), then run `check_text_layout` and look at the entrance, hold and exit.

Shared card style and entrance (paste into each component):

```tsx
const card = (fontSize: number, fontWeight = 700): React.CSSProperties => ({
  display: 'inline-block', whiteSpace: 'nowrap', background: '#FFFFFF', color: '#111111',
  fontFamily: 'Inter, sans-serif', fontSize, fontWeight, borderRadius: fontSize * 0.3,
  padding: `${fontSize * 0.2}px ${fontSize * 0.4}px`, boxShadow: '0 6px 18px rgba(0,0,0,0.18)',
});
// 0 to 1 entrance that settles without a bounce, and a 1 to 0 exit over the last frames.
const enter = (frame: number, fps: number, delay = 0) => spring({frame: frame - delay, fps, config: {damping: 200}});
const exit = (frame: number, total: number, frames = 8) =>
  interpolate(frame, [total - frames, total - 1], [1, 0], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'});
```

All four import: `import React from 'react'; import {AbsoluteFill, interpolate, spring, useCurrentFrame, useVideoConfig} from 'remotion';`

## Lower third

```tsx
export default function LowerThird({name = 'Ada Lovelace', role = 'Founder, Analytical Co', layerDurationInFrames = 135}: {name?: string; role?: string; layerDurationInFrames?: number}) {
  const frame = useCurrentFrame(); const {fps} = useVideoConfig();
  const a = enter(frame, fps, 3), b = enter(frame, fps, 8), out = exit(frame, layerDurationInFrames);
  return <AbsoluteFill style={{justifyContent: 'flex-end', alignItems: 'flex-start', padding: 8, opacity: out}}>
    <div style={{...card(48), opacity: a, transform: `translateX(${(1 - a) * -40}px)`}}>{name}</div>
    <div style={{...card(30, 500), marginTop: 10, opacity: b, transform: `translateX(${(1 - b) * -30}px)`}}>{role}</div>
  </AbsoluteFill>;
}
```

## Number count-up plate

```tsx
export default function CountUp({value = 1100000, unit = 'clicks a month', layerDurationInFrames = 105}: {value?: number; unit?: string; layerDurationInFrames?: number}) {
  const frame = useCurrentFrame(); const {fps} = useVideoConfig();
  const a = enter(frame, fps), out = exit(frame, layerDurationInFrames);
  const n = interpolate(frame, [4, 4 + fps * 1.2], [0, value], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp', easing: (t) => 1 - Math.pow(1 - t, 3)});
  const shown = n >= 1e6 ? `${(n / 1e6).toFixed(1)}M` : Math.round(n).toLocaleString('en-US');
  const unitIn = interpolate(frame, [fps * 1.3, fps * 1.6], [0, 1], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'});
  return <AbsoluteFill style={{justifyContent: 'center', alignItems: 'flex-start', opacity: out}}>
    <div style={{...card(72), opacity: a, transform: `scale(${0.85 + 0.15 * a})`, transformOrigin: '0% 50%'}}>
      {shown}<span style={{fontWeight: 500, opacity: unitIn}}> {unit}</span>
    </div>
  </AbsoluteFill>;
}
```

## Highlight-word callout

New information only, never the words being spoken. The highlight is drawn behind the word by JSX order.

```tsx
export default function Callout({before = 'Content ranks', highlight = 'before links', layerDurationInFrames = 105}: {before?: string; highlight?: string; layerDurationInFrames?: number}) {
  const frame = useCurrentFrame(); const {fps} = useVideoConfig();
  const a = enter(frame, fps), out = exit(frame, layerDurationInFrames);
  const sweep = interpolate(frame, [fps * 0.5, fps * 1.0], [0, 1], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'});
  return <AbsoluteFill style={{justifyContent: 'center', alignItems: 'flex-start', opacity: out}}>
    <div style={{...card(52, 600), opacity: a, transform: `translateY(${(1 - a) * 24}px)`}}>
      {before}{' '}
      <span style={{position: 'relative', display: 'inline-block'}}>
        <span style={{position: 'absolute', left: -4, right: -4, bottom: 4, height: '0.42em', background: '#FFE27A', borderRadius: 4, transform: `scaleX(${sweep})`, transformOrigin: '0% 50%'}} />
        <span style={{position: 'relative'}}>{highlight}</span>
      </span>
    </div>
  </AbsoluteFill>;
}
```

## Chapter card

Full-frame item on an opaque background (it cuts away from the speaker): `#111111` here, `#FFFFFF` for a light video. Title word by word. Add a soft click on its first frame (`subclip-sound-mix`).

```tsx
export default function ChapterCard({part = 'Part 2', title = 'Then you hit a wall', background = '#111111', layerDurationInFrames = 84}: {part?: string; title?: string; background?: string; layerDurationInFrames?: number}) {
  const frame = useCurrentFrame(); const {fps} = useVideoConfig();
  const out = exit(frame, layerDurationInFrames), p = enter(frame, fps, 3);
  return <AbsoluteFill style={{background, justifyContent: 'center', alignItems: 'center', gap: 28, opacity: out}}>
    <div style={{...card(40, 600), opacity: p, transform: `translateY(${(1 - p) * 20}px)`}}>{part}</div>
    <div style={{...card(96), opacity: enter(frame, fps, 6)}}>
      {title.split(' ').map((word, i) => {
        const w = enter(frame, fps, 8 + i * 3);
        return <span key={i} style={{display: 'inline-block', opacity: w, transform: `translateY(${(1 - w) * 18}px)`}}>{i ? ' ' : ''}{word}</span>;
      })}
    </div>
  </AbsoluteFill>;
}
```
