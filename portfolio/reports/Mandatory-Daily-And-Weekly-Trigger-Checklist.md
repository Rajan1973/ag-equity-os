# MANDATORY DAILY & WEEKLY TRIGGER CHECKLIST
**Document ID:** `CHECKLIST-TRIGGERS-V3`  
**Scope:** Rajan Equity Portfolio OS (`Active Holdings` + `90-Stock Watchlist` + `Nifty 500 Incident Radar`)  
**Policy:** Asymmetric Daily/Weekly Split (Daily Negative = Immediate Exit Action | Daily Positive = Watchlist/Queue for Saturday WAS & 70:30 Pullback)

---

## PART 1: MANDATORY DAILY CHECKLIST (WEEKDAYS @ 18:30 IST EOD)

Every trading day after market close (`18:30 IST`), `daily_incident_radar.py` + Reg 30 / News screening MUST check the following three tiers:

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                       DAILY 18:30 IST TRIAGE PROTOCOL                                │
├──────────────────────────┬──────────────────────────┬────────────────────────────────┤
│ LAYER 1: STOCK TRIGGERS  │ LAYER 2: SECTOR TRIGGERS │ LAYER 3: MACRO & LIQUIDITY     │
│ • -12% Trailing Stop     │ • 1st: Auto Dispatches   │ • Nifty 50 vs 20/50-DMA        │
│ • ≤ -4.5% Single-Day Drop│ • 1–3: APSEZ/Port Cargo  │ • FII / DII Cash Flow (₹ Cr)   │
│ • Reg 30 ≥1.5%R / ≥2%PAT │ • 1–5 Q: Bank Pre-Q Adv. │ • India VIX Regime             │
│ • Cancel / FDA OAI / Tax │ • 7th: IRDAI APE Data    │ • USD/INR & Brent Crude        │
│ • Governance / Dilution  │ • 14–15: Trade/HS Exports│ • RBI Policy / Liquidity Def.  │
└──────────────────────────┴──────────────────────────┴────────────────────────────────┘
```

### 1.1 Stock-Level Mandatory Daily Triggers
| Check Category | Exact Condition / Threshold | Source | Mandatory Action Rule |
| :--- | :--- | :--- | :--- |
| **Trailing Stop-Loss Breach** | Closing drawdown $\le -12.0\%$ from entry OR from highest close since entry (Satellite holdings) | NSE/BSE EOD Close | **IMMEDIATE NEXT-DAY EXIT.** Rotate from highest-ranked `Leading`/`Improving` Watchlist candidate. |
| **Abnormal Single-Day Drop** | Single-day decline $\le -4.5\%$ (unexplained by Nifty/Sector drop) OR `-5%` lower-circuit lock | NSE/BSE EOD + Volume | **EMERGENCY AUDIT.** Inspect BSE/NSE corporate announcements immediately before next open. |
| **Order Cancellation / Deferral** | Client cancels/defers tender or LoA $\ge 5\%$ of order book OR $\ge 1.5\%$ of FY revenue (e.g. *VA Tech Wabag* 14-Nov) | BSE/NSE Reg 30 | **IMMEDIATE NEXT-DAY EXIT / REVIEW.** Deduct `-10 to -15` WAS pts; override Saturday wait. |
| **Regulatory / US FDA Shock** | US FDA **OAI**, **Import Alert**, or **Warning Letter**; SEBI/RBI operational ban; GST/Tax demand $\ge 2\%$ of PAT | Reg 30 / US FDA Portal | **IMMEDIATE NEXT-DAY EXIT** (for OAI/RBI ban) or Risk Provisioning Audit (tax notices). |
| **Governance & Capital Dilution** | Postal ballot / Board approval for $>15\%$ equity dilution, unrelated business-object pivot (e.g. *String Metaverse* 27-Nov), Auditor resignation, Promoter pledge $>15\%$ | Reg 30 / Postal Ballot | **IMMEDIATE NEXT-DAY EXIT.** Governance break invalidates fundamental anchor (`Score → 0`). |
| **Positive Material Catalyst** | Binding LoA $\ge 1.5\%$ Rev / $\ge 2\%$ PAT; Capex/Funding $\ge ₹500\text{ Cr}$; US FDA Zero-483/EIR or 180-Day Exclusivity; NCLT Recovery $\ge 2\%$ PAT | Reg 30 / US FDA / NCLT | **NO DAY-1 CHASING.** Promote to Priority Watchlist / Increase Catalyst score; queue for Saturday WAS + 70:30 GTT pullback. |
| **Accumulation Volume Footprint** | Closing gain $\ge +4.5\%$ on delivery volume $\ge 2.5\times$ 20-day average | NSE Bhavcopy / Delivery | Flag for Saturday **RRG Improving $\to$ Leading** breakout verification. |

### 1.2 Sector-Level Daily & Calendar Telemetry Triggers
| Release Window | Sector | Exact Data Point Checked | Hurdle / Action Signal |
| :--- | :--- | :--- | :--- |
| **Daily Rolling** | **FMCG / Chem / Metals** | **Brent Crude**, **Crude Palm Oil (BMD)**, **Silver (`SI=F`)**, **Zinc/Copper**, **Steel HRC** | Sustained $\ge 10\%$ 30-day drop in CPO/Crude $\to$ Tailwind for FMCG/Paints/Tyres; sharp metal/silver drop $\to$ Headwind alert for *Hindustan Zinc* / Metal names. |
| **1st of Every Month** *(10:00–14:00 IST)* | **Auto & Ancillaries** | Monthly wholesale dispatches (`Bajaj Auto`, `Maruti`, `M&M`, `TVS`, `Hero`, `Eicher`) — Domestic vs. Export split | Volume beat $\ge +5\%$ YoY/MoM $\to$ Tailwind; Domestic contraction $\ge -8\%$ $\to$ Hold Tranche-2 GTT bids (e.g. *Bajaj Auto* 01-Dec). |
| **1st to 3rd of Month** | **Ports & Logistics** | **APSEZ (`ADANIPORTS`)** monthly cargo throughput (MMT) + **IPA** 12 major ports traffic | Cargo growth $\ge +10\%$ YoY (e.g. `+22% YoY` / `50 MMT` Nov 2026) $\to$ Validates infra/export momentum. |
| **1st to 7th of Month** | **Cement & Building Mat.** | Broker monthly **50kg Cement Bag Dealer Surveys** (North, South, East, West, Central) | Sustained net hike $\ge ₹15\text{–}20/\text{bag}$ $\to$ `+4–6%` EBITDA inflection; price cuts $\to$ Weakening flag. |
| **1st to 5th of Quarter** *(Jan, Apr, Jul, Oct)* | **Banking & NBFCs (Track 2)** | Reg 30 Provisional Updates: **Gross Advances YoY/QoQ**, **Deposits**, **CASA %**, **CD Ratio** | Advances beating deposits + peer average by $\ge 300\text{ bps}$ with stable CASA $\to$ Track 2 Top Priority. |
| **1st to 5th of Quarter** | **Retail & Jewellery** | `Titan`, `Kalyan`, `Trent`, `DMart` Qtrly Standalone Revenue YoY %, **SSSG %**, Net Store Additions | Standalone revenue $\ge +20\%$ YoY or SSSG beat $\to$ Validates Satellite retention/addition. |
| **By 7th of Every Month** | **Life & General Insurance** | **IRDAI** monthly **First-Year Individual NBP** & **APE Growth YoY %** | Retail APE $\ge +20\%$ YoY $\to$ Guarantees VNB margin expansion ahead of quarterly results. |
| **By 10th of Every Month** | **FinTech, Exchanges & AMCs** | **AMFI** monthly equity net inflows & SIP book; **CDSL/NSDL** active demat additions; **NSE/BSE Options/Cash ADTV** | Record SIP/ADTV expansion $\ge +15\%$ YoY $\to$ Direct tailwind for *BSE*, *Groww*, *MCX*, *Angel One*, *CDSL*. |
| **14th to 15th of Every Month** | **Pharma (API) & Spec. Chem** | **Ministry of Commerce Quick Estimates** (`Drugs & Pharma`, `Organic/Inorganic Chemicals`) + **8-Digit HS Code Realizations (`₹/kg`)** | Molecule export volume $\ge +20\%$ YoY OR realization $\ge +15\%$ MoM $\to$ Early warning for *Granules*, *IOLCP*, *Clean Science*, *Deepak Fert*, *Krishana*. |

### 1.3 Macro & Liquidity Mandatory Daily Triggers
| Macro Metric | Daily Alert Threshold / Regime | Direct Portfolio / Sector Impact Rule |
| :--- | :--- | :--- |
| **Nifty 50 Trend & `50-DMA`** | Nifty closing below `20-DMA` AND `50-DMA` (`Risk-Off` regime) | Freeze new Tranche-1 Satellite aggressive entries; raise cash buffer (`70:30` split shifts toward `50:50` patience). |
| **FII vs. DII Cash Market Flows (`₹ Cr`)** | 3-day rolling FII net flow flips `> +₹5,000 Cr` (Inflow) OR `< -₹5,000 Cr` (Outflow) | Heavy FII inflows disproportionately drive Mega-Cap Banks/IT (Track 2 Core must stay `≥18–24%`); heavy FII outflows favor DII-backed domestic midcap resilience. |
| **India VIX Volatility Regime** | `VIX < 14` (Complacent Bull) • `14–18` (Normal) • **`VIX > 18` (Stress)** | When `VIX > 18`, tighten trailing stop alerts and pause chasing high-beta (`>1.4`) small-caps. |
| **USD / INR Exchange Rate** | Weekly rupee depreciation `> 1.0%` (or breach above key psychological handle, e.g. `93.00+`) | Direct margin tailwind for **IT Services** (*Coforge*), **US Pipes/Exporters** (*Welspun Corp*), **API/CDMO** (*Shaily*, *Divi's*, *IGIL*). |
| **RBI Policy Rate & Liquidity** | Unexpected MPC Rate/CRR Action (`e.g., 04-Dec +50 bps hike to 6.00%`) OR Banking System Liquidity Deficit `> ₹1.5L Cr` | Tightening penalizes high-leverage Realty/NBFCs & sub-investment borrowers; widens NIMs for deposit-rich Tier-1 Banks (*HDFC Bank*, *ICICI Bank*). |

---

## PART 2: MANDATORY WEEKLY CHECKLIST (SATURDAYS @ 11:00 IST — `weekly_was_engine.py`)

Every Saturday post-market, **BEFORE** generating `WAS_Weekly_Brief_YYYY-MM-DD.md` and pushing to GitHub Pages, the engine MUST execute these **7 mandatory weekly checks**:

1. **Pillar 1 — Structural Quality Re-Audit (`25` pts):**
   - Check if any holding's quarterly result (`Q1–Q4`), `CFO/EBITDA` (`<0.60`), or `Gross Margin Delta` (`< -150 bps`) broke during the week. Apply immediate point haircut if deteriorated.
2. **Pillar 2 — Catalyst Time-Decay & Live Target Upside (`25` pts = `15 + 10`):**
   - Apply mandatory `20%/week` decay to aging positive catalysts (`Week 0: 100% → Week 1: 80% → Week 2: 60% → Week 3: 40% → Week 4+: 25% floor`) unless refreshed by new filings or monthly telemetry.
   - Recompute **Live Consensus Target Upside**: `(Target_Mean - CMP_Friday) / CMP_Friday`. Flag any stock where upside turns `< +5%` (fully priced).
3. **Pillar 3 — Weekly Macro & Commodity Spread Calibration (`15` pts):**
   - Score each sector based on that week's **RBI Form A Alternate-Friday Credit Growth**, **Brent/CPO/Silver/Steel** weekly `%` delta, **USD/INR**, and **FII Cash Flow direction**.
4. **Pillar 4 — Real-Time Valuation Margin-of-Safety (`10` pts):**
   - Recompute **Live `P/E_t = CMP_Friday / EPS_Q`**, **Live `PEG_t`**, and **Live `P/BV_t = CMP_Friday / BVPS_Q`** for every stock. Down-rank parabolic movers whose `Live PEG_t` expanded $>25\%$ above sector median.
5. **Pillar 5 — Smooth 4W & 8W JdK RRG Quadrant & Trend Audit (`25` pts):**
   - Recompute `RS-Ratio` (8-week relative trajectory) and `RS-Momentum` (2W vs 4W acceleration) against Nifty 50. Assign every stock to `Leading`, `Improving`, `Weakening`, or `Lagging`.
6. **Sector Cap & Portfolio Hygiene Audit:**
   - Verify **Financials `≤ 25%`**, **Every Other Sector `≤ 20%`**, **Metals `≤ 1` Core + `1` Sat**, **Solar Hardware `= 0` Core + `≤ 1` Sat**.
   - Check **2-Week Consecutive `WAS < 50`** rule on Satellite holdings and **Month-End Review (`WAS < 55` for 3 wks)** on Core holdings.
7. **Watchlist-to-Portfolio Promotion Check (Zero Look-Ahead):**
   - Rank the **90-Stock Watchlist (`30 Core + 60 Satellite`)** by **`60% Fundamental Score + 40% 4-Week RS`**, filtering strictly for **`Leading` or `Improving`** RRG quadrant, to pre-stage Monday's exact swap candidate if any exit trigger fired.
