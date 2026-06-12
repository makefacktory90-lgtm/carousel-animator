# Trick palette + loop rules

A catalog of reusable effects. Mix them SELECTIVELY per slide — not all at once, not as a
fixed layout. Each trick = some CSS + a branch in the GSAP timeline's `onUpdate`. The engine
scaffold (pulse / dispatcher) is in `starter.html`.

## SEAMLESS LOOP RULES (critical — otherwise a jump at the seam)
DUR = duration (usually 8s). Time is driven by `tl.to(proxy,{t:DUR,ease:"none",onUpdate})`.
- **Continuous rotation** = integer number of turns over DUR: `rotate(360 * k * t/DUR)`.
- **Flicker / pulsing** via sine at a frequency multiple of `2π/DUR`:
  `Math.sin(2π*K*t/DUR + phase)`, K integer.
- **One-shot surprise** via `pulse(t, center, width)` (raised cosine: 0 outside window, 1 at
  center). Keep the window center inside `[width/2, DUR-width/2]`.
- **Phase spread** between items — golden angle: `phase = i*2.399963` (rad) or `i*137.50777°`.
- **Determinism:** no `Math.random()`, `Date.now()`. Everything from `t` and index `i`.

```js
function pulse(t,c,w){ const x=(t-c)/(w/2); if(x<=-1||x>=1) return 0; return 0.5*(1+Math.cos(Math.PI*x)); }
```

## Tricks

### star-spin — rotate a logo/asterisk mark
`tl.to("#star",{rotation:360,duration:DUR,ease:"none"},0)`. A subtle "alive" anchor.

### nav-runner — running highlight across tabs/categories
```js
const idx = Math.floor(t/(DUR/N)) % N;
items.forEach((el,j)=> el.classList.toggle('on', j===idx));
```
CSS: `.navitem.on .navdot{ box-shadow:0 0 0 5px rgba(255,255,255,.55); transform:scale(1.25); }`

### disco — flicker (brightness + glow)
```js
const lit=(Math.sin(2*Math.PI*K*t/DUR + i*2.399963)+1)/2;       // K=5
el.style.filter='brightness('+(1+lit*0.45)+')';
el.style.boxShadow = lit>0.6 ? '0 0 '+(lit*28)+'px rgba(230,0,35,'+(lit*0.7)+')' : 'none';
```
Light elements get a weaker amp (~0.1) so text stays readable.

### flip — 3D flip (memory game)
`.flipwrap{perspective:900px}` > `.flipinner{transform-style:preserve-3d}` with two `.face`
(`backface-visibility:hidden`, back = `rotateY(180deg)`).
```js
inner.style.transform = 'rotateY('+(360*t/DUR + phaseDeg)+'deg)';
```
Back-side variants:
- **flip-blank** — clean colored shirt (`<div class="face back c-X"></div>`). No face, no text.
- **flip-face ("mole")** — a portrait on the back (`<img class="facepic" src="assets/face.png">`).
  Use sparingly (too many faces reads cluttered).

### glasses — sunglasses drop onto the nose (pop-art)
CSS `.glasses` (two `.lens` + `.bridge`, absolute, `top` animated).
```js
const p=pulse(t,center,1.7); glasses.style.top=(-46 + 78*p)+'%';
```

### vortex — swirl + suck into a point
```js
const p=pulse(t,center,1.9);
wrap.style.transform='rotate('+(720*p)+'deg) scale('+(1-0.93*p)+')';
wrap.style.filter = p>0.02 ? 'blur('+(p*4)+'px)' : '';
wrap.style.opacity = 1-0.85*p;
```

### pop-bam — pop-art burst (Lichtenstein)
CSS: `.pop` (overlay opacity:0) > `.burst` (clip-path star, yellow) + `.burst.inner2` (red) +
`.bam` (stroked text).
```js
const p=pulse(t,center,1.5);
pop.style.opacity=p; pop.style.transform='scale('+(0.5+0.6*p)+') rotate('+(-10+20*p)+'deg)';
```
Vary the burst text: BAM / POW / WOW / ✦.

### glitch — RGB split (use RARELY)
```js
const s=2+lit*3;
pic.style.filter='grayscale(1) contrast(1.05) drop-shadow('+s+'px 0 rgba(255,0,46,.7)) drop-shadow('+(-s)+'px 0 rgba(0,200,255,.65))';
```

## Extending the palette
Ideas: stamp/slam, wink (eye mask), smoke/splash, "TV power-off" (scaleY→0 + flash),
word-by-word type reveal (one-shot only, not for loops). Implement via the same pulse/sine,
respecting the loop rules.

## Face asset (optional)
Provide a transparent portrait at `assets/face.png` and place `<img class="facepic">` on a
colored circle: `.facepic{width:134%;height:134%;object-fit:cover;object-position:50% 18%}`.
To make one from any photo:
```bash
ffmpeg -y -i PHOTO.jpg -vf "crop=SQUARE:SQUARE:X:Y,scale=1000:1000" /tmp/head.png
npx --yes hyperframes@latest remove-background /tmp/head.png -o assets/face.png
```
Prefer real photos over AI-generated expressions.
