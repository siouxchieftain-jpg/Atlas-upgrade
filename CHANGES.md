# ATLAS — Design System Re-skin: Change Note

The prototype has been re-skinned to the ATLAS design system ("paper and ink")
and several screens were given a structural "discipline" pass. Content, flow,
language, and behaviour are preserved throughout — the changes are visual and
structural (layout, hierarchy, components), never to clinical meaning or copy.

## How the re-skin works (and why it stays lean)

The whole site styles itself through CSS custom properties and a shared set of
component class names in `css/style.css`. The re-skin **keeps every variable
name and class name** and remaps their values/visuals to the design-system
tokens. Because of that:

- `js/nav.js` is **not touched**. All injected chrome (nav, framing rail, the
  one-time intro + FAQ, the per-screen guide, prev/next, language toggle,
  role routing, `#erlend` auto-open) works exactly as before.
- The shipped CSS is hand-written and lean (~37 KB), not the multi-MB kit file.
- Web fonts load via a Google Fonts `@import` with system fallbacks.

## Files changed

| File | Change |
|---|---|
| `css/style.css` | Rewritten to the design-system tokens (paper/ink, slate accent, hairlines, serif headings, uncertainty band, neutral status). Added components: equal-weight outcome selector, definition lists, labelled reference/criteria grids, slate guidance notes, calibration column chart, welcome panel. |
| `index.html` | Welcome page rebuilt as the Register-A full-bleed slate panel: ATLAS wordmark + signature band, "Velkommen./Welcome." display, italic lede, framing block, two large profile cards (badges 1 & 2), subtle wave-line texture (inline SVG, stroke 0.5, opacity 0.07). All strings, `data-en`, links, and disclaimer preserved. Two `#9CA3AF` helper values fixed to an AA token. |
| `gp/1a.html` | Patient-assessment discipline pass: system/guidance asides → cool slate notes; uncertainty types → chips + definition list; specialist criteria → labelled grid. |
| `specialist/2a.html` | Intake-assessment discipline pass: guidance asides → slate notes; received-referral and criteria content given structured layout. |
| `specialist/2b.html` | Feedback composition: outcome control rebuilt as an **equal-weight** selector (selection marked by neutral slate, not a dominating red "Rejected" fill); reason chips use a neutral selected-ring; criteria table → labelled rows; off-system hex (`#6B5D4B`, `#3D5770`, `#F0F0F0`/`#888`) removed. |
| `shared/3a.html` | Calibration trend: ASCII chart replaced with a legible **column chart** (0–100% scale, current month highlighted, feedback months marked, legend) in grey + clay. |

`gp/1b.html`, `gp/1c.html`, `specialist/cases.html`, `gp/cases.html`,
`shared/3b.html`, and `js/nav.js` are unchanged from the source (they already sat
correctly on the new stylesheet).

## Design-system mapping

- **Colour** — paper `#F6F3EC`, raised `#FBF9F3`, sunken `#EFEBE0`; ink `#1F2426`,
  secondary `#4F575C`, muted `#5C6469` (both darkened to pass AA on paper); slate
  accent `#3E5C66` / deep `#2B434B`; hairline rules `#C9C3B5`.
- **Type** — Source Serif 4 (headings), Inter (body/labels/UI), JetBrains Mono
  (IDs, dates, codes, labels). Editorial scale.
- **Components** — cards → kit panels; chips, fields, buttons, badges, notes
  re-expressed; editorial column (880px); 4/8/16/24/32/48 spacing; 4/6/14 radii;
  160 ms motion.
- **Uncertainty band** — the track is the full sage → sand → clay continuum; the
  clinician's position is an ink marker. Honours "positioned, not computed" and
  the no-traffic-light rule.

## Prohibition: no traffic-light semantics

There is no semantic colour layer — no success green, warning amber, or
destructive red anywhere. Status badges are neutral paper pills differentiated by
their (bilingual) label and a small neutral glyph (✓ / ✕ / ○ / …). The outcome
selector marks the chosen option with the neutral slate accent, so Accepted,
Rejected, and Needs-info carry identical visual weight. Reason/uncertainty chips
use muted paper-family tints, not signal colours.

## Accessibility (WCAG AA)

- Body/secondary/muted text tokens pass AA (≥4.5:1) on paper; the kit's faint ink
  is not used for body text.
- Removed the `#888`-on-`#F0F0F0` chips (which failed AA) and the welcome
  `#9CA3AF` helper text.

## Preserved (verified)

Flow (welcome → role worklist → case screens → shared screens); three-patient
worklist with Erlend via `#erlend` (composition auto-expands); the `data-en`
bilingual mechanism with persisted session toggle and correct æ/ø/å; the one-time
intro + FAQ and its rail reopen; the per-screen guide with react-first ordering
("Why we built this" hidden until clicked); role detection/persistence, role tabs,
active state, prev/next; framing and disclaimers; British-English terminology.

## Hosting

Static, multi-page, no build step. Includes `.nojekyll` for GitHub Pages. Drop
these files at the site root. Fonts load from the Google Fonts CDN with system
fallbacks; everything else is local.
