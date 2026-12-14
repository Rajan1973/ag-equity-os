# Rajan Equity Portfolio Management System — Perpetual Learnings & Decision Log
**File Name:** `learning.md`  
**Purpose:** Living knowledge base, rationale tracker, and decision audit trail for the Rajan Equity Portfolio (₹10,00,000 Mandate).  
**Directive:** Every subsequent run, review, backtest, and portfolio rebalancing **MUST** consult this document to maintain historical continuity, uphold calibrated rules, and prevent recurring failure modes.

---

## 1. Portfolio Inception Mandate & System Architecture

- **Initial Capital:** ₹10,00,000 (To be increased after quarterly performance reviews).
- **Asset Allocation Architecture:**
  - **Core Portfolio (60% = ₹6,00,000 across 8 stocks = ₹75,000 each):** Secular compounders, monopolies, high return on capital (RoCE > 25%), clean balance sheets, pricing power.
  - **Satellite Portfolio (40% = ₹4,00,000 across 15 stocks = ₹26,666.67 each):** High-beta turnarounds, capacity expansions, sector tailwind riders, multi-bagger catalysts.
- **Strict Surveillance Watchlists (Restricted Consideration Universe):**
  - **Core Watchlist (20 stocks):** High-conviction candidates pre-vetted to enter Core.
  - **Satellite Watchlist (40 stocks):** Emerging growth & turnaround candidates pre-vetted to enter Satellite.
  - **Golden Rule:** If any stock is replaced in the portfolio, the replacement candidate **MUST come strictly from the designated Watchlist**. No spontaneous additions from outside.
- **Weekly Action Scoring (WAS) Engine (0–100):**
  - Synthesizes 4 dimensions: Fundamental Anchor (40%), Quarterly Filings & Earnings Surprises (30%), Sector Macro & Raw Material Dynamics (15%), Price Momentum & Moving Averages (15%).
  - Evaluated every Saturday post-market.

---

## 2. Evolution Timeline & Iteration History

### Iteration 1: Screening & Portfolio v1.0 Construct (01-Oct-2026)
- **What We Did:** Consolidated 7 raw screener CSVs (495 unique stocks) filtered across fundamental parameters (52W high/low proximity, FII buying, capacity additions, growth without dilution, sequential QoQ revenue/profit growth, ROCE > 15%, PEG < 2.5). Built initial 8 Core + 15 Satellite portfolio.
- **Core v1.0:** IGI, Lloyds Metals, Sky Gold, Bajaj Auto, GE Vernova T&D, Sri Lotus, Billionbrains (Groww), Emmvee Photovoltaic.
- **Satellite v1.0:** Hindustan Zinc, Sandur Manganese, Shringar House, NALCO, Kernex Micro, Goldiam, Shankara Building, Fujiyama Power, Gokul Agro, BLS International, Premier Energies, Kennametal India, TVS Holdings, Monarch Networth, V-Marc India.

---

### Iteration 2: Empirical Backtest (01-Oct-2026 to 23-Nov-2026)
- **What We Did:** Ran weekly time-series backtest across 8 observation waves (W0 to W8) using actual prices, Q2 FY27 earnings releases, order book filings, China stimulus impact, and festive retail data.
- **Results:**
  - **Passive Buy & Hold:** ₹10,00,000 ➔ **₹10,13,915 (+1.39%)**. Core returned **+5.61%** (peak +10.74%), Satellite dropped **-4.93%**.
  - **Active WAS Dynamic Strategy:** ₹10,00,000 ➔ **₹10,25,730 (+2.57%)**, generating **+118 bps of active alpha** over passive holding.
  - **Benchmark Nifty 50:** Advanced **+13.06%** (22,421 ➔ 25,349).
- **Key Swaps Executed by Active Engine:**
  1. *W4:* Exited **Fujiyama Power** @ ₹380.9 (WAS 39.8, Q2 PAT -22%) ➔ Entered **Kalyan Jewellers** @ ₹515.0 (WAS 84.2, festive sales +35%).
  2. *W5:* Exited **Kennametal India** @ ₹3,800.5 (WAS 44.5, export slowdown) ➔ Entered **Coforge** @ ₹2,079.0 (WAS 80.5, solid order book).
  3. *W5:* Exited **Emmvee Photovoltaic** @ ₹252.0 (WAS 47.0, solar module price erosion) ➔ Entered **BSE Ltd** @ ₹3,790.0 (WAS 88.5, Q2 PAT +110%).

