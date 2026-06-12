---
name: carousel-animator
description: >
  Animate any Instagram carousel slide into a seamless looping MP4 (1080×1350)
  with HyperFrames (HTML/CSS + GSAP → headless Chrome → FFmpeg). This is an
  ENGINE, not a fixed template: take any HTML slide and animate it on demand,
  mixing tricks from a palette. Every result is different. Triggers: "animate
  slide", "animate cover", "animated carousel", "make a video slide", "add
  flip / vortex / pop-art / glasses / disco", "remove glitch".
---

# Carousel Animator — an engine, not a template

Take any HTML slide → turn it into a seamless looping **MP4 1080×1350** that mixes
with static PNG slides in one Instagram carousel post. The point is to **edit and
animate on demand**, not to reproduce one fixed look. Pick tricks from the palette
per slide.

## Environment
- Node.js 22+, FFmpeg, and Chrome required. No Docker (cloud render only).
- Run via `npx --yes hyperframes@latest <cmd>` — no global install.
- HyperFrames is Apache-2.0; rendering is local and free.

## Pipeline (each run)
1. **Project.** `npx --yes hyperframes@latest init <name> --example blank --non-interactive --skip-skills`
   (or copy `reference/starter.html` as `index.html`).
2. **Slide.** Paste your HTML slide as the composition body. Size strictly **1080×1350**
   (viewport meta + html/body + `#root data-width/data-height`). Default duration **8s**
   (`data-duration="8"`).
3. **Animate.** Mix selected tricks from `reference/effects.md`. Implementation is a GSAP
   timeline registered on `window.__timelines["main"]`. The engine scaffold (pulse helper,
   `data-kind` dispatcher) lives in `reference/starter.html`.
4. **Face (optional).** For "mole" reveals / sunglasses gags, drop a transparent portrait
   PNG at `assets/face.png` (see `assets/README.md` to make your own). Place it via `<img>`
   on a colored circle.
5. **Lint.** `npx --yes hyperframes@latest lint` → expect 0 errors. The Google-Fonts and
   gsap-studio warnings are non-blocking.
6. **Render.** `npx --yes hyperframes@latest render -o <name>-loop.mp4`. Pull 1–3 frames at
   surprise moments with ffmpeg to preview.

## Critical rules
- **Seamless loop** — see `reference/effects.md` → "Loop rules". In short: continuous
  rotations = integer × 360° over DUR; sines at frequency multiple of `2π/DUR`; pulse
  windows centered inside `[w, DUR−w]`.
- **Determinism** (HyperFrames requirement): no `Math.random()`, `Date.now()`, or network
  fetches in animation logic. Spread phases by index (golden angle 137.5°).
- **Size 1080×1350** is set in three places: meta viewport, html/body, `#root` data-attrs.

## Trick palette
Full catalog with ready code → **`reference/effects.md`**: star-spin, nav-runner, disco
(flicker), flip (blank shirt or face "mole"), glasses (drop-on-nose), vortex (swirl + suck
in), pop-bam (Lichtenstein burst), glitch (RGB split — use sparingly). The palette is
extensible: add stamp, wink, smoke, "TV power-off" etc. on request.

## Output
MP4 1080×1350 H.264. Mix into a carousel: some slides static PNG (screenshot the same
HTML), some MP4. Animate the cover almost always (Instagram loops carousels — the cover
flashes twice), and 1–2 inner slides (keep the rest readable).

---
Built for the **IRA AI** content workflow. Install: `npx skills add makefacktory90-lgtm/carousel-animator`.
