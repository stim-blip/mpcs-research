# Hard to Fool in Crypto: Auditing 51 Systematic Hypotheses Across 785 Million Real Ticks and a −53% One-Shot Holdout

**Author:** Muhammad Nizar, Independent Quantitative Researcher  
**Version:** 1.0 (December 28, 2026) · **Series:** Monograph No. 2 (*Hard to Fool* Trilogy) · **JEL:** G11, G14, G17, C52, C58  
**Links:** [Portfolio](https://stim-blip.github.io/) · [LinkedIn](https://www.linkedin.com/in/muhammad-nizar-dev/) · [GitHub](https://github.com/stim-blip)

> **[Full 14-Page Monograph (PDF) + `five_gate_audit.py` Validation Toolkit on Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-crypto)** · **[Read Free 2-Page Sample Excerpt (PDF)](MPCS_Free_Sample_2Pages.pdf)**

---

## Research Scope and Pipeline

Public summary and exhibits from an independent empirical study of false discoveries, tick-level cryptocurrency microstructure, and unedited bear-market holdout validation across BTC and ETH.

| Dimension | Specification |
|---|---|
| Raw Tick Archive | 7 years (`2020–2026`, `785.64M` raw bid-ask ticks across BTC, ETH, and mid-cap liquidity audit) |
| One-Shot Holdout | Single untouched 17-month bear-market holdout containing a `−53.1%` Bitcoin drawdown |
| Execution Modeling | Real tick bid-ask spreads (`1x` and `2x`), `D+1` delay stress, overnight financing drag, and exact M1 next-minute fill audit |
| Core Engine | Strict causal Point-in-Time lag discipline + `10/10` bit-for-bit causality and zero-look-ahead tests |
| Statistical Governance | 51 pre-registered trials + 5-Gate Overfitting Seal (`4/5 PASS`, honest Gate 5 warning) + 15,000+ Monte Carlo paths |

---

## Abstract

Most cryptocurrency backtests fail live execution because they evaluate midpoint candles, overlook bid-ask spread expansion during liquidation shocks, omit financing drag, and prune losing sleeves after peeking at out-of-sample data. This monograph audits **51 pre-registered systematic hypotheses** from January 2020 through November 2026 using **785.64 million raw bid-ask ticks** and a single untouched 17-month holdout containing a **−53.1% Bitcoin drawdown**. First, 25 of 51 hypotheses are eliminated before freezing, including 0/3 intraday cointegration pairs, broad altcoin carry (`−5.64` Sharpe), and symmetric intraday short rules. Second, mid-cap altcoins exhibit median bid-ask spreads of `48.3 bps` (`88.9 bps` P90, 12 missing months), breaking retail execution while BTC (`7.3 -> 1.6 bps`) and ETH (`11.9 -> 5.6 bps`) sustain live fills. Third, the real-tick hybrid composite posts **+1.45 Sharpe** (`+16.42%` CAGR at `10.86%` volatility, `−15.1%` MaxDD vs. `−76.3%` passive 50/50 BTC/ETH), holding `+1.38` under `2x` spreads and `+1.37` under worst-case financing, while transparently reporting both the winning holdout sleeve (`+5.5%/yr`) and two losing sleeves (`−1.15` and `−0.99` Sharpe).

| Metric (7Y Real-Tick BTC & ETH, 2020–2026) | MPCS Hybrid Base | 2x Spread Stress | Worst-Case Financing | Passive 50/50 BTC/ETH |
|---|---:|---:|---:|---:|
| **Annualized Return (CAGR)** | **+16.42%** | +15.45% | +15.32% | +43.67% |
| **Annualized Volatility** | **10.86%** | 10.86% | 10.86% | 67.01% |
| **Sharpe / Sortino Ratio** | **+1.45 / +1.69** | +1.38 / +1.60 | +1.37 / +1.59 | +0.88 / +0.88 |
| **Maximum Drawdown** | **−15.1%** | −15.5% | −15.9% | −76.3% |
| **Five-Gate Audit (N = 51)** | **4/5 PASS** (DSR 0.9992, PBO 31.3%, SPA p=0.0060, Gate 5 WARN) | N/A | N/A | N/A |

---

## Selected Exhibits

### Figure 1. Pre-Registered Survival Funnel and 785M-Tick Spread Compression
![Survival Funnel and Real-Tick Spreads](figures/fig1_funnel_and_spreads_excerpt.png)

### Figure 2. 7-Year Real-Tick Equity and Drawdown vs. Passive 50/50 BTC/ETH
![7-Year Real-Tick Equity and Drawdown](figures/fig2_real_tick_equity_excerpt.png)

### Figure 4. Five-Gate Overfitting Self-Audit (CSCV PBO Across 924 Splits)
![CSCV PBO Diagnostics](figures/fig4_cscv_pbo_excerpt.png)

---

## Contents of the Full Monograph (14 Pages)
1. Introduction and Core Empirical Findings
2. Related Literature (28 verified academic and practitioner citations)
3. 785.64M-Tick Microstructure Audit, Point-in-Time Lags, and Execution-Cost Equations
4. Empirical Graveyard: Symmetric Documentation of All 25 Eliminated Hypotheses
5. Real-Tick Hybrid Results Under 1x, 2x, Delay, and Overnight Financing Stress
6. Unedited One-Shot Holdout Honesty and Exact M1 Next-Minute Fill Audit
7. Five-Gate Overfitting Audit (DSR, CSCV PBO, Hansen SPA, MinTRL, Honest Gate 5 Warning)
8. 15,000+ Monte Carlo Suite, Scope, Limitations, and Conclusion
- Appendix A: Standalone `five_gate_audit.py` Validation Toolkit Guide

> **[Get the Full 14-Page Monograph PDF + `five_gate_audit.py` on Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-crypto)**

---

## The *Hard to Fool* Quantitative Research Trilogy
1. **Monograph No. 1 (Gold):** [stim-blip/mhgs-research](https://github.com/stim-blip/mhgs-research) · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-gold)
2. **Monograph No. 2 (Crypto):** [stim-blip/mpcs-research](https://github.com/stim-blip/mpcs-research) *(this repository)* · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-crypto)
3. **Monograph No. 3 (Multi-Asset + Dynamic MM):** [stim-blip/mabc-research](https://github.com/stim-blip/mabc-research) · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-multi-asset)

---

## Citation (BibTeX)
```bibtex
@techreport{nizar2026hardtofoolcrypto,
  author      = {Muhammad Nizar},
  title       = {Hard to Fool in Crypto: Auditing 51 Systematic Hypotheses Across 785 Million Real Ticks and a -53% One-Shot Holdout},
  year        = {2026},
  month       = {December},
  institution = {Independent Quantitative Research},
  note        = {Version 1.0, Multi-Sleeve Systematic Crypto (MPCS) Monograph, Series No. 2}
}
```

---
*Disclaimer: This repository holds research summaries, watermarked exhibits, and a 2-page sample excerpt for educational and quantitative research purposes only. Proprietary trading parameters, venue identifiers, and live execution code are withheld. Nothing here is investment advice.*