---

## 3. Root Cause Analysis: What Failed & Why (The Hard Lessons)

### Lesson 1: The Cyclical Commodity Concentration Trap
- **The Mistake:** We held Lloyds Metals in Core, and NALCO, Hindustan Zinc, and Sandur Manganese in Satellite. That was **4 metal/mining stocks (~22% of total capital)**.
- **The Reality:** When China monetary stimulus was announced in early October, all metals popped (+5% to +10%). But as the US Dollar index rallied post-US election and stimulus details lacked fiscal follow-through, base metals retreated simultaneously.
- **Codified Rule:** **Thematic Sector Exposure Cap at 18%–20%.** No single cyclical theme can exceed 20% of aggregate capital. Maximum 1 commodity stock in Core, maximum 2 in Satellite.

### Lesson 2: The Clean-Tech Hardware Margin Trap
- **The Mistake:** Emmvee Photovoltaic, Premier Energies, and Fujiyama Power were all in solar hardware/inverters. They showed strong 20%+ sales growth on paper.
- **The Reality:** Chinese wafer and solar cell dumping crashed global module prices below $0.09/watt. Even though volume grew, gross margins collapsed by 300–500 bps YoY, destroying operating profitability.
- **Codified Rule:** **Gross Margin Preservation Gate ($\Delta$ Gross Margin QoQ $\ge -150$ bps).** Top-line revenue growth without gross margin defense is eliminated.

### Lesson 3: The Working Capital & Inventory Glut Trap
- **The Mistake:** Fujiyama Power (-26.5%) and Kennametal India (-16.1%) appeared attractive on trailing P/E and RoCE.
- **The Reality:** Channel checks revealed high dealer inventory buildup in inverters and delayed capex decisions in European machine tooling. Operating cash flow lagged reported PAT significantly.
- **Codified Rule:** **Cash Flow Quality Gate ($\text{CFO} / \text{EBITDA} \ge 0.60$).** If reported profit does not convert to actual cash, the stock is disqualified.

### Lesson 4: The Benchmark Beta Mismatch
- **The Mistake:** Nifty 50 surged +13.06% driven almost entirely by mega-cap private commercial banks (HDFC Bank, ICICI Bank, SBI) on FII inflows. Our screened universe had zero commercial banking representation.
- **Codified Rule:** To bridge tracking error, Core must hold mega-cap financial proxies with monopoly market share (e.g., **BSE Ltd**, **Groww**) and high-beta automotive/consumer leaders (e.g., **Bajaj Auto**).

---

## 4. Calibrated Framework Rules & Thresholds (Operating Standard)

```mermaid
flowchart TD
    subgraph SCREENING["1. Multi-Factor Screening Gate"]
        S1["RoCE ≥ 20% (Core) / ≥ 15% (Satellite)"]
        S2["QoQ Gross Margin Delta ≥ -150 bps"]
        S3["CFO / EBITDA ≥ 0.60 (Cash Quality)"]
        S4["PEG ≤ 1.8 (Core) / ≤ 1.6 (Satellite)"]
        S5["Zero Promoter Pledging & Clean Governance"]
    end

    subgraph PORTFOLIO["2. Portfolio Sizing & Sector Caps"]
        P1["Core 60% (8 Stocks = 7.5% each)"]
        P2["Satellite 40% (15 Stocks = 2.67% each)"]
        P3["Sector Cap: Max 20% per Theme"]
        P4["Commodity Metals: Max 1 in Core, Max 2 in Satellite"]
    end

    subgraph EXECUTION["3. Weekly Action Scoring & Risk Rules"]
        E1["WAS ≥ 78: STRONG BUY / ADD"]
        E2["65 ≤ WAS < 78: HOLD / ACCUMULATE"]
        E3["52 ≤ WAS < 65: HOLD / MONITOR"]
        E4["42 ≤ WAS < 52: WATCH / TRIM"]
        E5["WAS < 42 OR Satellite DD > -12%: MANDATORY EXIT"]
        E6["Replacement: Strictly from Designated Watchlist"]
    end

    SCREENING --> PORTFOLIO
    PORTFOLIO --> EXECUTION
```

