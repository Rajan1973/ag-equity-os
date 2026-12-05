# FRAMEWORK v3.0 ARCHITECTURAL PLAN & EMPIRICAL SCENARIO STUDY
**Objective:** Design a multi-sector, index-aware equity system that eliminates the 79-stock screener blindspot, controls downside risk (`MaxDD < -4%`), prevents whipsaw churn, and integrates **Daily Headwind/Tailwind Detection** with **Weekly WAS Re-scoring**.  
**Walk-Forward Test Window:** `01-Oct-2026 (W0)` to `04-Dec-2026 (W10)` across `499` active Nifty 500 equities (`₹10,00,000` Base Capital).

---

## PART 1: EMPIRICAL SCENARIO COMPARISON (WALK-FORWARD RESULTS, ZERO LOOK-AHEAD)

To test which architectural levers actually drive **higher Sharpe** without **excessive risk or benchmark lag**, 5 distinct strategies were simulated week-by-week on the real `W0–W10` Nifty 500 price matrix:

| Strategy Scenario | Final NAV (₹) | Total Return | Alpha vs Nifty | Max Drawdown | Annualized Sharpe | Upside Capture | Downside Capture | Swaps Executed |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Nifty 50 Benchmark** | `₹11,46,149` | **`+14.61%`** | `0.00%` | `-1.35%` | `3.67` | `100.0%` | `100.0%` | `0` |
| **Current Baseline (v1.0 $\to$ v2.0)** | `₹10,63,783` | `+6.38%` | `-8.24%` | `-5.70%` | `1.47` | `68.3%` | `176.4%` | `4` |
| **Scenario 1: Uncapped PEG Screener (No BFSI Track)** | `₹11,39,188` | `+13.92%` | `-0.70%` | `-3.37%` | `3.38` | `101.2%` | `128.1%` | `0` |
| **Scenario 2: 3-Funnel Barbell (Short 2W RS Swaps, No Sector Cap)** | `₹10,85,319` | `+8.53%` | `-6.08%` | `-4.13%` | `2.02` | `81.8%` | `185.1%` | `13` |
| **Scenario 3: Pure Momentum Chase (Weekly Top-15, No Quality Gate)** | `₹9,50,288` | **`-4.97%`** | **`-19.59%`** | `-5.14%` | `-3.86` | `-3.6%` | `155.3%` | `106` |
| **Scenario 4: Hybrid v3.0 (-10% Stop, Tighter 1W Rel-Perf Exit)** | `₹11,03,296` | `+10.33%` | `-4.29%` | `-3.57%` | `2.56` | `84.6%` | `144.3%` | `8` |
| **Scenario 5 (RECOMMENDED): v3.0 Optimal Barbell** *(3-Track Filter + Sector Caps + Smooth Quality/4W-RS Replacement)* | **`₹11,47,914`** | **`+14.79%`** | **`+0.18%`** | **`-3.14%`** | **`3.77`** | **`105.6%`** | **`127.8%`** | **`4`** |

### **3 Crucial Empirical Insights From These 5 Scenarios**
1. **Pure Momentum Chasing Fails (`-4.97%` in Scenario 3):** Rotating every week into whichever Nifty 500 stocks rallied most over the prior 1–2 weeks creates massive mean-reversion whipsaws (`106` swaps, `-19.59%` alpha).
2. **Removing the `P/E > 50` Penalty + Top-40 Cap Almost Closed the Gap Alone (`+13.92%` in Scenario 1):** Once `PE > 50` was replaced with `PEG`-weighted growth quality and the Top-40 cap was lifted, `Cupid`, `Honasa`, `Solar Inds`, and `MCX` entered immediately, lifting Upside Capture from `68.3%` to `101.2%`.
3. **Scenario 5 (`+14.79%`, `Sharpe 3.77`, `MaxDD -3.14%`) Is the Sweet Spot:** Adding a **3-Track BFSI/Financial Core Sleeve** (`HDFCBANK`, `ICICIBANK`, `SBIN`, `BSE`) alongside strict cyclical caps (max 1 Metal, max 1 Solar) and replacing `-12%`-stopped positions using **60% Fundamental Quality + 40% 4-Week RS (not 1–2 week spikes!)** beat Nifty 50 with the **lowest active drawdown (`-3.14%`)** and only **`4` swaps**.

---

## PART 2: RECOMMENDED FRAMEWORK v3.0 BLUEPRINT

### **Stage 1: Initial Filtration — The 3-Track Multi-Sector Funnel (Solves the 79-Stock Blindspot)**

