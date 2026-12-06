<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:F8F3E9,55:F2E9D9,100:EADDC6&height=200&text=MD%20ABUZAR%20SALIM&fontSize=38&fontColor=1B1813&fontAlignY=40&desc=Independent%20AI%20product%20builder%20%C2%B7%20MBA&descSize=14&descAlignY=60&descAlign=50&animation=fadeIn" width="100%" alt="MD Abuzar Salim — Independent AI product builder" />

<br>

<sub><a href="#selected-work">Selected work</a> &nbsp;·&nbsp; <a href="#how-i-work">How I work</a> &nbsp;·&nbsp; <a href="#toolkit">Toolkit</a> &nbsp;·&nbsp; <a href="#contact">Contact</a></sub>

<br>

</div>

<br>

## I build software that shows its work.

Most AI products are confident. Mine are accountable.

I work on decisions that do not forgive a guess: a quote fixed before the metal is bought, a carbon credit that has to survive audit, a signal that must know when to stand down. The pattern is the same each time — trace every claim to a source, put a range around every number, and let the system say *not enough evidence* when that is the truth.

Independent builder, MBA, India. I work end to end: model, interface, infrastructure, delivery.

<!-- STATS:START -->
<table align="center" width="100%">
<tr>
<td align="center" width="33%">
<h3>1,462</h3>
<sub><b>CONTRIBUTIONS IN 2026</b></sub>
</td>
<td align="center" width="33%">
<h3>11</h3>
<sub><b>PUBLIC REPOSITORIES</b></sub>
</td>
<td align="center" width="33%">
<h3>03</h3>
<sub><b>PRODUCTS LIVE</b></sub>
</td>
</tr>
</table>
<!-- STATS:END -->

---

## Selected work

Nine projects. Three live. Each one began with a question that had a wrong answer.