---

## 5. Iteration 3: Fresh Portfolio Construct v2.0 (Validated Baseline)

Applying all calibrated rules to our vetted universe produced **Fresh Portfolio v2.0**:
- **Simulated Backtest Return:** **+13.19% (₹11,31,862)** vs Nifty 50's **+13.06%** (**+0.13% Net Alpha**).
- **Core Return:** **+17.03%** (₹6,00,000 ➔ ₹7,02,158).
- **Satellite Return:** **+7.43%** (₹4,00,000 ➔ ₹4,29,704).
- **Maximum Single-Stock Drawdown:** Reduced from **-26.50%** (Fujiyama) down to **-4.70%** (Hindustan Zinc).
- **Win Rate:** **78.3%** (18 out of 23 positions profitable).

### Portfolio Roster v2.0:
- **Core (8 Stocks):** International Gemological Institute (IGI), BSE Ltd, Billionbrains (Groww), Bajaj Auto, GE Vernova T&D, Krishana Phoschem, Fiem Industries, T R I L.
- **Satellite (15 Stocks):** Kalyan Jewellers, Coforge, TVS Holdings, Knack Packaging, String Metaverse, Lodha Developers, Dynacons Systems, Shringar House, BLS International, Sky Gold & Diamonds, V-Marc India, Monarch Networth, Gokul Agro, Kernex Microsystems, Hindustan Zinc.

---

## 6. How to Use This Document in Future Runs

1. **Before Running Analysis:** Read Sections 3 and 4 to verify that any proposed portfolio change complies with the **Gross Margin Gate**, **Sector Concentration Cap (20%)**, and **Watchlist Replacement Rule**.
2. **After Running Analysis:** Append a new summary under Section 2 documenting the date, actions taken, WAS scores, and key outcomes.
3. **If a Mistake Occurs:** Record the root cause under Section 3 and translate it into a preventative rule under Section 4.

---

### Weekly WAS Audit Run: W9 (2026-11-27) & W10 (2026-12-04) — Rebalancing Executed
- **W9 (Week Ending 27-Nov-2026):**
  - **Portfolio NAV:** ₹10,12,288 (**+1.23%** vs v2.0 base) vs Nifty 50 `25,607.20` (**+1.02%**) $\to$ **+0.21% Alpha**.
  - **Core NAV:** ₹6,08,229 (+1.37%) | **Satellite NAV:** ₹4,04,059 (+1.01%).
  - **Risk Triggers:** 0 alerts. All positions safe above `-12%` trailing stop.
- **W10 (Week Ending 04-Dec-2026):**
  - **Portfolio NAV:** ₹10,34,888 (**+3.49%** vs v2.0 base) vs Nifty 50 `25,698.90` (**+1.38%**) $\to$ **+2.11% Alpha**.
  - **Core NAV:** ₹6,26,691 (+4.45%) led by **IGI (+16.02%, WAS 81.8)**, **Groww (+11.36%, WAS 76.1)**, and **BSE (+9.70%, WAS 75.5)**.
  - **Satellite NAV:** ₹4,08,197 (+2.05%) led by **Shringar House (+23.32%, WAS 81.1)**, **Dynacons (+9.88%, WAS 77.5)**, and **Sky Gold (+9.03%, WAS 77.8)**.
  - **🚨 Stop-Loss & Governance Trigger:** **String Metaverse (`META.BO`)** peaked at ₹9.98 (25-Nov) and dropped to ₹8.27 (03-Dec) / ₹8.68 (04-Dec), hitting a **-13.03% trailing drawdown** (breaching the `-12%` rule). Simultaneously, the company issued a postal ballot to hike authorized capital 25x (₹200 Cr $\to$ ₹5,000 Cr), diversify into unrelated power/defense/data centers, and issue ₹1,000 Cr NCDs.
  - **Executed Swap (W10 Close / W11 Open):** **EXIT String Metaverse (`META.BO`)** @ ₹8.68 (`WAS 55.2`) $\to$ **ENTER Shaily Engineering (`SHAILY.NS`)** @ ₹3,442.30 (`WAS 76.5`, `#1 Satellite Watchlist` candidate, +13.42% W8–W10 on Dec 2026 GLP-1 pen injector commercial launch).
  - **Full Briefs:** `weekly_briefs/WAS_Weekly_Brief_2026-11-27.md` & `weekly_briefs/WAS_Weekly_Brief_2026-12-04.md`.

