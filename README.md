# Disproportionality Signal Monitor (DSM)

> **FDA FAERS pharmacovigilance signal detection — 455,831 validated drug safety signals with PRR, ROR, IC025, class benchmarking, and weekly refresh.**

[![Snowflake Marketplace](https://img.shields.io/badge/Snowflake-Marketplace-29B5E8?style=flat-square&logo=snowflake&logoColor=white)](https://app.snowflake.com/marketplace)
[![Status](https://img.shields.io/badge/Status-Production%20Validated-2ea44f?style=flat-square)](https://github.com)
[![Refresh](https://img.shields.io/badge/Refresh-Weekly%20Tuesday%2006%3A00%20UTC-0366d6?style=flat-square)](https://github.com)
[![FAERS Coverage](https://img.shields.io/badge/FAERS-2018%20Q1%20–%202025%20Q4-6f42c1?style=flat-square)](https://github.com)
[![Built By](https://img.shields.io/badge/Built%20by-The%20Data%20Developers-black?style=flat-square)](https://thedatadevelopers.com)

---

## What Is DSM?

The Disproportionality Signal Monitor is a production-grade pharmacovigilance signal detection product built on the complete FDA Adverse Event Reporting System (FAERS). It transforms 60 million raw drug-event reports into a structured, analysis-ready signal intelligence layer — refreshed every Tuesday against the latest FAERS quarterly release.

DSM computes three standard disproportionality metrics aligned with the FDA Evans 2001 standard across every drug–adverse event pair in the database:

| Metric | Description | Signal Threshold |
|--------|-------------|-----------------|
| **PRR** | Proportional Reporting Ratio | ≥ 2.0 |
| **ROR** | Reporting Odds Ratio with 95% CI | Confirmatory |
| **IC025** | Bayesian Information Component lower bound | > 0 (positive) |
| **Chi²** | Pearson chi-square | ≥ 4.0 |

All three thresholds (n ≥ 3, PRR ≥ 2.0, chi² ≥ 4.0) must be met simultaneously — the FDA Evans 2001 standard — for a signal to appear in `DSM_SIGNAL_FEED`.

The key differentiator is the **class-relative PRR**: each drug signal is benchmarked against all other drugs in the same WHO ATC Level 4 pharmacological class (501 distinct classes), enabling PV teams to distinguish molecule-specific concerns from class-effect phenomena in a single query.

---

## Scale

| Metric | Value |
|--------|-------|
| Total validated signals | **455,831** |
| Distinct drugs | **3,563** |
| Distinct MedDRA Preferred Terms | **16,314** |
| FAERS records processed | **60,367,049** |
| Primary suspect cases | **13,888,271** |
| Quarterly trend data points | **3,796,230** |
| FAERS data range | **2018 Q1 – 2025 Q4 (30 quarters)** |
| Off-label signals | **411,470 (90.2%)** |
| Critical signals (PRR ≥ 10) | **181,945** |
| Currently rising signals (YoY) | **28,919** |
| Death cases covered | **1,968,418** |
| Hospitalisation cases covered | **7,201,066** |
| PRR median | **7.1** |
| PRR range | **2.0 → 2,657,109** |
| ATC class coverage | **79% (501 Level 4 classes)** |
| ChEMBL enrichment rate | **88.4%** |

---


## Signal Mathematics

### PRR — Proportional Reporting Ratio

Evans et al. 2001. Adopted by FDA for FAERS signal detection.

|  | Drug = YES | Drug = NO |
|--|-----------|----------|
| **AE = YES** | a (n_drug_ae) | c |
| **AE = NO** | b | d |

```
PRR  = (a / (a+b))  /  (c / (c+d))

Chi² = (a − E)² / (E × (1 − n_ae/N) × (1 − n_drug/N))
       where E = n_drug × n_ae / N
```

**Signal threshold:** `n ≥ 3 AND PRR ≥ 2.0 AND chi² ≥ 4.0` — all three must be met.

### ROR — Reporting Odds Ratio

```
ROR      = (a × d) / (b × c)
ROR 95%CI = exp( ln(ROR) ± 1.96 × sqrt(1/a + 1/b + 1/c + 1/d) )
```

### IC025 — Bayesian Information Component

```
IC   = log₂( (a × N) / (n_drug × n_ae) )
IC025 = IC − 3.3 × (1/√a + 0.5/a)    ← approximate lower bound
```

Positive IC025 indicates a signal. Used as a confirmatory metric alongside PRR/ROR.

### Class-Relative PRR

```
class_relative_prr = (a / n_drug) / (n_class_ae / n_class_total)
```

Where `n_class_ae` = total AE reports for this AE across all drugs in the same ATC Level 4 class, and `n_class_total` = total reports for all drugs in the class.

---

## Data Sources

| Source | Snowflake Location | Rows | Role in DSM |
|--------|--------------------|------|-------------|
| FAERS | `TDD_FAERS.FAERS.*` | 60.4M (DRUG table) | Primary signal computation |
| ChEMBL 34 | `CHEMBL_DB.CHEMBL_SCHEMA.*` | Multiple tables | ATC class, MoA, approval status |
| FDA Labels (SPL) | `FDA_LABEL_DB.FDA_DATA.*` | 2.2M sections | On/off-label flag |
| CMS Part D | `TDD_CMS_DRUG_SPENDING.DRUG_SPENDING.*` | 14,309 | Commercial context |
| FDA Orange Book | `TDD_FDA_ORANGE_BOOK.PUBLIC.*` | 20,858 patents | Patent/exclusivity context |

---




> **ADALIMUMAB/TB note:** PRR of 3.1 is mathematically correct. The tuberculosis signal in FAERS is distributed across MedDRA sub-PTs (TB miliary, TB laryngitis, TB pulmonary, etc.) rather than a single PT. Searching collectively across TB-related PTs produces the expected class-level signal. This is a MedDRA granularity characteristic, not a data defect.

> **PRR cap note:** The maximum PRR of 2,657,109 is mathematically valid — it occurs when an adverse event appears in zero other drugs. Display as `>99,999` in UIs with the footnote: *"extreme statistical outlier — this AE was reported exclusively for this drug in the FAERS corpus."*

---

**Competitive context:** Oracle Empirica Signal costs $150,000–$400,000 per year with a 6–12 month implementation. DSM delivers equivalent PRR/ROR signal detection at 10–25% of the cost with zero implementation time via Snowflake Marketplace.

---


---

## About The Data Developers

The Data Developers is a B2B healthcare and life sciences data intelligence company. We build cross-linked biomedical datasets and signal detection products on top of data sources.

Our products are available on **Snowflake Marketplace** and **Google Cloud Marketplace**.

