# Enterprise Cyber Risk Dashboard

**A board-ready cyber risk intelligence dashboard built as a single-page, zero-dependency HTML file.**

> Built by [Rafat Yazdani](https://github.com/rafatyazdani) · Cybersecurity & Technology Strategy

[![Mock Data](https://img.shields.io/badge/data-mock%20%2F%20illustrative-f59e0b?style=flat-square)](https://github.com/rafatyazdani/cyber-risk-dashboard)
[![No Build Step](https://img.shields.io/badge/build-none%20required-10b981?style=flat-square)](https://github.com/rafatyazdani/cyber-risk-dashboard)
[![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-3b82f6?style=flat-square)](https://rafatyazdani.github.io/cyber-risk-dashboard)

---

## Live Demo

**[rafatyazdani.github.io/cyber-risk-dashboard](https://rafatyazdani.github.io/cyber-risk-dashboard)**

---

## What This Is

This dashboard demonstrates how a CISO or security strategy lead might present enterprise cyber risk to a board of directors. It covers three industries with distinct risk profiles and deliberately prioritizes fewer, sharper decisions over exhaustive metrics.

The design philosophy: a board member should be able to read the most important signal on this dashboard in under 10 seconds.

---

## What's Inside

The dashboard includes three industry-specific views — Financial Services, Healthcare, and Technology / SaaS — each with:

**Top-line metrics** — Total financial risk exposure (5th–95th percentile range), top risk scenario, average control confidence score, and open critical findings count.

**Risk scenario table** — 8–10 named threat scenarios per industry, each with a likelihood bar, estimated financial loss range, and severity rating. Scenarios are grounded in FAIR (Factor Analysis of Information Risk) methodology.

**Control confidence scores** — 8 capability domains rated by maturity and effectiveness, color-coded red / amber / green.

**Trend charts** — 5-quarter trendlines for both financial exposure and control confidence, showing direction of travel rather than point-in-time snapshots.

**Board recommendation** — A single executive summary note per industry with one prioritized action.

**PDF export** — Renders all three industry panels and triggers the browser print dialog. Best results with "Background graphics" enabled in print settings.

---

## Design Choices

This is intentionally opinionated. A few decisions worth explaining:

**Financial ranges, not single figures.** Risk is not a point estimate. Presenting exposure as "$47M–$112M" is more honest and more defensible than a single number that implies false precision.

**Likelihood bars over heat maps.** Heat maps (High/Medium/Low) are too abstract for budget conversations. Probability percentages tied to named scenarios are actionable.

**Fewer metrics, sharper decisions.** The four top-line metrics were chosen because they answer the three questions a board actually cares about: how exposed are we, how confident are we in our defenses, and what's still open.

**Trendlines over snapshots.** A single quarter's score tells you almost nothing. Direction of travel tells you whether the program is working.

---

## How to Use

**Option 1 — Open locally**

Download `index.html` and open it in any modern browser. No server, no build step, no dependencies to install.

```bash
git clone https://github.com/rafatyazdani/cyber-risk-dashboard.git
open cyber-risk-dashboard/index.html
```

**Option 2 — GitHub Pages**

Fork this repo, then go to **Settings → Pages → Source → Deploy from branch (main / root)** and save. The dashboard will be live at `https://[your-username].github.io/cyber-risk-dashboard` within a minute.

**Option 3 — Netlify Drop**

Drag `index.html` to [app.netlify.com/drop](https://app.netlify.com/drop) for an instant public URL with no account required.

---

## How to Customize

All data lives in the `DATA` object at the top of the `<script>` block in `index.html`. To swap in real or different mock data:

```js
const DATA = {
  fs: {
    metrics: [
      { label: "Total risk exposure", value: "$284M", sub: "5th–95th percentile range", cls: "red" },
      // ...
    ],
    risks: [
      { name: "Ransomware – core banking systems", exposure: "$47M–$112M", prob: 72, sev: "Critical" },
      // ...
    ],
    controls: [
      { name: "Identity & access mgmt", score: 74 },
      // ...
    ],
    trend: {
      labels: ["Q2 '24", "Q3 '24", "Q4 '24", "Q1 '25", "Q2 '25"],
      exposure: [310, 295, 278, 267, 284],
      confidence: [54, 56, 57, 60, 61]
    },
    note: "Your board recommendation here."
  },
  hc: { /* Healthcare */ },
  tech: { /* Technology / SaaS */ }
};
```

To add a fourth industry tab, duplicate any panel entry in `DATA`, add a button to `.industry-switcher`, and add a corresponding `<div id="panel-[id]">` in the HTML.

---

## Technical Stack

| Component | Implementation |
|---|---|
| Framework | Vanilla HTML/CSS/JS — no React, no build tooling |
| Charts | [Chart.js 4.4](https://www.chartjs.org/) via CDN |
| Fonts | [DM Sans + DM Mono](https://fonts.google.com/specimen/DM+Sans) via Google Fonts |
| PDF export | Browser `window.print()` with `@media print` styles |
| Hosting | Any static host — GitHub Pages, Netlify, Vercel, S3 |

The entire dashboard is one file: `index.html`. No `node_modules`, no `package.json`, no webpack config. Download it and it works.

---

## Methodology Notes

Risk scenarios and financial exposure ranges in this dashboard are illustrative and based on publicly available industry benchmarks including the Verizon DBIR, IBM Cost of a Data Breach Report, and FAIR Institute guidance. They are not derived from any real organization's data.

Control confidence scores represent a simplified maturity model for demonstration purposes. In a real deployment, these would be fed from a GRC platform, CSPM tool, or structured self-assessment against NIST CSF or ISO 27001.

---

## Context

This dashboard is one artifact in a broader [Security Strategy Playbook](https://github.com/rafatyazdani/Cloud-Governance) covering:

- How to build a security operating model
- How to design a cloud governance framework
- How to quantify cyber risk
- How to build a security metrics program
- How to design a third-party risk program
- How to align security with business outcomes

---

## License

MIT — use it, fork it, adapt it. Attribution appreciated but not required.

---

## Related artifacts in the portfolio

- This is the **static, single-page board view**. For a **live, multi-client, consultant-operated** version with editable FAIR parameters, PDF export, and unit tests, see [`CRQ-Dashboard`](https://github.com/rafatyazdani/CRQ-Dashboard).
- For the **underlying methodology** (FAIR Monte Carlo notebooks), see [`cyber-risk-quantification`](https://github.com/rafatyazdani/cyber-risk-quantification).
- For **control investment ROI** modelling (which controls earn their cost), see [`cyber-roi-calculator`](https://github.com/rafatyazdani/cyber-roi-calculator).
- For **FinTech-specific** risk and regulatory tail-risk modelling, see [`fintech-security-dashboard`](https://github.com/rafatyazdani/fintech-security-dashboard).

---

**Built by Rafat Yazdani** — CPA · CISSP · CISA · CCSK · AWS Certified
Security Strategy & Cyber Risk Quantification — Accenture Security

> Methodology backbone: **CRQ-F Framework** (Cyber Risk Quantification — Financial). Phase 5 — Board Risk P&L.
> Portfolio overview: [github.com/rafatyazdani](https://github.com/rafatyazdani) — Methodology · Quantification math · Consulting products · Governance & maturity · Operations · Board output.

---

*All data in this dashboard is mock / illustrative. It does not represent any real organization's risk posture.*