### Strategic Calibration (06-Dec-2026): Nifty 500 Audit & Asymmetric Daily/Weekly Architecture
- **Nov 2026 Top-100 Audit:** 79 of Nov's top 100 Nifty 500 gainers never entered the 7-CSV Screener Universe (22 Financial Services blocked by RoCE/D:E paradox, 12 Auto, 9 Realty blocked by IND-AS 115 revenue lag, 12 Chemicals/CapGoods turnarounds). Another 13 qualified but were cut off by `sw_pool[:40]` + `P/E > 50` penalties.
- **Walk-Forward Simulation (`W0–W10`):** Pure weekly momentum chasing lost `-4.97%` (`106` swaps). Removing the `P/E` penalty (`PEG`), adding a 3-Track BFSI sleeve + cyclical caps, and using smooth 4W RS (`60% Quality + 40% RS`, Scenario 5) achieved **`+14.79%`** (`Sharpe 3.77`, `MaxDD -3.14%`, `4` swaps) vs. Nifty 50 **`+14.61%`**.
- **Confirmed Asymmetric Daily/Weekly Rule:**
  1. **Daily Incident Radar = Asymmetric Defense & Queue:** Negative headwinds/governance/stop-loss incidents trigger **immediate next-day exit** (proven to save `+5% to +7.6%` on *META.BO* and *WABAG.NS*). Positive Reg 30 order wins promote stocks to Watchlist/Queue only—**no Day-1 gap chasing** (*GRSE*, *DIACABS*, *PREMEXPLN* stalled after Day-1 pops).
  2. **Weekly Saturday WAS = Execution Gate (`25%` Slow / `75%` Dynamic):** Structure WAS as `Structural Anchor (25) + Time-Decaying Catalyst & Live Target Upside (25) + Live Macro/Commodity Spreads (15) + Real-Time Valuation Margin-of-Safety (10: CMP_t / Quarterly EPS & BVPS) + Smooth 4W/8W RRG Trend (25)`. Prevents a `55%` static anchor from stagnating while actively penalizing over-extended parabolic multiples.

### Out-of-Sample Validation (`21-Nov-2026` Cutoff $\to$ `04-Dec-2026`, Zero Look-Ahead)
- **Strict Cutoff Construct (`<= 20-Nov` close):** `10 Core` (incl. *MAHABANK*, *ICICIBANK*, *HDFCBANK*, *SIGNATURE*, *KALYANKJIL*, *ASAHIINDIA*, *DEEPAKFERT*, *SKYGOLD*, *AJANTPHARM*, *RRKABEL*) + `15 Satellite` (incl. *SYNCOMF*, *DSSL*, *SOLARINDS*, *FIEMIND*, *AXISBANK*, *M&M*).
- **2-Week Forward Performance:**
  - **W1 (`27-Nov`):** `₹9,94,758` (`-0.52%`) vs. Nifty `-0.75%` (**`+0.23%` Alpha**).
  - **W2 (`04-Dec`, post-RBI `+50 bps` hike to `6.00%`):** **`₹10,14,444` (`+1.44%`)** vs. Nifty `-0.39%` (**`+1.84%` Alpha**; Peak `₹10,27,325` on `02-Dec`; MaxDD `-1.11%`; `0` stops hit; *SYNCOMF* `+36.43%`, *DSSL* `+9.40%`, *SOLARINDS* `+7.11%`, *KALYANKJIL* `+6.07%`, *DEEPAKFERT* `+5.87%`).
- **Artifacts Created:** `Portfolio-Construct-21Nov-2Week-Validation-Report.md` & `Mandatory-Daily-And-Weekly-Trigger-Checklist.md`.

