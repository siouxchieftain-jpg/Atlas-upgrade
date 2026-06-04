# ATLAS — Concept Prototype (design-system re-skin)

A static, bilingual (Norwegian / English) concept prototype for trust-calibrated
referral support between Norwegian GPs (*fastleger*) and DPS specialists.

This build is the original ATLAS prototype re-skinned to the **ATLAS design
system** ("paper and ink"). Content, flow, and behaviour are unchanged — only the
visual layer differs. See [`CHANGES.md`](./CHANGES.md) for the full change note.

> Concept prototype with fictional data. Imagine it built into DIPS. Judge the
> idea, not the look. **Not for clinical use.**

## Run locally

It is fully static — no build step. Either open `index.html` directly, or serve
the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Host on GitHub Pages

1. Push these files to the repository root (default branch).
2. Repo **Settings → Pages → Source: Deploy from a branch**, branch `main`, folder
   `/ (root)`, Save.
3. The site goes live at `https://<owner>.github.io/<repo>/`.

A `.nojekyll` file is included so Pages serves every file as-is.

## Structure

```
index.html            Welcome / role selection (Register A panel)
css/style.css         Single stylesheet — the design-system layer
js/nav.js             Shared chrome + behaviour (nav, rail, intro/FAQ, guide, toggle, routing)
gp/                   GP screens: cases, 1a, 1b, 1c
specialist/           Specialist screens: cases, 2a, 2b
shared/               Shared screens: 3a (calibration), 3b (dialogue)
CHANGES.md            What changed in the re-skin, and what was preserved
```

Web fonts (Source Serif 4, Inter, JetBrains Mono) load from Google Fonts with
system fallbacks; everything else is local.
