# OUT-OF-SAMPLE TEST: `21-NOV-2026` v3.0 BASE PORTFOLIO & 2-WEEK FORWARD VALIDATION
**Construction Cutoff:** `21-Nov-2026` *(Strictly using prices & metrics `≤ 20-Nov-2026` close; ZERO look-ahead)*  
**Forward Evaluation Window:** **2 Weeks** (`W1: 23-Nov to 27-Nov-2026` | `W2: 30-Nov to 04-Dec-2026`)  
**WAS Formula Used:** `25%` Slow Structural Anchor / `75%` Dynamic Weekly (`25` Decaying Catalyst & Target Upside / `15` Macro / `10` Live `CMP/EPS` Valuation / `25` Smooth 4W/8W RRG)

---

## 1. EXECUTIVE PERFORMANCE SUMMARY (ZERO LOOK-AHEAD RESULT)

| Checkpoint | Portfolio NAV | Cum. Return | Core (`10` Stocks) | Satellite (`15` Stocks) | Nifty 50 Index | Active Alpha | Peak-to-Trough Max DD |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Base (`21-Nov` / `20-Nov` Close)** | `₹10,00,000` | `0.00%` | `₹6,00,000` | `₹4,00,000` | `25,800.60` (`0.00%`) | `0.00%` | `0.00%` |
| **Forward W1 (`27-Nov-2026` Close)** | `₹9,94,758` | `-0.52%` | `₹5,96,861` (`-0.52%`) | `₹3,97,897` (`-0.53%`) | `25,607.20` (`-0.75%`) | **`+0.23%`** | `-1.11%` (`25-Nov`) |
| **Forward W2 (`04-Dec-2026` Close)** | **`₹10,14,444`** | **`+1.44%`** | **`₹6,06,164` (`+1.03%`)** | **`₹4,08,280` (`+2.07%`)** | `25,698.90` (`-0.39%`) | **`+1.84%`** | `-1.11%` (`0` stops hit) |

*Note: Portfolio peaked intraday/closing at **`₹10,27,325` (`+2.73%`) on `02-Dec-2026`** prior to the RBI's surprise `+50 bps` rate hike on `04-Dec-2026` (`5.50% → 6.00%`), yet finished the 2-week period **`+184 bps` ahead of Nifty 50** with only a **`-1.11%`** maximum drawdown.*

---

## 2. BASE PORTFOLIO CONSTRUCTED STRICTLY AS OF `21-NOV-2026`

Using `score_model_v3.py` gates (`MCap ≥ ₹10,000 Cr` Core, `Leading`/`Improving` RRG as of `20-Nov-2026`, `20%–25%` Track 2 BFSI sleeve, max 1 non-BFSI sector in Core, max 1 Metal/0 Solar in Core):

### **A. Core Portfolio (10 Stocks × `₹60,000` = `₹6,00,000` / `60%`)**
| # | Symbol | Track | Industry | `20-Nov` Entry (₹) | `20-Nov` RRG | `21-Nov` WAS | `27-Nov` W1 CMP (Ret / WAS) | `04-Dec` W2 CMP (Ret / WAS) | W2 RRG Quad |
| :-: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **MAHABANK.NS** | Track 2 | Financial Services | `₹99.45` | `Leading` | **83.8** | `₹95.73` (`-3.74%` / **75.7**) | `₹99.99` (`+0.54%` / **77.6**) | `Weakening` |
| 2 | **ICICIBANK.NS** | Track 2 | Financial Services | `₹1,640.00` | `Leading` | **80.9** | `₹1,593.40` (`-2.84%` / **74.2**) | `₹1,663.00` (`+1.40%` / **75.2**) | `Weakening` |
| 3 | **HDFCBANK.NS** | Track 2 | Financial Services | `₹846.00` | `Leading` | **78.8** | `₹857.25` (`+1.33%` / **73.2**) | `₹862.10` (`+1.90%` / **72.4**) | `Weakening` |
| 4 | **SIGNATURE.NS** | Track 3 | Realty | `₹859.40` | `Leading` | **84.7** | `₹846.25` (`-1.53%` / **82.1**) | `₹867.55` (`+0.95%` / **81.3**) | `Weakening` |
| 5 | **KALYANKJIL.NS** | Track 1 | Consumer Durables | `₹638.70` | `Improving` | **80.5** | `₹659.50` (`+3.26%` / **79.4**) | `₹677.50` (**`+6.07%`** / **78.6**) | `Weakening` |
| 6 | **ASAHIINDIA.NS** | Track 1 | Auto Components | `₹1,163.60` | `Leading` | **78.9** | `₹1,158.20` (`-0.46%` / **72.5**) | `₹1,164.80` (`+0.10%` / **70.9**) | `Weakening` |
| 7 | **DEEPAKFERT.NS** | Track 3 | Chemicals | `₹1,437.20` | `Improving` | **74.0** | `₹1,446.90` (`+0.67%` / **74.2**) | `₹1,521.50` (**`+5.87%`** / **70.1**) | `Lagging` |
| 8 | **SKYGOLD.NS** | Track 1 | Luxury Goods | `₹874.90` | `Improving` | **71.9** | `₹838.50` (`-4.16%` / **64.5**) | `₹893.45` (`+2.12%` / **70.9**) | `Improving` |
| 9 | **AJANTPHARM.NS** | Track 1 | Healthcare | `₹3,317.70` | `Improving` | **70.0** | `₹3,360.60` (`+1.29%` / **69.1**) | `₹3,305.70` (`-0.36%` / **69.1**) | `Improving` |
| 10 | **RRKABEL.NS** | Track 1 | Capital Goods | `₹1,810.20` | `Improving` | **70.0** | `₹1,827.40` (`+0.95%` / **69.4**) | `₹1,659.50` (`-8.33%` / **69.0**) | `Improving` |