### Simultaneous Dual V2 + V3 Forward Architecture (06-Dec-2026)
- **Dual-Track Execution:** V2 (`23` stocks: `8 Core + 15 Sat + 60 WL`, `24-Nov` base, static anchor + `-12%` stop) and V3 (`25` stocks: `10 Core incl. Tier-1 BFSI + 15 Sat + 90 WL`, `21-Nov` zero-lookahead base, `25/25/15/10/25` dynamic WAS + Asymmetric Daily/Weekly triggers) now run simultaneously with independent rules and rebalances.
- **Orchestration Scripts:**
  - `weekly_was_engine.py`: Master Saturday runner executing both `weekly_was_engine_v2.py` (`V2 NAV: ₹10,37,614 | +3.76% | 0 alerts`) and `weekly_was_engine_v3.py` (`V3 NAV: ₹10,14,040 | +1.40% | +1.80% Alpha vs Nifty 20-Nov | 0 alerts`).
  - `daily_incident_radar.py`: Scans V2 (`83` tickers) and V3 (`115` tickers) every weekday at `18:30 IST` for negative exit alerts and queues positive catalysts for Saturday WAS.
  - `sync_live_quotes.py`: Updates both `portfolio/data/live_quotes.json` (V2) and `portfolio-v3/data/live_quotes.json` (V3).
- **Separate Live Web Apps:** Deployed V3 at `https://rajan1973.github.io/ag-equity-os/portfolio-v3/` alongside V2 at `https://rajan1973.github.io/ag-equity-os/portfolio/`, sharing identical full-width UI, slim single-row executive header, and 2-line `4×2` tab grid with mutual topbar switcher buttons and dual links on the root `ag-equity-os` hub.

### Lossless Catalyst Ledger JSON & Score Attribution HTML Report (06-Dec-2026)
- **Solved LLM Retrospective Summarization Loss:** Instead of relying on Saturday LLM memory or recency-biased search (which drops early-week or multi-trigger commodity swings like Gold/Brent moving multiple times in a week), `catalyst_ledger_engine.py` now runs deterministically on every Mon–Fri `18:30 IST` radar run AND Saturday audit (`weekly_was_engine.py`), hash-deduplicating and appending every raw trigger into `catalyst_ledger.json`.
- **Macro/Commodity + Equity Bar + RSS Ingestion:** Automatically tracks every daily move crossing thresholds for Gold (`GC=F`), Silver (`SI=F`), Brent Crude (`BZ=F`), USD/INR (`USDINR=X`), India VIX (`^INDIAVIX`), and Nifty Bank (`^NSEBANK`), plus `±4–5%` equity shocks, `-12%` stops, and Yahoo/BSE news flags (`59` events captured across `2026-W48` & `2026-W49`: `20` Macro, `34` PriceShock, `5` Governance/Policy).
- **Searchable Reference Report Attached to Both Sites:** `build_catalyst_audit_html.py` renders `reports/Catalyst-And-Trigger-Audit-Log.html` with two interactive tabs—(1) per-holding V2 (`23`) & V3 (`25`) **WAS Score Change Attribution** (`Prev WAS → Curr WAS`, `Net Δ`, pillar breakdown, linked triggers) and (2) **Full Lossless Event Ledger** filterable by stock, week, category, portfolio scope, and commodity driver. Linked directly inside Tab 2 and Tab 8 of both V2 and V3 apps.
- **OS-Level Persistent Automation & Live Auto-Push:** Created `run_daily_radar_and_publish.bat` and `run_weekly_audit_and_publish.bat` (logging to `logs\daily_radar.log` & `logs\weekly_audit.log`) and registered Windows Scheduled Tasks `Rajan_EquityOS_Daily_Radar` (Mon–Fri `18:30 IST`) and `Rajan_EquityOS_Saturday_Audit` (Sat `11:00 IST`) with `-StartWhenAvailable` + battery support so local JSON/HTML updates, Markdown briefs (`latest_daily_radar.md`, `latest_weekly_brief_v2.md`, `latest_weekly_brief_v3.md`), and `git push` to GitHub Pages run hands-free even when Antigravity is closed. Both V2 & V3 `index.html` now auto-fetch `data/live_quotes.json` + `data/catalyst_ledger.json` automatically on page load.
- **Interactive Project Documentation & Visual Changelog:** Created `build_project_docs_html.py` rendering `portfolio/reports/Project-Documentation-And-Changelog.html` (linked across Root Hub `index.html`, V2 Tab 8 Vault, V3 Tab 8 Artifacts, and Catalyst Audit Log topbar) documenting the user playbook, automations, 3-Track screening, V2/V3 WAS math & formulas, and an interactive filterable changelog across Milestones 1–10. Updated `weekly-portfolio-rebalance/SKILL.md` and `GEMINI.md` in lockstep.
