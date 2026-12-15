# Critique Mo — Pocket Design Critic

**Upload any design and get an instant, honest design-health score.** Critique Mo reads your pixels — contrast, colour harmony, balance, whitespace and focus — and hands back a 0–100 score, a grade, a radar chart, the extracted palette and plain-language fixes. No AI, no server, no taste judgement: just maths, in your browser.

> **Try it:** https://openx-mo.vercel.app/critique-mo/

![Critique Mo — Bold Type poster scores 85/A](screenshot.png)

## What it does

- **Instant critique** — drop in a poster, flyer, UI screenshot or logo (drag & drop or file picker). Analysis runs on a 240×240 copy in your browser; nothing is uploaded anywhere.
- **Five dimensions, each with its own maths** — Contrast (WCAG-style luminance ratio between the darkest and lightest modes), Colour harmony (best-fit colour-wheel scheme: monochromatic / analogous / complementary / triadic / tetradic, with a penalty for too many competing hues), Balance (centre of mass of local-contrast weight, blended with how coherently that weight is organised), Whitespace (share of quiet area), Focus (how strongly one compact region pulls the eye).
- **Overall score + grade** — weighted mix (Contrast 25 · Harmony 25 · Balance 10 · Whitespace 15 · Focus 25), graded S / A / B / C / D, with a one-line verdict.
- **Radar chart + dimension bars** — see at a glance which dimension is dragging the score down.
- **Extracted palette** — the five dominant colours with hex codes; tap a swatch to copy.
- **Plain-language fixes** — every dimension comes with a specific, number-backed tip ("Contrast ratio 3.8:1 — text may fail WCAG AA, needs 4.5:1").
- **Six sample posters, drawn by code** — Bold Type (85/A), Neon Night (89/A), Grid Editorial (87/A), Pastel Minimal (72/B), Sunset Gradient (69/B) and Chaos Collage (56/C). The critic should love the first and scold the last — open the page and it is already critiquing Bold Type.
- **Critique history** — every critique is kept in `localStorage` (free: last 12) with a thumbnail, score and grade; tap one to reload it.
- **Report PNG** — a shareable report card with the artwork, score, radar, palette and fixes (1024px free).

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Upload + analyse any design | ✅ | ✅ |
| 6 sample posters, radar, palette, tips | ✅ | ✅ |
| Report PNG | 1024px | 2048px |
| Critique history | last 12 | unlimited |
| Batch compare (up to 4 designs) | — | ✅ |
| Contrast heatmap overlay | — | ✅ |
| Custom rubric weights | — | ✅ |
| CSV / JSON export, shareable critique links | — | ✅ |

Pro is unlocked with an MGL Pro key. Keys are validated against the Lemon Squeezy test store in this build.

## How to use

1. Open `index.html` — Bold Type is already loaded and scored 85/A.
2. Drop your own image anywhere on the artwork, or pick a sample poster from the ☰ desk.
3. Read the radar: the shortest spoke is the fix that buys the most points.
4. Tap a palette swatch to copy its hex code.
5. Export the report PNG to share the critique with a client or teammate.

## Honest notes

- **Pixel maths, not AI taste.** The scores measure balance, contrast and colour relationships in the pixels. They cannot judge meaning, brand fit, humour or originality — that part is still yours.
- **A high score is not a good design, and a low score is not a bad one.** A deliberately chaotic punk flyer *should* score low on harmony; the critic tells you what the pixels are doing, you decide whether that is what you want.
- **Contrast is measured on a downscaled copy**, so hairline text may read softer than it is. Treat the number as a signal, not a verdict.
- The design, scores and history never leave your browser. There is no server, no tracking, no account.

## Tech

Single-file, zero-dependency, vanilla JS + Canvas 2D. The analysis engine is modular pixel maths on a 240×240 copy (luminance histogram, hue-bucket palette, colour-wheel scheme fit, local-contrast weight map, quiet-block whitespace, cluster-concentration focus); the six sample posters are procedural Canvas 2D drawings, so the demo works with zero uploads.

- English + Traditional Chinese, white / silver / black themes (saved in `localStorage`).
- Works on desktop and iPhone (DPR-aware canvas).

## Support

Built in the open by the [Mountain Grey Lab](https://openx-mo.vercel.app/) series. If Critique Mo saved your poster, you can support the next build:

**[Buy Me a Coffee — @whynotartmoney](https://buymeacoffee.com/whynotartmoney)**

## License

MIT — see [LICENSE](LICENSE).