---

### **B. Satellite Portfolio (15 Stocks × `₹26,666.67` = `₹4,00,000` / `40%`)**
| # | Symbol | Track | Industry | `20-Nov` Entry (₹) | `20-Nov` RRG | `21-Nov` WAS | `27-Nov` W1 CMP (Ret / WAS) | `04-Dec` W2 CMP (Ret / WAS) | W2 RRG Quad |
| :-: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **KANOHAR.NS** | Track 1 | Electrical Equip. | `₹1,034.15` | `Leading` | **81.4** | `₹1,028.05` (`-0.59%` / **77.5**) | `₹1,017.90` (`-1.57%` / **75.9**) | `Improving` |
| 2 | **FIEMIND.NS** | Track 1 | Auto Parts | `₹2,137.20` | `Leading` | **78.2** | `₹2,062.60` (`-3.49%` / **70.9**) | `₹2,044.60` (`-4.33%` / **70.6**) | `Weakening` |
| 3 | **AXISBANK.NS** | Track 2 | Financial Services | `₹1,446.00` | `Leading` | **77.0** | `₹1,380.10` (`-4.56%` / **75.5**) | `₹1,443.00` (`-0.21%` / **71.1**) | `Weakening` |
| 4 | **HUDCO.NS** | Track 2 | Financial Services | `₹162.91` | `Improving` | **76.8** | `₹155.64` (`-4.46%` / **68.6**) | `₹151.14` (`-7.22%` / **68.2**) | `Lagging` |
| 5 | **M&M.NS** | Track 1 | Auto Components | `₹3,545.00` | `Leading` | **76.3** | `₹3,450.00` (`-2.68%` / **69.2**) | `₹3,385.00` (`-4.51%` / **69.6**) | `Weakening` |
| 6 | **GULFOILLUB.NS** | Track 1 | Spec. Chemicals | `₹1,149.30` | `Improving` | **72.5** | `₹1,150.30` (`+0.09%` / **70.1**) | `₹1,077.40` (`-6.26%` / **61.1**) | `Lagging` |
| 7 | **SOLARINDS.NS** | Track 1 | Chemicals | `₹18,710.00` | `Improving` | **71.6** | `₹19,450.00` (`+3.96%` / **70.3**) | `₹20,040.00` (**`+7.11%`** / **70.5**) | `Improving` |
| 8 | **WAAREEENER.NS** | Track 1 | Solar / CapGoods | `₹2,461.00` | `Improving` | **71.4** | `₹2,377.00` (`-3.41%` / **64.4**) | `₹2,326.00` (`-5.49%` / **70.6**) | `Improving` |
| 9 | **KHAZANCHI.BO** | Track 1 | Luxury Goods | `₹707.45` | `Improving` | **71.0** | `₹706.75` (`-0.10%` / **70.6**) | `₹712.15` (`+0.66%` / **70.6**) | `Improving` |
| 10 | **DSSL.NS** | Track 1 | IT Services | `₹1,033.75` | `Improving` | **69.7** | `₹1,015.10` (`-1.80%` / **62.6**) | `₹1,130.90` (**`+9.40%`** / **74.1**) | `Improving` |
| 11 | **VADILALIND.NS** | Track 1 | Packaged Foods | `₹6,978.00` | `Improving` | **69.0** | `₹6,934.00` (`-0.63%` / **68.5**) | `₹7,312.50` (**`+4.79%`** / **66.9**) | `Improving` |
| 12 | **RSL.NS** | Track 1 | Steel | `₹159.01` | `Improving` | **68.4** | `₹157.44` (`-0.99%` / **67.9**) | `₹166.93` (**`+4.98%`** / **66.1**) | `Improving` |
| 13 | **SYNCOMF.BO** | Track 1 | Pharma | `₹21.96` | `Improving` | **68.2** | `₹24.01` (**`+9.34%`** / **73.8**) | `₹29.96` (**`+36.43%`** / **79.7**) | **`Leading`** |
| 14 | **BEPL.NS** | Track 1 | Chemicals | `₹110.04` | `Improving` | **66.6** | `₹108.75` (`-1.17%` / **66.5**) | `₹109.24` (`-0.73%` / **65.8**) | `Improving` |
| 15 | **KNACK.NS** | Track 1 | Packaging | `₹199.64` | `Improving` | **65.3** | `₹204.88` (`+2.62%` / **68.4**) | `₹195.63` (`-2.01%` / **59.9**) | `Lagging` |

