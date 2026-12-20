# Progress Billing & Retainage Calculator

**Live demo: [maplineops-progress-billing.pages.dev](https://maplineops-progress-billing.pages.dev)**

A free, browser-local **AIA-style progress billing (pay application) and retainage calculator** for subcontractors and general contractors. It builds a Schedule of Values, tracks approved change orders, calculates retainage on completed work and stored materials separately, runs automated cross-checks, and prints a clean Application for Payment + Continuation Sheet.

No login, no backend. Your project data stays on your device.

![Progress Billing & Retainage Calculator workbench](docs/desktop-workbench.png)

## Features

- **Project & Application Details**: project, contractor, owner, application number, period, contract date, original contract sum, previous certificates, and separate retainage rates for completed work and stored materials.
- **Approved Change Order Log**: additions and deductions, including negative change orders, rolled into the contract sum to date.
- **Schedule of Values (Continuation Sheet)**: for each line item: previous application, this period, stored materials, total completed & stored, % complete, balance to finish, and retainage, with optional per-line retainage overrides.
- **Application Summary**: lines 1–9, from Original Contract Sum through Current Payment Due and Balance to Finish Including Retainage.
- **Automated Cross-Checks**: Schedule of Values total vs. contract sum (with 1-click sync), summary vs. continuation totals, and over-billing detection when a line exceeds 100% of its scheduled value.
- **Live dashboard**: completion ring, current payment due, total retainage held, and a contract allocation bar.
- **Export & backup**: CSV export, JSON backup/restore, and a US Letter landscape print/PDF layout.

## Screenshots

**Print / PDF preview (US Letter landscape)**

![Printed Application for Payment and Schedule of Values](docs/print-preview.png)

**Mobile layout (390 px wide)**

<img src="docs/mobile.png" alt="Progress Billing and Retainage Calculator on a mobile phone" width="320">

## Engineering highlights

- **Integer-cent math.** All money is stored and calculated as integer cents. Retainage percentages are converted to basis points and rounded half-up with integer arithmetic (`floor((amount × bps + 5000) / 10000)`), which avoids floating-point drift such as `0.1 + 0.2`.
- **Edge cases handled.** Negative change orders, split retainage rates for work vs. stored materials, per-line retainage overrides, over-billing, and Schedule of Values mismatches.
- **Zero backend, single file.** Plain HTML, CSS, and vanilla JavaScript in one `index.html`. No framework and no build step.
- **Local persistence.** Work is saved in the browser's `localStorage` and can be backed up with **Save JSON** or restored with **Load JSON**.
- **Keyboard friendly.** Excel-style `Enter` / `Shift+Enter` moves down or up between Schedule of Values rows.
- **Modern Precision UI.** Shared Mapline Ops design system: Plus Jakarta Sans + JetBrains Mono, rounded elevated cards, and an animated SVG completion ring.
- **Accessible.** WCAG 2.1 AA color contrast, labeled inputs and buttons, visible focus states, and mobile-friendly touch targets.
- **Tested.** Automated browser (Playwright) checks cover rounding and edge-case math, CSV export, JSON backup/restore, console errors, and mobile layout.

## Run locally

```bash
git clone https://github.com/bkeiffer/progress-billing-calculator.git
cd progress-billing-calculator
python3 -m http.server 8000
# open http://localhost:8000
```

No dependencies to install. Any static file server works. Click **Load Sample** to try the built-in sample project.

## Project structure

```
.
├── index.html      # The complete app (markup, styles, logic)
├── robots.txt
├── docs/           # Screenshots used in this README
├── LICENSE
└── README.md
```

## Deployment

Hosted on Cloudflare Pages as a static site. Any static host works the same way.

## More Mapline Ops tools

- [GBP Suspension Triage Tool](https://github.com/bkeiffer/gbp-suspension-triage) ([live demo](https://maplineops-gbp-triage.pages.dev))
- [PDF Bank Statement to CSV & QuickBooks QBO Converter](https://github.com/bkeiffer/pdf-statement-converter) ([live demo](https://maplineops-statement-converter.pages.dev))

## Disclaimer

Mapline Ops is independent and is not affiliated with, endorsed by, or sponsored by the American Institute of Architects (AIA). AIA®, G702®, and G703® are registered trademarks of the American Institute of Architects. This tool produces an AIA-*style* pay application for convenience; always confirm figures and required forms against your contract and with the project owner or architect.

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops
