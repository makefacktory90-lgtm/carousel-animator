# carousel-animator

> Animate any Instagram carousel slide into a seamless looping **MP4 1080×1350** with an AI
> coding agent — mix static PNG slides and short looping video slides in one post, no manual
> design per slide.

A **Claude Code / agent skill**. It's an **engine, not a template**: hand it any HTML slide
and animate it on demand, mixing tricks from a palette. Every result is different.

Built with [HyperFrames](https://github.com/heygen-com/hyperframes) (HTML/CSS + GSAP →
headless Chrome → FFmpeg). Rendering is **local and free**.

## Why
Instagram carousels can mix photos and video, and the cover now loops back to slide 1 — a
living cover earns extra views. But hand-animating each slide in After Effects/Canva is slow.
This skill lets you write the slide as HTML and render a deterministic looping MP4.

## Install
```bash
npx skills add makefacktory90-lgtm/carousel-animator
```
Then in your agent: *"animate this cover — add a flip reveal and a pop-art burst"*.

## Requirements
- Node.js 22+
- FFmpeg
- Chrome (system install)

## What's inside
| File | Purpose |
|------|---------|
| `SKILL.md` | Triggers + pipeline (the agent reads this) |
| `reference/effects.md` | Trick palette + seamless-loop rules (with code) |
| `reference/starter.html` | Engine scaffold — copy as your `index.html` |
| `assets/README.md` | How to add your own face cut-out (optional) |

## Trick palette
star-spin · nav-runner · disco flicker · 3D flip (blank shirt or face "mole") · sunglasses
drop · vortex (swirl + suck in) · pop-art "BAM" burst · glitch (RGB split, sparingly).
Extensible — add your own following the loop rules.

## How it renders
```bash
npx --yes hyperframes@latest init my-cover --example blank --non-interactive --skip-skills
# paste your slide into index.html (1080×1350, data-duration="8"), wire tricks
npx --yes hyperframes@latest lint
npx --yes hyperframes@latest render -o my-cover-loop.mp4
```

## License
MIT — see [LICENSE](LICENSE). HyperFrames is Apache-2.0.

---
Made for the **IRA AI** content workflow · [@ira.and.ai](https://instagram.com/ira.and.ai)
