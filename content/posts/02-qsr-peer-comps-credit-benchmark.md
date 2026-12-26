---
title: "QSR Peer Comps & Credit Benchmark: Starbucks, McDonald's, Chipotle & Domino's"
date: 2026-12-26
tags:
  - credit-risk
  - valuation
  - comps
  - excel-model
  - qsr
---

To build practical fluency across both **credit risk analysis** and **relative valuation**, I built a clean 2-tab peer benchmarking model in Excel from scratch comparing four major public restaurant chains: **Starbucks (SBUX)**, **McDonald's (MCD)**, **Chipotle (CMG)**, and **Domino's (DPZ)**.

Every financial input was extracted directly from each company's latest official **SEC Form 10-K** (SBUX FY2026; MCD, CMG, and DPZ FY2025) and paired with official same-day closing stock prices as of **December 21, 2026**.

> **Download the Excel Model:** [QSR_Comps_Credit_Benchmark.xlsx](../attachments/QSR_Comps_Credit_Benchmark.xlsx) *(2 tabs: `Raw Inputs` + `Comps & Credit Dashboard` with embedded Profitability vs. Leverage and Valuation Multiples charts)*

![QSR Peer Comps & Credit Benchmarking Dashboard](../attachments/qsr-comps-credit-dashboard.png)

---

## 1. Executive Benchmark Snapshot

*USD in millions (\$M), except percentages and multiples. Market closes as of December 21, 2026.*

| Company | Revenue (\$M) | YoY Growth | EBITDA Margin | FCF (\$M) | Total Debt / EBITDA | Net Debt / EBITDA | Interest Coverage | EV / EBITDA | P / E |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Starbucks (SBUX)** | \$37,910.6 | +2.0% | 13.9% | \$3,724.8 | 2.5x | 1.8x | 9.9x | 24.2x | 46.8x |
| **McDonald's (MCD)** | \$26,885.0 | +3.7% | 54.3% | \$7,186.0 | 2.7x | 2.7x | 9.2x | 16.5x | 23.6x |
| **Chipotle (CMG)** | \$11,925.6 | +5.4% | 19.3% | \$1,447.6 | 0.0x | -0.2x | NM | 20.9x | 31.5x |
| **Domino's (DPZ)** | \$4,940.0 | +5.0% | 21.1% | \$671.5 | 4.6x | 4.5x | 5.3x | 16.5x | 20.8x |
| **Peer Median** | **\$19,405.3** | **+4.3%** | **20.2%** | **\$2,586.2** | **2.6x** | **2.3x** | **9.2x** | **18.7x** | **27.5x** |
| *Peer Mean* | *\$20,415.3* | *+4.0%* | *27.1%* | *\$3,257.5* | *2.5x* | *2.2x* | *8.2x* | *19.5x* | *30.7x* |

*Why I anchor on the **Peer Median** rather than the Mean:* McDonald's 54.3% EBITDA margin outlier pulls the 4-peer Mean (27.1%) higher than three of the four companies, while Starbucks's 46.8x turnaround P/E skews the P/E Mean (30.7x). The Median (20.2% EBITDA margin, 18.7x EV/EBITDA, 27.5x P/E) gives a much cleaner benchmark for a typical peer.

---

## 2. Credit Risk Lens: Underwriting a Hypothetical \$500M Senior Facility

Evaluating a hypothetical \$500M senior unsecured credit facility across these four operators highlights four distinct credit risk profiles:

### Safest Credit — Chipotle (CMG)
- **The Numbers:** **0.0x** Total Debt / EBITDA, **-0.2x** Net Debt / EBITDA (\$350.5M Net Cash, plus \$698.6M in short-term marketable investments), and **\$1,447.6M** in annual Free Cash Flow (12.1% FCF margin).
- **The Credit Reality:** Chipotle funds new restaurant growth entirely out of operating cash flow and carries zero drawn debt—making a traditional term loan unnecessary. However, reading its FY2025 10-K shows how relationship lenders still engage debt-free clients: Chipotle maintains an **undrawn revolving credit facility led by JPMorgan Chase Bank**, paying a **0.115% annual standby commitment fee** ("liquidity insurance"), which opens the door to high-return **Treasury & Cash Management** services across 3,700+ restaurants.

### Investment-Grade Scale Fortress — McDonald's (MCD)
- **The Numbers:** **\$39,973.0M** of financial debt looks intimidating in raw dollars, but raw debt alone is misleading without earnings context. Backed by **\$14,592.0M** of EBITDA and **\$7,186.0M** of Free Cash Flow (26.7% FCF margin), McDonald's runs at a comfortable **2.7x** Gross and Net leverage with **9.2x** interest coverage.

### Why Conservative Lenders Still Check *Total* Debt / EBITDA — Starbucks (SBUX)
- **The Numbers:** Starbucks shows the sharpest drop from Gross Leverage (**2.5x**) to Net Leverage (**1.8x**)—a 0.7x reduction—thanks to its **\$3,679.9M** unrestricted cash balance (boosted by FY2026 China retail divestiture proceeds) alongside **9.9x** interest coverage. By contrast, McDonald's holds only \$774.0M of cash, so its leverage barely shifts (2.7x → 2.7x).
- **Credit Takeaway:** While Starbucks's net leverage looks strong, conservative lenders still underwrite to **Total Debt / EBITDA** because cash sitting on the Balance Sheet today isn't guaranteed to pay down debt tomorrow—management can deploy it toward dividends, share buybacks, or store investments.