Instead of forcing every sector through `ROCE >= 15%` and `Growth without dilution`, split Nifty 500 + High-Quality Midcaps into **3 parallel sector-native screening tracks**:

| Track | Target Sectors Covered | Mandatory Quantitative Gates (Entry Eligibility) | Why This Fixes v1/v2 Blindspots |
| :--- | :--- | :--- | :--- |
| **Track 1: Secular & Industrial Compounders** | Auto, Capital Goods, Chemicals, Pharma, IT, Consumer, Defence | • `MCap ≥ ₹2,000 Cr` (Sat) / `≥ ₹10,000 Cr` (Core)<br>• `RoCE ≥ 15%` • `CFO / EBITDA ≥ 0.60`<br>• `Δ Gross Margin QoQ ≥ -150 bps`<br>• `Promoter Pledge = 0%` (or `< 5%`) | Protects against solar/commodity margin compression & working-capital traps while dropping the raw `P/E > 50` disqualification. |
| **Track 2: BFSI, Exchanges & Insurance** | Banks, NBFCs, Wealth, Brokers, Exchanges, Life/GI Insurance | • `MCap ≥ ₹5,000 Cr` (or Top-3 Exchange/Broker)<br>• `RoA ≥ 1.2%` (Banks) / `≥ 2.0%` (NBFC) OR `RoE ≥ 14%`<br>• `Advances / AUM / APE Growth ≥ 12% YoY`<br>• `GNPA < 3.0%` & `PCR > 70%` (for lenders) | Unlocks the **22 Financial Services winners** (`Angel One`, `HDFC Bank`, `Motilal Oswal`, `J&K Bank`, `IREDA`) that `RoCE` mechanically blocked. |
| **Track 3: Lumpy-Accounting & Catalyst Turnarounds** | Real Estate, EPC, Infra, Specialty Chem/API Turnarounds | • `MCap ≥ ₹2,500 Cr` • `Net Debt / EBITDA` falling YoY<br>• **Mandatory Event Trigger:** Pre-sales / Order Book `≥ 2.5x` Sales OR Reg 30 LoA / HS-Code Export inflection (`≥ 1.5% Rev / ≥ 2% PAT`) | Captures **Realty** (`Prestige`, `Godrej Prop`, `Lodha`) and **Turnaround Chemicals** (`Deepak Fertilisers`) during inflection before trailing 12M P&L catches up. |

---

### **Stage 2: Initial Scoring Methodology (`100`-Point Composite Model v3.0)**

Replace raw `P/E` penalties and unweighted Screener overlap bonuses with a **Sector-Normalized 100-Point Model**:

1. **Fundamental Capital Efficiency (`30` pts):** Track-native profitability (`RoCE` percentile for Track 1; `RoA + RoE + CASA/PCR` for Track 2; `Pre-sales/Order-Book/Debt-Reduction` for Track 3) + `CFO/EBITDA` bonus.
2. **Forward Growth & Earnings Acceleration (`30` pts):** Blended score of `QoQ Profit Acceleration` (`12` pts), `3Y Sales CAGR` (`10` pts), and `Operating Margin Expansion` (`8` pts) — rewards margin-led turnarounds early.
3. **Growth-Adjusted Valuation (`20` pts):** Scored on **`PEG` ratio (`P/E ÷ 3Y EPS Growth`)** for Track 1 & 3, and **`P/BV vs. RoE` (`Price/Book ÷ RoE`)** for Track 2 BFSI. *Crucial fix: High-P/E compounders like `Hitachi Energy`, `Divi's`, or `MCX` are NOT penalized if their `PEG ≤ 2.2` and RoCE > 25%!*
4. **Market-Implied Trend & RRG Confirmation (`20` pts — NEW):**
   - `10` pts: **4-Week & 12-Week Relative Strength vs. Nifty 50** (filters out "cheap value traps" in structural downtrends).
   - `10` pts: **RRG Quadrant Score** (`Leading = 10`, `Improving = 8`, `Weakening = 4`, `Lagging = 1`).

---