| # | Project | What it is | Status |
|:--|:--|:--|:--|
| 01 | [Hyperion](#hyperion) | Multi-agent consulting intelligence | Flagship |
| 02 | [Brass Guard](#brass-guard) | Commodity price floor | Field work |
| 03 | [Playrooom](#playrooom) | Commerce storefront | Live |
| 04 | [Quantum Insights](#quantum-insights) | Multi-agent analytics | Live |
| 05 | [Mohtashim](#mohtashim) | Anonymous campaign platform | Shipped |
| 06 | [Mini-MRV](#mini-mrv) | Soil carbon estimator | Research |
| 07 | [SUTRA](#sutra) | Product storytelling | Frontend |
| 08 | [FORGE-X](#forge-x) | Quantitative research | Research |
| 09 | [Enroll+](#enroll) | School platform | Live · fork |

<br>

<a name="hyperion"></a>

### 01 · Hyperion
<sub>MULTI-AGENT CONSULTING INTELLIGENCE &nbsp;·&nbsp; PYTHON &nbsp;·&nbsp; FLAGSHIP</sub>

<p align="center">
  <img src="https://raw.githubusercontent.com/hereugo-ak/Hyperion/main/assets/brand/hyperion-logo.png" width="380" alt="Hyperion — many minds, one reading" />
</p>

> Many minds. One reading.

Hyperion turns a high-stakes business question into a governed engagement: it scopes the work, assigns the expertise the question warrants, keeps a run-scoped ledger from source to claim, handles contradictions, and delivers a client-ready 300 DPI PDF. Twenty agents, but not a prompt chain — and a draft is never treated as delivery.

| | |
|:--|:--|
| **Runtime** | 2 orchestrators · 12 specialists · 4 support · 2 delivery |
| **Evidence** | Corpus preflight, deterministic retrieval fallbacks, source-to-claim ledger |
| **Assurance** | Fact checking, contradiction handling, ten-dimension quality gate |
| **Delivery** | Charts, embedded fonts, audited PDF output |

`Python 3.12` `Pydantic` `Textual` `SQLite` `Playwright` `Docker` `Mermaid`

**[Repository →](https://github.com/hereugo-ak/Hyperion)**

---

<a name="brass-guard"></a>

### 02 · Brass Guard
<sub>COMMODITY PRICING &nbsp;·&nbsp; PYTHON · TYPESCRIPT &nbsp;·&nbsp; FIELD WORK</sub>

> The lowest price a quote can safely carry.

A brass exporter quotes at a price fixed the moment it is given, then buys metal over the following weeks. When brass moves in between, margin absorbs it. Brass Guard answers one question in under ten seconds: what is the lowest price this quote can safely carry?

The first version was a forecasting model. Eight models were tested against 155 months of real domestic brass data; all eight lost to a random walk. A weekly buy/wait signal lost ₹0.11/kg across 1,592 backtested weeks. So the forecast was removed. What shipped is what survived: a measured price level, a band, and a quote floor.

| | |
|:--|:--|
| **Evidence** | 47 tests · 1,592 weeks backtested · 72-node driver map |
| **Decision** | No forecast, by design — the baseline won |
| **Output** | Price level, band, and quote floor in under 10 seconds |

`Python` `TypeScript` `HTML` `Statistical testing` `Backtesting`

**[Repository →](https://github.com/hereugo-ak/Brass-Price)**

---

<a name="playrooom"></a>

### 03 · Playrooom
<sub>COMMERCE &nbsp;·&nbsp; JAVASCRIPT · SUPABASE &nbsp;·&nbsp; LIVE</sub>

> A storefront that behaves like a product, not a mockup.

A modular storefront with real accounts behind it: profiles, addresses, wish lists, demo order history, membership, and a 3D product studio. The shop runs in the browser; checkout is explicitly labelled a demo — the only thing pretending would be pretending otherwise.

`JavaScript` `Vite` `Supabase` `PostgreSQL` `3D` `Vercel`

**[Live →](https://playrooom.vercel.app)** &nbsp;·&nbsp; **[Repository →](https://github.com/hereugo-ak/Playroom)**

---

<a name="quantum-insights"></a>

### 04 · Quantum Insights
<sub>MULTI-AGENT ANALYTICS &nbsp;·&nbsp; FASTAPI · REACT &nbsp;·&nbsp; LIVE</sub>

> Analytics that reasons before it renders.

A multi-agent analytics workspace: ask a question, inspect the data, run the statistics, compose the dashboard, write the narrative. Fifteen agents, seven model providers, twenty-four chart types, and an infinite-canvas editor. Live in production; source is private.

`FastAPI` `React 19` `TypeScript` `PostgreSQL` `Redis` `Plotly.js`

**[Live →](https://quantuminsights-seven.vercel.app)**

---

<a name="mohtashim"></a>

### 05 · Mohtashim
<sub>PRIVACY ENGINEERING &nbsp;·&nbsp; JAVASCRIPT · SUPABASE &nbsp;·&nbsp; SHIPPED</sub>

> An anonymous platform where privacy is enforced, not promised.

A mobile-first contribution platform for the AMU "Make Room for Every Voice" campaign. When a student chooses to stay anonymous, name and class are stored as `NULL` — and a database constraint rejects any anonymous row that contains them. Share cards carry the idea, never the identity.

`JavaScript` `Supabase` `PostgreSQL` `Render` `Vercel`

**[Repository →](https://github.com/hereugo-ak/mohtashim)**

---

<a name="mini-mrv"></a>

### 06 · Mini-MRV
<sub>CLIMATE MEASUREMENT &nbsp;·&nbsp; PYTHON · STREAMLIT &nbsp;·&nbsp; RESEARCH</sub>

> Soil carbon, measured honestly.

A RothC-lite estimator for the Indo-Gangetic wheat system: VM0042-style baselines and project scenarios across Ludhiana and Karnal, twenty-year SOC trajectories, uncertainty summaries, a Streamlit dashboard, and a PDF report. Sample outputs are committed, so the work can be checked without running it.

`Python` `Jupyter` `Streamlit` `SoilGrids` `RothC`

**[Repository →](https://github.com/hereugo-ak/mini-mrv-varaha)**

---

<a name="sutra"></a>

### 07 · SUTRA
<sub>PRODUCT STORYTELLING &nbsp;·&nbsp; REACT · GSAP &nbsp;·&nbsp; FRONTEND</sub>

> An exploded product, drawn in code.

A scroll-scrubbed hero for the SSM TCU-01 telematics unit. The device is hand-coded as an isometric SVG and disassembles layer by layer as you scroll — pinned for 180vh, 1:1 with scroll position — then reassembles for the handoff. No 3D renders, no Lottie.

`React 19` `GSAP ScrollTrigger` `Framer Motion` `SVG`

**[Repository →](https://github.com/hereugo-ak/ssm_demo)**

---

<a name="forge-x"></a>

### 08 · FORGE-X
<sub>QUANTITATIVE RESEARCH &nbsp;·&nbsp; PYTHON · PYTORCH &nbsp;·&nbsp; RESEARCH</sub>

> A financial model that abstains.

A stacked ensemble over 25 years of point-in-time market data: six base models, 51 meta-features, triple-barrier labelling, regime routing, and conformal intervals. It predicts when it has an edge and stays out when it does not.

`Python` `PyTorch` `scikit-learn` `FastAPI` `Conformal prediction`

**[Repository →](https://github.com/hereugo-ak/financial-rag)**

---

<a name="enroll"></a>

### 09 · Enroll+
<sub>EDUCATION &nbsp;·&nbsp; KOTLIN MULTIPLATFORM &nbsp;·&nbsp; LIVE · FORK</sub>

> Five targets. One codebase. Offline first.

A live deployment of a Kotlin Multiplatform school platform for administrators, teachers, and parents: five targets from one codebase, offline-first data, and eighteen scheduled jobs covering attendance, summaries, transport, fees, and report cards.

`Kotlin Multiplatform` `Compose` `Ktor` `Supabase` `Firebase` `Room`

**[Live →](https://enrollplus.vercel.app)** &nbsp;·&nbsp; **[Repository →](https://github.com/hereugo-ak/VidyaPrayag)**

<sub>Upstream repository is a fork.</sub>

---

<details>
<summary><strong>In the workshop</strong> — Telegram job agent</summary>

<br>

A multi-agent workflow for job discovery, CV-based relevance scoring, and application tracking through Telegram. The pipeline is planned around listing aggregation, semantic matching, browser-assisted application steps, and status notifications.

<sub>Status: in development · `Python` `Playwright` `Telegram API` `Embeddings`</sub>

</details>

---

## How I work

**Measure before modeling.** I test the obvious baseline before building the clever model. At Brass Guard, eight forecasting models lost to a random walk, so the forecast was cut and the floor shipped instead.

**Show the evidence.** Every claim gets a source, every number gets a range, every system gets an exit. Hyperion keeps a run-scoped ledger; Mini-MRV commits its sample outputs so the numbers can be audited.

**Let the system abstain.** A confident wrong answer is more expensive than no answer. FORGE-X stays out of low-conviction trades; Brass Guard refuses to forecast. Restraint is a feature.

**Ship the honest version.** Demos are labelled demos. Forks are labelled forks. Uncertainty is shown, not smoothed over. Trust is the product.

---

## Toolkit

<table>
<tr>
<td width="24%" valign="top"><strong>Languages</strong></td>
<td>Python · TypeScript · JavaScript · Kotlin · SQL</td>
</tr>
<tr>
<td valign="top"><strong>AI / ML</strong></td>
<td>PyTorch · scikit-learn · Pydantic · RAG · multi-agent orchestration · conformal prediction</td>
</tr>
<tr>
<td valign="top"><strong>Backend</strong></td>
<td>FastAPI · Ktor · Node · PostgreSQL · Supabase · Redis · SQLite</td>
</tr>
<tr>
<td valign="top"><strong>Frontend</strong></td>
<td>React 19 · Vite · Tailwind · Framer Motion · GSAP · Three.js</td>
</tr>
<tr>
<td valign="top"><strong>Delivery</strong></td>
<td>Docker · Vercel · Render · Hugging Face Spaces · GitHub Actions</td>
</tr>
</table>

---

## Contact

I am most useful on problems that need both product judgment and working software. The best place to reach me is GitHub.

<div align="center">

<br>

<a href="https://github.com/hereugo-ak"><strong>github.com/hereugo-ak</strong></a>

<br><br>

<sub><a href="#selected-work">Back to selected work ↑</a></sub>

<br>

<sub>Built with AI, instinct, and a refusal to guess.</sub>

</div>