### Toughest Credit Questions — Domino's (DPZ)
- **The Numbers:** Highest financial leverage (**4.6x** Gross / **4.5x** Net), **lowest** interest coverage among the borrowers (**5.3x**), and the smallest Free Cash Flow cushion (**\$671.5M**—most of which is already returned to shareholders via dividends and buybacks).
- **Credit Takeaway:** Even though Domino's ~99% franchised royalty base makes its cash flows relatively predictable, adding \$500M of incremental debt would push gross leverage past **5.0x** and represent nearly a full year of FCF. Lenders would require the tightest covenant protection and pricing here.

---

## 3. Relative Valuation & Business Model Takeaways

### 1. Franchised Real Estate vs. Supply Chain vs. Company-Operated Unit Economics
Putting all four chains side-by-side makes it immediately clear how business model structure drives profitability:
- **McDonald's (54.3% EBITDA margin) vs. Starbucks (13.9%):** Starbucks generates \$11.0B *more* revenue than McDonald's (\$37.9B vs. \$26.9B), yet McDonald's earns more than **3.3x as much Operating Income** (\$12.4B vs. \$3.7B). Because McDonald's is ~95% franchised, franchisees pay the food and restaurant crew costs while McDonald's corporate collects high-margin rent and royalty fees (\$16.5B of its \$26.9B revenue). Mostly company-operated Starbucks books every latte in top-line revenue, but pays all beans, milk, barista labor, and store rent directly on its P&L.
- **Why McDonald's (54.3%) More Than Doubles Domino's (21.1%) Despite Both Being Franchised:** Domino's is ~99% franchised, yet its EBITDA margin is less than half of McDonald's. The reason sits in its revenue mix: roughly **60% of Domino's revenue (\$3.0B of \$4.9B)** comes from its lower-margin **Supply Chain** business distributing dough and ingredients to franchisees, which inflates top-line revenue and blends its consolidated percentage margin down.
- **Company-Operated Comparison:** Comparing the two predominantly company-operated chains directly, **Chipotle (19.3% EBITDA margin, 25.4% restaurant gross margin)** materially outperforms **Starbucks (13.9% EBITDA margin, 20.9% direct gross margin)** during Starbucks's ongoing operational turnaround.

### 2. Why Turnaround Starbucks Trades at Double McDonald's Trailing P/E
At first glance, the valuation snapshot looks counterintuitive: slower-growing, lower-margin **Starbucks** trades at **46.8x P/E** and **24.2x EV/EBITDA**, while mature powerhouse **McDonald's** trades at **23.6x P/E** and **16.5x EV/EBITDA**.

Two core valuation principles explain the gap:
1. **Trailing (LTM) vs. Forward (NTM) Multiples:** Starbucks's FY2026 trailing Net Income (\$2,526.7M) is temporarily depressed during its turnaround—weighed down by \$688.6M in restructuring and impairment charges—while today's stock price (\$103.51) is forward-looking and prices in an earnings rebound. When the earnings denominator is temporarily depressed, trailing P/E inflates sharply.
2. **Why Analysts Prefer EV/EBITDA Over P/E:** Starbucks's P/E (46.8x) is **2.0x** McDonald's (23.6x), whereas its EV/EBITDA (24.2x) is only **1.47x** McDonald's (16.5x). Heavy store depreciation (\$1,595.0M) and restructuring squeeze bottom-line Net Income far harder percentage-wise than EBITDA, making EV/EBITDA a cleaner capital-structure-neutral yardstick.

---

## 4. Key 10-K Accounting & Modeling Hygiene Choices

To ensure true apples-to-apples comparability across four different SEC filings, I standardized five real-world accounting nuances inside `Raw Inputs`:

1. **Standardizing \$000s vs. \$M:** Starbucks and McDonald's report in millions, whereas Chipotle and Domino's report in **thousands (\$000s)**. All CMG and DPZ dollar and share figures were converted (`÷ 1,000`) into \$M and millions of shares.
2. **Pulling Total D&A from the Cash Flow Statement:** Both Starbucks (\$1,595.0M CFS vs. \$1,483.3M IS) and McDonald's (\$2,199.0M CFS vs. \$457.0M SG&A D&A) embed supply-chain or restaurant depreciation inside operating expense lines on the Income Statement. All EBITDA calculations pull full **Cash Flow Statement D&A**.
3. **Financial Debt Only (Excluding ASC 842 Operating Leases):** Store rent is already expensed *above* EBITDA under US GAAP, so operating lease liabilities are excluded from Total Debt across all four peers to avoid double-counting rent in Debt/EBITDA and Enterprise Value.
4. **Unrestricted Cash Only:** Domino's carries \$216.1M in restricted cash and \$92.2M in restricted advertising-fund cash locked for bondholders and ad funds. Only unrestricted cash (\$125.7M) is deducted in Net Debt.
5. **Clean Zero-Debt Handling (`"NM"`):** Chipotle's Interest Coverage formula is wrapped in `=IFERROR(EBITDA / Interest, "NM")` so zero interest expense displays **NM** (*Not Meaningful*) cleanly instead of `#DIV/0!`, keeping the `Mean / Median / Min / Max` summary rows working cleanly across the three borrowers.

---

*Built manually in Excel (zero generated templates) as part of my independent study in credit risk analysis and corporate valuation. Feedback and discussion are always welcome.*
