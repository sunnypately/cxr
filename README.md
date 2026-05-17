# CXR Reader — Hospital Medicine Edition

A systematic approach to chest radiography, built for the inpatient setting. Designed around the patterns hospitalists actually see on rounds — pneumonia vs CHF, the missed pneumothorax, the silhouette you should have caught, and the differentials that drive imaging decisions.

**Live demo:** https://sunnypately.github.io/cxr-reader/

---

## What's inside

Five tabs, all single-file, no build step, no dependencies beyond Google Fonts:

- **Primer** — Views (PA / AP / lateral / decubitus), technical quality checklist, and the four bedside questions a hospitalist actually needs to answer.
- **Systematic Approach** — Full **ABCDEFGHI** walkthrough: Airway, Bones, Cardiac, Diaphragm, Effusions, Fields, Great vessels, Hila, Instruments.
- **Signs & Patterns** — Silhouette, air bronchogram, Kerley B, cephalization, deep sulcus, Westermark / Hampton's hump, hilum overlay, continuous diaphragm — each illustrated with a side-by-side SVG schematic.
- **Differentials** — Seven head-to-head tables with key-discriminator call-outs: pneumonia vs edema, pneumonia vs atelectasis, pneumonia vs cancer, the LLL whiteout, PTX vs bulla vs skin fold, cardiomegaly vs pericardial effusion vs pectus, ARDS vs cardiogenic edema.
- **Question Bank** — 12 UWorld-style vignettes, each with an embedded labeled SVG, lab table, percentage bar, choice-by-choice explanations, navigator grid, and persistent score tracking.

## Visual grammar (schematics)

Every SVG uses the same color language so the pattern reads instantly:

| Color | Meaning |
|-------|---------|
| **Gold** (`#c9a84c`) | Preserved or normal border, annotation arrow |
| **Red** (`#c75050`) | Lost / pathologic finding |
| **Dashed gold** | Lucent zone / oligemia (e.g. Westermark) |
| **Black branching lines** | Patent airways (air bronchograms) |

Schematics are stylized teaching diagrams, not real DICOM images — they intentionally exaggerate findings so the underlying anatomy is unambiguous.

## Aesthetic

- Background: `#0f0f0f`
- Accent: `#c9a84c` (gold)
- Body: Libre Baskerville (serif)
- Mono / labels: JetBrains Mono
- Dark terminal style, matching the broader `sunnypately` toolset.

---

## Deploy to GitHub Pages

1. Create a new public repo: `cxr-reader`
2. Drop the contents of this folder into the repo root and push.
3. Go to **Settings → Pages → Source → Deploy from a branch → `main` / root** and save.
4. Live in ~30 seconds at `https://sunnypately.github.io/cxr-reader/`.

That's it — no build pipeline, no framework, no Node, no Jekyll config needed.

### One-shot from the command line

```bash
git init
git add .
git commit -m "Initial commit — CXR Reader v1.0"
git branch -M main
git remote add origin git@github.com:sunnypately/cxr-reader.git
git push -u origin main
```

Then enable Pages in repo settings.

## Run locally

No build step. Either:

```bash
# Option 1: Python static server
python3 -m http.server 8080

# Option 2: Just open index.html in your browser
```

## File structure

```
cxr-reader/
├── index.html      # Entire app — single file, self-contained
├── README.md       # This file
├── LICENSE         # MIT
├── .gitignore      # Standard exclusions
└── .nojekyll       # Bypasses Jekyll on GitHub Pages
```

## Browser support

Modern Chrome / Firefox / Safari / Edge. Uses CSS Grid for comparison panels and ES6 in the question bank logic — older browsers won't render the side-by-side comparisons correctly.

## Roadmap

Easy next-iteration ideas:

- Expand to 25–30 questions covering RML pneumonia (the inverse of Q1), miliary TB, NG tube malposition, perihilar mass with collapse, mitral disease (LA enlargement, double density), pulmonary hypertension (large main PA), trapped lung, hemothorax vs effusion.
- "Free-look" gallery tab with all 12 + 16 schematics annotated.
- Toggleable arrows on each question — hide the gold/red labels so you can train yourself to spot the finding before the labels appear.
- LocalStorage to persist quiz progress between sessions.
- Print-friendly stylesheet for handouts.

## Disclaimer

Educational reference only. Not a substitute for clinical judgment, formal radiologist interpretation, or training. Patient management decisions should never be based on this material alone.

## License

MIT — see [LICENSE](LICENSE).

---

**Built for the inpatient setting.**
