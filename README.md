# ai-ads-pipeline: Persistent AI Agents for Google Ads Optimization

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![AI Framework: Antigravity](https://img.shields.io/badge/AI_Framework-Antigravity_CLI-blue.svg)](https://github.com/SlavaWagner)
[![Node.js Version](https://img.shields.io/badge/Node.js-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org)

`ai-ads-pipeline` is a persistent AI agent framework designed to automatically generate, optimize, and upload compliant, high-performing Responsive Search Ad (RSA) and Performance Max (PMax) alternatives to Google Ads. It uses a structured multi-agent workflow powered by Gemini and the Google Ads API.

> [!IMPORTANT]
> **Prerequisite for AI Processing:**  
> Please launch Google Antigravity beforehand using the command **`agy`** in your console. Interactive chat sessions, asset generation workflows, and AI agent processing run natively inside the Antigravity CLI.

---

## 1. System Architecture & Circuit

The package orchestrates autonomous persistent agents to handle end-to-end copywriting, rigorous compliance review, and direct mutate uploads via the Google Ads API.

<p align="center">
  <img src="docs/images/system-circuit.png" alt="AI Ads Pipeline System Circuit" width="100%">
  <br>
  <em>System Circuit Architecture — <a href="docs/system-circuit.html">View interactive standalone widget</a></em>
</p>

```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│ 1. Orchestrator │ ───►  │ 2. Copywriter   │ ───►  │ 3. Review Agent │ ───►  │ 4. Upload Engine│
│ (Fetch Live Ads)│       │ (Angle & Spine) │       │ (Sanitize & QA) │       │ (Mutate PAUSED) │
└─────────────────┘       └─────────────────┘       └─────────────────┘       └─────────────────┘
```

---

## 2. The Multi-Agent Pipeline

1. **Orchestrator Agent (`orchestrator`)**:
   - Queries Google Ads SearchStream API v26 to download active campaigns, ad groups, and baseline copy assets.
   - Evaluates ad candidates against swarm feedback, enforces strict landing page grounding, and filters out unrealistic tester demands.
2. **Creative Copywriter Agent (`copywriter`)**:
   - Scrapes target landing page content in real-time.
   - Injects tested strategic frameworks (`PAS`, `AIDA`, `SWOT`, `4P`, `Hook Models`, etc.).
   - Produces 15 headlines and 4 descriptions per group with tight story spines.
3. **Quality & Review Agent (`reviewer`)**:
   - Hard character limit enforcement (Headlines: max 30 chars, Long Headlines / Descriptions: max 90 chars).
   - Removes trailing periods, exclamation marks, and restricted buzzwords (*"ROI"*, *"Boost"*, *"Immediately"*, *"Now"*, *"Proven"*).
4. **API Upload Engine (`uploader`)**:
   - Constructs single-batch mutate operations for Google Ads API.
   - Uploads compiled text assets and creates new RSAs or PMax Asset Groups in **`PAUSED`** status for safe verification.

---

## 3. Mass Pre-Production & Agent Swarm Module

The pre-production engine runs a multi-stage synthesis and predictive evaluation loop before publishing live ads: it discovers 40 distinct positioning angles grounded in the target landing page, cross-combines them with strategic frameworks and buyer lifecycle stages into vectorized candidate ads (`DecisionMatrix`), and passes the top candidates to a **20-Agent Persona Swarm** (`AgentSwarm`) that simulates real sub-audience feedback and projects performance prior to launch:

- **Up to 400 Cardinal AI Ad Alternatives**: Generates 40 unique, non-repeating angles × 10 variations prior to ad launch.
- **Strict Landing Page Grounding**: The engine enforces strict alignment with verifiable USPs from the landing page. No invented features, no artificial guarantees.
- **Predictive Swarm Evaluation**: Simulates target customer sub-audiences to compute approval ratings alongside projected **CTR (%)**, **CPC (€)**, **CPM (€)**, and **CPL (€)**.
- **Holt-Winters ETS Forecasting**: Combines 30-day historical Google Ads account metrics with Swarm Winner uplift to forecast 30-day performance bounds.

---

## 4. Strategic Frameworks Suite (`src/frameworks/`)

The repository includes a comprehensive, modular library of individual framework files under [`src/frameworks/`](src/frameworks/), each structured as an isolated, standalone strategy file:

### A. Business, Marketing & Copywriting Frameworks in Use
- **Core Marketing**: [`4P Marketing Mix.md`](src/frameworks/4P%20Marketing%20Mix.md), [`7P Marketing.md`](src/frameworks/7P%20Marketing.md), [`AIDA.md`](src/frameworks/AIDA.md), [`PAS.md`](src/frameworks/PAS.md), [`Copywritings.md`](src/frameworks/Copywritings.md), [`Angles.md`](src/frameworks/Angles.md)
- **Business Strategy**: [SWOT Analysis (`SWOT-Analyse.md`)](src/frameworks/SWOT-Analyse.md), [`Business Model Canvas.md`](src/frameworks/Business%20Model%20Canvas.md), [`Value Proposition Canvas.md`](src/frameworks/Value%20Proposition%20Canvas.md), [`Three Horizons Framework.md`](src/frameworks/Three%20Horizons%20Framework.md), [`Ten Types of Innovation.md`](src/frameworks/Ten%20Types%20of%20Innovation.md), [`Core Competence Analysis.md`](src/frameworks/Core%20Competence%20Analysis.md), [`Value Chain Analysis.md`](src/frameworks/Value%20Chain%20Analysis.md)
- **Psychology & Personas**: [`Empathy Map.md`](src/frameworks/Empathy%20Map.md), [`Customer Journey Mapping.md`](src/frameworks/Customer%20Journey%20Mapping.md), [`Customer Persona Template.md`](src/frameworks/Customer%20Persona%20Template.md), [`Lifecycles.md`](src/frameworks/Lifecycles.md), [`Market Sophistication.md`](src/frameworks/Market%20Sophistication.md), [`Growth Hacking Funnel.md`](src/frameworks/Growth%20Hacking%20Funnel.md), [`Conversion Funnel Analysis.md`](src/frameworks/Conversion%20Funnel%20Analysis.md), [`Hook Model.md`](src/frameworks/Hook%20Model.md)

### B. High-Conversion Hook Frameworks (25 Dedicated Hooks)
Individual, specialized hook definitions testing high-interrupt creative patterns:
- *Authority Hook*, *Proof Hook*, *Demonstration Hook*, *Urgency Hook*, *Uniqueness Hook*, *Mistake Hook*, *Secret Hook*, *Identity Hook*, *Insider Hook*, *Contrarian Hook*, *Mechanism Hook*, *Myth-Busting Hook*, *Curiosity Hook*, *Problem Hook*, *Pain Point Hook*, *Social Proof Hook*, *Specificity Hook*, *Status Hook*, *Story Hook*, *Comparison Hook*, *Benefit Hook*, *Warning Hook*, *Dream Outcome Hook*, *Belonging Hook*, *Surprise Hook*.

---

## 5. Installation & Setup (Google Ads API v26)

> [!NOTE]
> **No Developer Token Required:** Google officially retired Google Ads API Developer Tokens on **September 9, 2026**. You no longer need a Developer Token or a Google Ads Manager Account (MCC) to connect to the Google Ads API (`v26`). Authentication is handled directly via Google Cloud OAuth 2.0.

### 1. Google Cloud Console & OAuth Consent Screen Setup

1. **Create or select a Google Cloud Project** in the [Google Cloud Console](https://console.cloud.google.com/).
2. **Enable the Google Ads API**: Navigate to **APIs & Services > Library**, search for **Google Ads API**, and click **Enable**.
3. **Select an API Access Tier** in **Google Cloud Console > Google Ads API > Overview**:
   - **Test Access** *(automatic)*: 15,000 operations/day on test accounts.
   - **Explorer Access**: 2,880 operations/day on live accounts *(usually auto-approved)*.
   - **Basic Access**: 15,000 operations/day on live accounts *(requires Google Cloud brand verification)*.
   - **Standard Access**: Unlimited operations/day.
4. **Configure the OAuth Consent Screen** under **Google Auth Platform** (**Branding / Audience / Data Access**):
   - Choose **External** or **Internal** user type, and enter your App Name and contact emails.
   - Under **Data Access (Scopes)**, add the scope: `https://www.googleapis.com/auth/adwords`.
   - If using **External** in **Testing** status, add your Google Ads email address under **Audience > Test Users**.
5. **Create an OAuth 2.0 Client ID** under **Google Auth Platform > Clients** (or **APIs & Services > Credentials**):
   - Choose **Desktop app**, or **Web application** with Authorized redirect URI `http://localhost:8085`.
   - Copy your **Client ID** (`clientId`) and **Client Secret** (`clientSecret`).
6. **Run CLI setup** (step 4 below) with your 10-digit `customerId` (and optional `loginCustomerId` only if accessing a client account through an MCC) — no Developer Token needed.

For a detailed walkthrough, see [`SETUP_GUIDE.md`](SETUP_GUIDE.md).

### 2. Install Antigravity CLI
```bash
npm install -g @google/antigravity-cli
```

### 3. Clone Repository & Install Dependencies
```bash
git clone https://github.com/SlavaWagner/ai-ads-pipeline.git
cd ai-ads-pipeline
npm install
```

### 4. Configure Credentials & Authorize Google Ads
```bash
cp config.example.json config.json
ai-ads-pipeline setup
```
The interactive setup wizard prompts for:
- `customerId`: Your 10-digit Google Ads customer ID.
- `loginCustomerId`: *(Optional)* Manager Account (MCC) ID — only needed when accessing a sub-account through an MCC.
- `clientId` & `clientSecret`: Your Google Cloud OAuth 2.0 Client credentials.
- `geminiApiKey` & default campaign settings.

When OAuth credentials are provided, `ai-ads-pipeline setup` starts a local redirect server on port `8085` to securely complete the OAuth 2.0 flow and store your refresh token in `config.json` (using Google Ads API `v26`).

---

## 6. CLI Command Reference

All commands run inside Google Antigravity CLI (`agy`):

| Command | Description |
| :--- | :--- |
| `ai-ads-pipeline run-workflow` | Runs the 4-agent RSA workflow: fetches active ads, writes 15 headlines & 4 descriptions, reviews compliance, and uploads as `PAUSED` ad. |
| `ai-ads-pipeline run-pmax` | Runs the Performance Max workflow: creates 15 headlines, 4 long headlines, 4 descriptions, and creates a paused asset group. |
| `ai-ads-pipeline preproduce` | Mass pre-production of up to 400 ad alternatives based on 40 angles, 6-D vectorization, Swarm testing & 30-day ETS forecast. |
| `ai-ads-pipeline swarm-test` | Standalone Persona Swarm test on existing creatives to project CTR, CPC, CPM, and CPL metrics. |
| `ai-ads-pipeline framework` | Interactively selects the active copywriting framework for asset creation. |
| `ai-ads-pipeline keywords` | Interactive keyword research using the Google Ads Keyword Planner API with intent clustering (ToFu, MoFu, High-Intent). |
| `ai-ads-pipeline skills` | Launches an interactive strategy chat based on Google Ads Standard Operating Procedures (SOPs). |
| `ai-ads-pipeline chat` | Starts a multi-turn chat session with a specific persistent agent (`orchestrator`, `copywriter`, `reviewer`, `uploader`). |
| `ai-ads-pipeline setup` | Interactive assistant for Gemini API Key, Google Ads OAuth2 (port 8085), and default settings. |
| `ai-ads-pipeline refresh-token`| Immediately refreshes the Google Ads API OAuth2 access token. |
| `ai-ads-pipeline agent list` | Lists all registered persistent agents and their system prompt configurations. |

### Example CLI Workflows:

```bash
# 1. Run standard RSA workflow with PAS framework:
ai-ads-pipeline run-workflow --framework pas

# 2. Pre-produce 400 alternatives with Landing Page Grounding:
ai-ads-pipeline preproduce -t "Real Estate Valuation" -k rsa -c 400 -u "https://www.slavawagner.de"

# 3. Create Performance Max alternatives:
ai-ads-pipeline run-pmax --framework angles

# 4. Interactive Keyword Planner research:
ai-ads-pipeline keywords
```

---

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

---

*Created with Google Antigravity CLI | 100% Compliant SEA Architectures*