---

## 3. CHRONOLOGICAL DAILY & WEEKLY TRIGGERS APPLIED (23-NOV TO 04-DEC-2026)

| Date | Daily / Weekly Trigger Fired | Trigger Type | Action Taken Under Asymmetric Rules | Outcome by `04-Dec-2026` |
| :--- | :--- | :---: | :--- | :--- |
| **`23-Nov` (Mon)** | `SKYGOLD.NS` fell `-6.34%` intraday/close (Nifty `-1.75%`); `JSLL.NS` (`+7.33%`) hit Watchlist surge queue | Daily Negative Watch + Pos Queue | Checked Reg 30: zero cancellation/governance shock & above `-12%` stop $\to$ **Held `SKYGOLD`** | `SKYGOLD` rebounded from `₹819` to **`₹893.45` (`+2.12%`)** |
| **`26-Nov` (Thu)** | `MAHABANK.NS` `-4.57%`; **`SHAILY.NS (+16.33%)`, `ACE.NS (+8.79%)`, `MCX.NS (+7.57%)`, `BSE.NS (+5.70%)`** flagged | Daily Negative Watch + Pos Queue | No dilution/NPA shock on `MAHABANK` $\to$ **Held**; Positive breakouts **queued for Saturday WAS (No Day-1 Chase)** | `MAHABANK` recovered to **`+0.54%`**; `MCX`/`SHAILY` held gains |
| **`27-Nov` (Fri)** | `ANGELONE.NS (+5.03%)`, `JSLL.NS (+6.32%)` surged; External `META.BO` issued 25x capital hike postal ballot | Daily Governance & Pos Queue | `META.BO` never entered `21-Nov` v3.0 Construct (filtered out upstream by Quality/Margins) | Avoided `-13.03%` circuit trap entirely |
| **`28-Nov` (Sat)** | **Weekly WAS Run #1 (`27-Nov` close)** | Weekly Re-Audit | Applied `20%` catalyst decay (`1.0→0.8`) & live `CMP` ratios. NAV `₹9,94,758 (-0.52% vs Nifty -0.75%)`. **0 exits triggered.** | Outperformed Nifty by `+23 bps` in down week |
| **`30-Nov` (Mon)** | `IGIL.NS (+9.60%)`, `LUMAXTECH.NS (+7.37%)`, `BAJAJHLDNG (+7.31%)`, `MCX (+5.15%)` | Daily Pos Queue | Elevated `IGIL` / `MCX` atop Watchlist replacement queue | Watchlist readiness prepared |
| **`01-Dec` (Tue)** | **1st-of-Month Auto & Port Telemetry:** `BAJAJ-AUTO` Nov domestic 2W `-11%`; `ADANIPORTS` Nov cargo `50 MMT (+22% YoY)` | Sector Calendar Check | Confirmed auto domestic softness (kept Core auto exposure focused in `ASAHIINDIA` & `M&M` rather than over-allocating `BAJAJ-AUTO`) | Portfolio avoided `-5.8%` `BAJAJ-AUTO` slide |
| **`03-Dec` (Thu)** | `VADILALIND.NS (-7.75%)` and `SYNCOMF.BO (-6.12%)` pulled back after rally | Daily Negative Watch | Verified no Reg 30 negative filing & well above `-12%` stop (`SYNCOMF` still `+36%`) $\to$ **Held** | Both stayed profitable (`SYNCOMF +36.43%`, `VADILAL +4.79%`) |
| **`04-Dec` (Fri)** | **RBI MPC Surprise `+50 bps` Repo Hike (`5.50% → 6.00%`)** + `GROWW.NS (+5.02%)` | Macro Regime Shift | Pillar 3 Macro calibrated (`HDFCBANK`/`ICICIBANK` raised to `13.5` on NIM boost; `LODHA`/`HUDCO` trimmed to `10.0`) | Portfolio ended **`+1.44%` vs Nifty `-0.39%` (`+1.84%` Alpha)** |
| **`05-Dec` (Sat)** | **Weekly WAS Run #2 (`04-Dec` close)** | Weekly Re-Audit | **`KNACK.NS` dropped to `WAS 59.9 (Lagging)`** & **`GULFOILLUB` to `61.1 (Lagging)`** $\to$ placed on 2-week Watchlist probation (`<50` triggers swap into `SYNCOMF`/`SHAILY`/`MCX`). | `0` stops tripped; clean transition into W3 |
