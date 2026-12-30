<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Andrej Visnjic — AVScience Aerospace Engineering Portfolio" src="assets/header-light.svg" width="100%">
</picture>

I am **Andrej Visnjic**, a first-year engineering student at **Virginia Tech** intending to specialize in **Aerospace Engineering**.

Under **AVScience**, I build small, verifiable engineering software focused on atmospheric and flight modeling, aerospace systems margin analysis, and test-data verification. My goal is to pair fundamental aerospace equations and published standards with clean architecture, reproducible benchmarks, and automated testing.

---

### Selected Engineering Work

#### Flagship Software

| Repository | Technical Scope | Stack & Verification |
| --- | --- | --- |
| [**aerospace-toolkit**](https://github.com/avscience/aerospace-toolkit) | Vectorized U.S. Standard Atmosphere, 1976 solver (0–86 km geometric, Table 8 molecular-weight correction), CLI, and interactive 4-panel Matplotlib altitude profiles. Planned foundation for aerodynamics and orbital modules. | Python 3.13, NumPy, Matplotlib, Pytest · Validated against NASA/TM-2005-213659 & PDAS Table 1 · GitHub Actions CI (Ubuntu & Windows) |
| [**MarginLedger**](https://github.com/avscience/MarginLedger) | Git-native civil aerospace mass properties, 3D CoM and 3×3 parallel-axis inertia tensor, multi-mode power & mission battery DoD, revision diff attribution, and AIAA S-120A-inspired CI margin gates with an offline local Studio UI. | Zero-dependency Node.js (>=18), SVG charts, HTML/Markdown reports · Automated unit/CLI/server tests · GitHub Actions CI (Node 20 & 22) |

#### Prototypes & Test-Analysis Showcases

| Repository | Technical Scope | Artifacts Included |
| --- | --- | --- |
| [**ThermoTrace-demo**](https://github.com/avscience/ThermoTrace-demo) | Offline thermal chamber test-run comparison preview highlighting timestamp alignment via linear interpolation, threshold divergence flagging, and logger sampling-gap detection. *(Application source is private; preview uses synthetic data.)* | Synthetic chamber CSV logs, aligned comparison output, UI screenshot, sample PDF report |

> **Earlier Outreach:** [**AV-science**](https://github.com/avscience/AV-science) is an earlier static HTML/CSS science-project hub created prior to focusing this portfolio on aerospace engineering software, alongside educational videos at [youtube.com/@AVScience](https://www.youtube.com/@AVScience).

---

### Engineering Interests & Practice

- **Primary Interests:** Atmospheric and flight modeling, vehicle systems engineering (mass, inertia, and power budgets), instrumentation and thermal/environmental test verification, and numerical methods for aerodynamics and propulsion.
- **Verification Discipline:** Physics and systems modules are checked against primary references (NOAA/NASA/USAF U.S. Standard Atmosphere 1976, NASA Technical Memoranda, ANSI/AIAA S-120A concepts), physical invariants, and automated cross-platform CI rather than relying on unverified scripts.
- **Transparency & Attribution:** Modern AI coding assistants are part of my development workflow for scaffolding, refactoring, and documentation polish. For every repository, I take direct responsibility for the engineering scope, governing equations, reference benchmark selection, verification tests, and documented model limits. All tools here are for educational and preliminary analysis—not flight qualification.

---

### Technical Stack

| Domain | Tools Used Across Public Repositories |
| --- | --- |
| **Scientific Computing** | Python 3.13, NumPy, SciPy, Matplotlib, Pytest, `uv` |
| **Systems & Web Tooling** | JavaScript (ES Modules / Node.js), HTML/CSS, SVG data visualization |
| **Engineering Workflow** | Git, GitHub Actions CI, reproducible synthetic test fixtures, Markdown/LaTeX technical documentation |

---

### Background

- **Education:** B.S. Engineering (First-Year, Intended Aerospace Engineering), Virginia Tech — Blacksburg, VA
- **Outreach:** [YouTube (@AVScience)](https://www.youtube.com/@AVScience)
- **Portfolio Standard:** Each flagship project documents its problem definition, governing references, architecture, verification residuals, and physical limitations.
