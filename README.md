# clinical-trials-insights
Why do clinical trials stop early? Analysis of 324K ClinicalTrials.gov trials (2010–2024): stop-reason classification, India trend, Tableau dashboard, and an XGBoost + SHAP model with a leakage check.
# Why Clinical Trials Stop Early

**An analysis of 324,000 interventional clinical trials (2010–2024) from ClinicalTrials.gov, covering where trials happen, why they stop, and whether we can predict which ones will.**

🔗 **[Interactive Tableau dashboard](https://public.tableau.com/app/profile/rashmi.ananda.selvam/viz/Overview_17966467787110/Dashboard1)**

---

## Key findings

1. **About 1 in 7 finished trials stop early (15.1%).** Phase 1/2 and Phase 2 trials are the riskiest (~30% and ~26%), because that is where a drug first has to prove it works.
2. **Recruitment, not safety, is the main bottleneck.** Low enrollment explains **31.6%** of early stops. Safety explains only **3.2%**.
3. **Industry and academic trials stop for different reasons.**
   - **Industry:** business/sponsor decisions (28.8%), efficacy/results (12.0%), safety (7.4%)
   - **Academic:** low enrollment (37.4%), funding (12.2%), investigator/staff leaving (7.3%)
   - *Industry trials end in the boardroom. Academic trials end in the waiting room.*
4. **India's share of trials fell by more than half after 2013.** It went from ~2.0% (2010) to 0.85% (2015), following the Supreme Court of India's 2013 tightening of clinical trial rules, and has since recovered to ~1.1%.
5. **Trials can be flagged as at-risk at registration.** The final model identifies terminations at **1.85× the random baseline**, using only information available on day one.

![Dashboard overview](images/charts_overview.png)

---

## Data

- **Source:** [ClinicalTrials.gov API v2](https://clinicaltrials.gov/data-api/api) (free, no key needed)
- **Downloaded:** 614,857 registered studies
- **Analysed:** 324,085 interventional trials that started between 2010 and 2024
- **Finished trials** (completed, terminated, withdrawn or suspended): 225,442

Fields used: status, reason for stopping, start/completion dates, phase, sponsor type, conditions, site countries and number of sites.

---

## Approach

### 1. Data collection (`01_download.ipynb`)
Paginated the API (1,000 studies per request) and flattened the nested JSON into one row per trial.

### 2. Cleaning and analysis (`02_clean_analysis.ipynb`)
- Kept interventional trials, parsed mixed-format dates and grouped sponsors into Industry / Government / Academic-Other
- Calculated stop rates on **finished trials only**, so trials still running don't dilute the rate
- **Classified free-text stop reasons** into 12 categories with keyword rules, refined over several rounds until only ~11% stayed unclassified

![Why trials stop](images/charts_stop_reasons.png)
![Stop reasons by sponsor](images/chart_stop_reasons_heatmap.png)

### 3. Modelling (`03_model.ipynb`)
**Question:** at registration, can we predict whether a trial will be terminated?

**Features (all known on day one):** phase, sponsor type, condition area, start year, number of sites, number of countries, number of conditions and whether it has an Indian site.

**Deliberately excluded:**
- `enrollment`: for finished trials this is the *actual* number enrolled, which is naturally low for stopped trials (leakage)
- `why_stopped`: it only exists after a trial stops

| Model | PR-AUC | Random baseline |
|---|---|---|
| Logistic Regression | 0.252 | 0.152 |
| XGBoost (initial) | 0.308 | 0.152 |
| **XGBoost (final, after leakage fix)** | **0.211** | **0.114** |

#### 🔍 Leakage check
The initial XGBoost leaned heavily on the number of sites. Investigation showed that **withdrawn trials** (which never enroll anyone) often list zero sites, so the model was partly learning "no sites = withdrawn" rather than predicting anything.

**Fix:** dropped withdrawn trials and reframed the target as *completed vs terminated/suspended*. After the fix, site features added only a small genuine lift (PR-AUC 0.201 → 0.211), which confirmed that most of their earlier power was leakage. The final model is lower-scoring but honest.

Training was restricted to trials that started in 2010–2019, so long-running recent trials (not yet finished) don't bias the outcome.

![Precision-recall curve](images/chart_pr_curve.png)

#### What drives termination (SHAP)
| Raises risk ↑ | Lowers risk ↓ |
|---|---|
| Drug trials (vs device/behavioural) | Healthy-volunteer studies |
| Oncology | Infection and metabolic trials |
| Phase 2 | Phase 1 |
| Industry sponsor | Single-site trials |
| Large, multi-country trials | |

![SHAP summary](images/chart_shap_final.png)

---

## Limitations

- **India is under-represented.** Trials in India must register with CTRI (Clinical Trials Registry–India), and many never appear on ClinicalTrials.gov.
- **7.5% of trials list no site**, so country shares are slightly understated.
- **Stop-reason categories are keyword-based.** About 11% of reasons were too vague ("study discontinued") or unique to classify.
- **Site counts can change during a trial**, so they aren't perfectly "day one" information.
- **The model predicts risk, not certainty.** Termination depends heavily on factors not in the registry (budgets, recruitment luck, company strategy).

## Next steps
- Classify stop reasons with an LLM instead of keyword rules
- Add CTRI data for a complete picture of Indian trials
- Use eligibility criteria text (NLP) as a feature, since strict criteria likely drive low enrollment

---

## Tech stack
Python · pandas · DuckDB · scikit-learn · XGBoost · SHAP · matplotlib/seaborn · Tableau Public · Google Colab

## Repository structure
```
clinical-trials-insights/
├── notebooks/
│   ├── 01_download.ipynb
│   ├── 02_clean_analysis.ipynb
│   └── 03_model.ipynb
├── images/          # charts used in this README
└── README.md
```
Data is not included (≈600K records). Re-run `01_download.ipynb` to fetch it.

---

**Author:** Rashmi Ananda Selvam, biomedical engineer turned healthcare data scientist
[GitHub](https://github.com/rashmiaselvam)
