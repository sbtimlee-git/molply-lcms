# MolPly-LCMS — Agilent `.D` Web Analytical Workbench

- **[Production / Stable App (GitHub Pages)](https://sbtimlee-git.github.io/molply-lcms/)** — Ready-to-use core LC-MS workbench (`UV · TIC · BPC · EIC`, Mass Spectrum, Peak Integration & UV Purity, Method Viewer)
- **[Dev / Preview App (GitHub Pages)](https://sbtimlee-git.github.io/molply-lcms/dev/)** — Staging preview including experimental **Target · Adduct · Isotope** and **Reaction Monitoring · Compare** modules
- Supports **KR / EN** language toggle · **100% Client-Side Browser Processing** (your LC-MS data never leaves your computer)

MolPly-LCMS is an interactive web workbench for visualizing and analyzing **Agilent ChemStation `.D`** LC-MS data (`VWD1A.ch` / `DAD*.ch` + `MSD1.MS` + `acq.txt` / `SAMPLE.XML`) directly in the browser — plus an optional full-stack Python (FastAPI + RDKit + SciPy) + React/Plotly server edition.

---

## Key Features / 주요 기능

- **Zero-Install Client-Side Agilent `.D` Parser** (`index.html` & `dev/index.html`)
  - Drag & drop or upload Agilent sequence `.zip` archives or `.D` folders directly in Chrome/Edge/Safari/Firefox.
  - Native binary decoders for ChemStation `.ch` (v130 / v179 / v181), `.MS` (v2), `acq.txt`, `SAMPLE.XML`, `MSPARMS.txt`, and `RUN.LOG`.
  - **Privacy-first**: all binary parsing and signal processing happen 100% locally in your browser.
- **Bilingual Interface (`KR / EN`)**
  - Instant Korean / English toggle in the top bar with saved preference.
- **Single Run Analysis (`UV · TIC · BPC · EIC` + `Mass Spectrum` + `Major Peak Purity`)** *(Production & Dev)*
  - X-axis synchronized multi-panel chromatograms with baseline correction, smoothing, and **UV ↔ MS tubing delay alignment**.
  - Interactive drag modes: **Zoom**, **Select MS**, **Subtract BG**, and **Integrate** (Auto / Manual Add / Remove Selected / Clear All).
  - Resizable charts, per-chart font scaling, draggable & hideable in-plot labels, `Reset`, global `Ctrl+Z` undo, transparent PNG export & clipboard copy.
  - **Major Peak Purity**: Automatic/manual Major Peak designation, peak inclusion/exclusion for UV Area % purity recalculation, plus in-peak **MS Spectral Homogeneity (Leading / Apex / Tailing co-elution check)** with clickable slice inspection.
- **Target Compound · Adduct Matcher · Isotope Pattern Simulator** *(Dev Preview)*
  - Accepts **Molecular Formula**, **SMILES**, or **Molecular Weight (MW)**.
  - Computes ESI+/ESI- adducts (`[M+H]+`, `[M+Na]+`, `[M+K]+`, `[M+NH4]+`, `[M+ACN+H]+`, `[M+2H]2+`, `[2M+H]+`, `[M-H]-`, `[M+FA-H]-`, `[M+Cl]-`) and checks presence across the run with 1-click **EIC** extraction.
  - Exact elemental convolution **Isotope Pattern Simulator** (`Br`, `Cl`, `C`, `H`, `N`, `O`, `S`, etc.) overlaid against observed MS spectra with Cosine Similarity score.
- **Reaction Monitoring & Multi-Sample Comparison** *(Dev Preview)*
  - **Overlay** and **Stacked** comparisons for `UV`, `TIC`, `BPC`, or `EIC` traces with `0–100%` normalization.
  - Custom RT windows (`SM`, `Product`, `Byproduct`) calculating Area % conversion across injections.
- **Method Viewer & Export** *(Production & Dev)*
  - LC solvent gradient profile chart, instrument parameters, raw `acq.txt` viewer, plus **CSV** peak table, transparent **PNG**, and printable **HTML** report export.

---

## Architecture / 프로젝트 구조

```text
molply-lcms/
├── index.html               # Production (Stable) web app -> https://sbtimlee-git.github.io/molply-lcms/
├── dev/
│   └── index.html           # Dev Preview web app -> https://sbtimlee-git.github.io/molply-lcms/dev/
├── docs/                    # Synced mirrors of index.html & dev/index.html
├── scripts/
│   ├── template_studio.html # Single-source bilingual KR/EN template (Stable + Dev gated)
│   └── build_web.py         # Builds both Stable and Dev editions with synthetic demo dataset
├── backend/                 # Optional FastAPI + SciPy + RDKit server (extensible ParserRegistry)
│   └── app/
│       ├── parsers/         # base.py (extensible interface) & agilent.py
│       ├── analysis/        # chromatogram.py, ms.py, report.py
│       └── main.py
└── frontend/                # Optional React + TypeScript + Plotly.js SPA
```

## Optional Local Server (Python FastAPI + RDKit + React)

```bash
# 1. Backend
cd backend
uv venv .venv && uv pip install --python .venv/bin/python fastapi "uvicorn[standard]" python-multipart numpy scipy rdkit
.venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000

# 2. Frontend (separate terminal)
cd frontend
npm install && npm run dev
```

## License
MIT