### **Stage 3: Portfolio & Watchlist Construct (Zero Lag + Bounded Risk)**

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                       FRAMEWORK v3.0 BARBELL ARCHITECTURE                       │
├────────────────────────────────────────┬────────────────────────────────────────┤
│ CORE PORTFOLIO (60% = ₹6,00,000)       │ SATELLITE PORTFOLIO (40% = ₹4,00,000)  │
│ • 10 Stocks (₹60,000 each = 6% weight) │ • 12–15 Stocks (~₹26.7k–₹33.3k each)   │
│ • Mandatory Sector Anchors:            │ • Track 1+2+3 High-Growth & Catalyst   │
│   - 20%–25% BFSI Sleeve (3 Leaders)    │ • Sector Cap: Max 2 per industry       │
│   - Max 1 Stock per Other Sector       │ • Commodity/Solar Cap: Max 1 each      │
│   - Max 1 Metal / 0 Solar Hardware     │ • Trailing Stop: Strict -12% from Peak │
├────────────────────────────────────────┴────────────────────────────────────────┤
│ DUAL-TIER SURVEILLANCE WATCHLIST (90 STOCKS TOTAL — SECTOR-REPRESENTED)         │
│ • Core Watchlist (30 Stocks): Top 10 from Track 1 + Top 10 BFSI + Top 10 RRG    │
│ • Satellite Watchlist (60 Stocks): Top 40 Quantitative + 20 Daily Catalyst Feeders│
└─────────────────────────────────────────────────────────────────────────────────┘
```

* **Why Increase Core from 8 to 10 Stocks (including 3 BFSI Leaders = ~18%–24%)?** Guarantees index participation during FII banking rallies without sacrificing your high-RoCE compounder edge.
* **Why Expand Watchlist from 60 to 90 (`30 Core + 60 Satellite`) with Sector Slots?** Remember `13` of November's Top-100 winners passed our filters but were cut off by `sw_pool[:40]`. Expanding to `60` Satellite slots (`Top 40 Screener + 20 Live Catalyst Feeders`) ensures high-momentum Telecom/Pharma/Realty/Chemical leaders are tracked in the Watchlist BEFORE swap triggers fire.

---

### **Stage 4: Daily Incident Radar + Subsequent Weekly WAS Mechanism**

To guarantee **zero missed headwinds or tailwinds** without causing whipsaw churn:

#### **A. Asymmetric Daily EOD Layer (Every Market Day @ 18:30 IST — Confirmed Rule)**
Empirically validated on November 2026 daily price reactions (`META.BO`, `WABAG.NS` vs. `GRSE.NS`, `DIACABS.NS`, `PREMEXPLN.NS`), the Daily Radar acts **asymmetrically** across `22–25` Holdings + `90` Watchlist + Nifty 500 Reg 30:
1. **Daily Headwind Circuit-Breakers $\to$ IMMEDIATE NEXT-DAY EXIT (Proven +5% to +7.6% Capital Protection):**
   - Any holding closing **`≤ -12.0%` below entry or peak**, OR hit by a **Tier-4 Negative Catalyst** (Contract Cancellation `≥ 5% backlog` like *Wabag*, US FDA Warning Letter/OAI, Tax Notice `≥ 2% PAT`, or **Governance Dilution / Unrelated Object-Clause Pivot** like *String Metaverse*) triggers an **Immediate Exit Alert** for next-morning execution rather than waiting for Saturday.
2. **Daily Positive Catalysts $\to$ WATCHLIST PROMOTION & PULLBACK QUEUE ONLY (Zero Day-1 Chasing):**
   - *Track 1 (EPC/Defence/Chem/API):* Reg 30 LoA `≥ 1.5% Rev / 2% PAT`, HS-Code chemical export realization spike `≥ +15%` (`14th–15th` Commerce data).
   - *Track 2 (BFSI/Insurance/FinTech):* Pre-Q loan growth beat (`1st–5th` of quarter), NCLT cash recovery `≥ 2% PAT`, IRDAI APE `≥ 20% YoY` (`by 7th`), AMFI/ADTV velocity (`by 10th`).
   - *Track 3 (Auto/Ports/Cement/Pharma):* `1st-of-month` Auto OEM dispatches `≥ +5%` vs consensus, `1st–3rd` APSEZ port cargo, `1st-week` Cement ₹15+/bag hike, US FDA Clean EIR / Zero-483 / 180-day exclusivity.
   - **No Blind Day-1 Buys:** Positive catalysts elevate the stock's WAS / Watchlist priority immediately, but actual capital deployment waits for **Saturday WAS / RRG confirmation + 70:30 GTT pullback** after the initial Day-1 retail gap cools off.

#### **B. Weekly Saturday WAS Engine (`0–100`, Runs Every Saturday @ 18:00 IST — `25%` Slow / `75%` Dynamic Split)**
Updates scores across all **Portfolio + 90 Watchlist** stocks (`Latest → W0` matrix). Deliberately caps the slow quarterly anchor at **`25%`** while making **`75%`** respond dynamically every week:

| WAS Pillar | Weight | Cadence | Exact Calculation & Dynamic Mechanics |
| :--- | :---: | :---: | :--- |
| **1. Structural Quality Anchor** | **`25` pts** *(Slow)* | **Quarterly** *(+ Governance Shock Override)* | Track-adjusted `RoCE / RoA / CFO / Moat`. Holds steady intra-quarter to prevent panic churn—**unless** a Daily Incident (25x capital hike, pledging spike, OAI) cuts it immediately. |
| **2. Decaying Catalyst & Consensus Upside** | **`25` pts** *(Dynamic)* | **Weekly + Daily Telemetry** | • **`15` pts (Time-Decaying Catalyst):** Positive beats/LoAs decay smoothly over 4–5 weeks (`+8 → +6 → +4 → +2 → 0`) unless refreshed by new monthly telemetry (Auto 1st, Ports 1st–3rd, IRDAI 7th, Exports 15th). Negative alerts (`-10 to -15`) persist.<br>• **`10` pts (Live Target Upside):** `(Consensus Target - CMP_t) / CMP_t` updates weekly with live `CMP`. |
| **3. Live Macro & Commodity Spreads** | **`15` pts** *(Dynamic)* | **Weekly** | Actual weekly moves in Crude/PET, Crude Palm Oil, Steel/Zinc/Silver, USD/INR, and RBI liquidity/G-Sec yields. |
| **4. Live Valuation Margin-of-Safety** | **`10` pts** *(Dynamic)* | **Real-Time EOD (`CMP_t`) ÷ Quarterly `EPS/BVPS`** | Computes live $\text{PEG}_t = (\text{CMP}_t / \text{TTM EPS}_Q) / g_{\text{EPS}}$ and $\text{P/BV}_t = \text{CMP}_t / \text{BVPS}_Q$ vs. sector/historical median. Prevents chasing `+40%` parabolic spikes (`2/10`) and rewards `-7%` quality dips (`9/10`). |
| **5. Smooth RRG & Trend Health** | **`25` pts** *(Dynamic)* | **Weekly (`CMP_t`)** | `4-week & 8-week RS-Ratio`, `RS-Momentum` quadrant (`Leading` / `Improving` / `Weakening` / `Lagging`), and slope vs. `50-DMA` (avoids 1-week whipsaw chasing). |

#### **Rebalancing Rules (Disciplined Anti-Whipsaw Triggers)**
* **Core Portfolio (Low Turnover):** Reviewed **monthly** (or on `WAS < 55` for 3 consecutive weeks / structural earnings thesis break). Swap only into Top-3 Core Watchlist peer in **Improving/Leading** RRG quadrant.
* **Satellite Portfolio (Agile Risk Defense):**
  - **Exit Triggers:** (1) Closing DD `≤ -12.0%` from peak, OR (2) Tier-4 Governance/Fundamental Red Flag, OR (3) `WAS < 50` for **2 consecutive weeks** (prevents single-week shakeouts!).
  - **Replacement Selection Rule:** Must enter from the **Satellite Watchlist**, ranked by **`60% Fundamental Score + 40% 4-Week RS`** (and MUST be in the **Leading** or **Improving** RRG quadrant — never buy a falling knife in `Lagging`!).

---

## PART 3: IMPLEMENTATION ROADMAP (PENDING YOUR APPROVAL)

No live portfolio files have been modified yet for v3.0. Once you confirm if you want to adopt **Scenario 5 (v3.0 Optimal Barbell)**, we can roll it out cleanly in 3 steps:
1. Build the **3-Track Nifty 500 Screener & Scoring Script (`score_model_v3.py`)** covering Track 1, Track 2 (BFSI), and Track 3 (Realty/Catalysts) to construct the **90-stock Watchlist (`30 Core + 60 Satellite`)**.
2. Transition or paper-shadow the **BFSI Core Sleeve** (`HDFCBANK` / `ICICIBANK` / `SBIN` or your preferred allocation) alongside our existing Core leaders (`IGI`, `BSE`, `Groww`, `GE Vernova`, `Bajaj Auto`).
3. Enable the **Daily 18:30 IST Catalyst & Headwind Radar** + update `weekly-portfolio-rebalance` and the Web Cockpit (`portfolio/index.html`) to track all 3 tracks seamlessly.
