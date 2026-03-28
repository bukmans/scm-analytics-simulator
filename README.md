# SCM Analytics Platform Decision Simulator

An interactive, browser-based decision tool for evaluating Oracle ERP data migration and analytics platform options. Built for SCM leaders and IT teams who need to compare platforms, model costs, and build a business case — without writing a single line of code.

**Live demo:** [bukmans.github.io/scm-analytics-simulator/scm-analytics-simulator.html](https://bukmans.github.io/scm-analytics-simulator/scm-analytics-simulator.html)

---

## What It Does

Many SCM organizations run their analytics on Oracle OTBI — a capable but limited tool that leaves a significant portion of stakeholders underserved. This simulator helps you answer the question:

> *"What is the best analytics platform (or combination of platforms) for our organization, and how do we justify it to leadership?"*

You input your organization's profile — team size, user segments, budget, current satisfaction — and the simulator scores, ranks, and visualizes five platform options across cost, capability, stakeholder coverage, and skills readiness.

---

## Platforms Evaluated

| Platform | Description |
|---|---|
| **Oracle OTBI** | Status quo — native reporting in Oracle Fusion (baseline) |
| **Oracle Fusion Analytics Warehouse (FAW)** | Pre-built cloud warehouse with 400+ SCM KPIs |
| **Power BI + Azure Data Factory** | Microsoft self-service BI with Oracle data extraction |
| **Microsoft Fabric** | Unified end-to-end analytics platform (Lakehouse + Power BI) |
| **Publisher → SFTP → DB → BI** | Custom ETL pipeline from BI Publisher to a staging database |

---

## Simulator Tabs

| Tab | What You Get |
|---|---|
| 🏢 **Organization** | Set team size, user segments, budget, Oracle modules, and current OTBI satisfaction |
| ⚙️ **Platforms** | Adjust implementation cost, annual license, and OpEx per platform using real vendor quotes |
| 💰 **Cost Analysis** | 3-year TCO comparison, cumulative spend chart, cost-per-user table |
| 📊 **Capabilities** | Radar chart across 5 dimensions + feature matrix (ML, self-service, real-time, governance) |
| 👥 **Stakeholders** | Coverage % by user segment (operational, tactical, strategic, executive) |
| 🎓 **Skills & Readiness** | Complexity vs. deployment time, training investment estimates |
| 🔀 **Scenarios** | Mix two platforms (e.g. Fabric + OTBI) and model hybrid deployment outcomes |
| ⭐ **Recommendation** | Auto-scored ranking with score breakdown, budget fit, and suggested next steps |

---

## How to Use

### Option 1 — Open locally (no server needed)
Download `scm-analytics-simulator.html` and open it in any modern browser (Chrome, Edge, Firefox). No installation, no internet connection required.

### Option 2 — Share via link
Use the live GitHub Pages link above. Anyone with the link can run the simulator independently — useful for sharing with leadership before a platform decision meeting.

---

## Customizing the Simulator

All platform data, default costs, and scoring logic live in the `<script>` section of the HTML file. Key areas to edit:

```
const PD = { ... }        → Platform definitions (names, costs, capabilities, coverage, risks)
let org = { ... }         → Default org slider values
function scoreP(id) { }   → Scoring weights (coverage 30%, capability 25%, cost 25%, skills 10%, urgency 10%)
```

To add a new platform, copy an existing block in `PD`, assign a new `id`, and add the id to the `IDS` array.

---

## Scoring Methodology

Each platform is scored out of 100 based on your organization profile:

| Dimension | Weight | Description |
|---|---|---|
| Stakeholder Coverage | 30% | Average % of user segments adequately served |
| Platform Capability | 25% | Avg score across analytics depth, self-service, freshness, ease of use, scalability |
| Cost Fit | 25% | How well Year 1 total fits within your annual IT budget |
| Skills Fit | 10% | Inversely weighted by skills complexity (adjusted if advanced analytics need is high) |
| Change Urgency | 10% | Low OTBI satisfaction increases score for non-OTBI platforms |

---

## Tech Stack

- **Vanilla HTML/CSS/JavaScript** — zero dependencies to install
- **[Chart.js 4.4](https://www.chartjs.org/)** — loaded via CDN for all charts
- Single self-contained `.html` file — works offline after first load

---

## Use Cases

- **IT Strategy** — Compare build vs. buy vs. extend for SCM analytics
- **Business Case** — Quantify cost, coverage, and ROI for leadership approval
- **Stakeholder Alignment** — Let leaders run the simulator themselves and arrive at the same conclusion
- **Vendor Evaluation** — Update cost sliders with actual vendor quotes to sharpen comparisons
- **Scenario Planning** — Model hybrid deployments (e.g. keep OTBI + add Fabric for power users)

---

## Contributing

This is an internal decision tool. To suggest improvements or additional platforms, open an issue or submit a pull request.

---

*Built with Claude Code*
