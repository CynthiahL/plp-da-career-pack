# plp-da-career-pack
PLP Data Analytics Career Pack featuring curated analytics projects, CV, technical/STAR interview prep, and mock interview reflection.

# Data Analytics Career Pack — Cynthiah Lang'at

**Role Focus:** Junior Data Analyst | Python · SQL · pandas · Data Visualisation · Statistical Testing  
**GitHub Profile:** [github.com/CynthiahL](https://github.com/CynthiahL)  
**LinkedIn Profile:** [https://linkedin.com](www.linkedin.com/in/cynthiahlangat)  
**Featured LinkedIn Capstone Post:** [Read my India COVID-19 Surveillance & Vaccination Capstone Post on LinkedIn](https://lnkd.in/p/dYf39Uv3)

---

## Career Pack Contents

This repository packages six weeks of end-to-end data analytics work into a job-search toolkit:

| File Path | Description |
| :--- | :--- |
| **`README.md`** | Portfolio overview, links to pinned GitHub repositories, and LinkedIn capstone showcase. |
| **`cv/Cynthiah_Langat_CV.pdf`** | Updated CV featuring quantified, achievement-driven Data Analytics project bullets. |
| **`interview_prep.md`** | Concise answers to five core technical analytics questions and two behavioural stories structured using the STAR method. |
| **`mock_interview_reflection.md`** | Peer/mentor mock interview summary, key strengths, areas for improvement, and a concrete practice plan. |

---

## Pinned Portfolio Repositories

### 1. Capstone Project · India COVID-19 Surveillance, Testing & Vaccination Analysis
* **Repository:** [CynthiahL/plp-capstone-da-cynthiah-langat](https://github.com/CynthiahL/plp-capstone-da-cynthiah-langat)
* **Tools:** Python (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`), SQLite, SQL (`JOIN`, `GROUP BY ... HAVING`, `LAG`, `RANK`), Looker Studio, Excel
* **Summary & Impact:** Harmonized three MoHFW/ICMR surveillance datasets across **36 Indian States/UTs** (**32.24M confirmed cases**, **432,686 deaths**, **524.01M tests**, and **509.78M vaccine doses**). Identified 10 high-burden mortality hotspots (`>1.2%` CFR, led by Punjab at **2.72%**), demonstrated strong diagnostic testing correlation ($\rho = 0.931, p < 0.0001$), and quantified how closing second-dose gaps in lagging states could protect **~11.5M additional citizens**.

### 2. PesaPap Growth Performance & Onboarding Experiment Analysis
* **Repository:** [CynthiahL/plp-da-a7-pesapap-growth-analytics](https://github.com/CynthiahL/plp-da-a7-pesapap-growth-analytics)
* **Tools:** Python (`pandas`, `numpy`, `scipy`), SQLite, SQL (`CTE`, `CASE WHEN`, `LAG`)
* **Summary & Impact:** Audited and analyzed **12,000 digital-payment transactions** and **3,000 user records**, flagging pre-signup timestamp anomalies and building KPI scorecards (**KES 10.96M validated GTV**, **90.5% activation rate**), RFM segments, and cohort retention tables. Evaluated an onboarding A/B test (`n = 3,000`), proving the simplified sign-up flow lifted conversion by **+3.34 percentage points (+32.0% relative lift, $p = 0.0052$)**—worth an estimated **~KES 86,200 in incremental monthly GTV**.

### 3. Duka Electronics Sales Exploration & Mobile Money Agent Cleanup
* **Repository:** [CynthiahL/plp-da-a3-duka-sales-and-agent-cleanup](https://github.com/CynthiahL/plp-da-a3-duka-sales-and-agent-cleanup)
* **Tools:** Python (`pandas`, `numpy`), Modular Pipelines, Excel (`SUMIFS`, `XLOOKUP`, PivotTables)
* **Summary & Impact:** Analyzed **1,000 H1 2026 retail orders** (**KES 71.79M revenue**) for Duka Electronics and reconciled Excel branch summaries 100% with `pandas`. Built a reusable cleaning module (`cleaning_pipeline.py`) to deduplicate and audit **612 mobile-money agent transactions** down to **600 clean records**, median-imputing missing values, flagging IQR outliers (`KES 250,000` spikes), and documenting KDPA 2019 privacy safeguards.

### 4. Student Performance EDA & Duka Electronics Executive Board Report
* **Repository:** [CynthiahL/plp-da-a4-student-eda-and-board-report](https://github.com/CynthiahL/plp-da-a4-student-eda-and-board-report)
* **Tools:** Python (`pandas`, `numpy`, `matplotlib`), Looker Studio
* **Summary & Impact:** Conducted structured five-step EDA on **1,200 student records** to guide county education support budgets, and translated Duka Electronics H1 sales into a mobile-friendly one-page executive board report and interactive Looker Studio dashboard.

### 5. Global Mortality Analysis
* **Repository:** [CynthiahL/Global-Mortality-Analysis](https://github.com/CynthiahL/Global-Mortality-Analysis)
* **Tools:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`), SQL, Jupyter Notebook
* **Summary & Impact:** Preprocessed and analyzed multi-country cause-of-death data to uncover leading global and regional mortality drivers, temporal trends, and socioeconomic disparities.

### 6. Bank Marketing Funnel & Conversion Performance Analysis
* **Repository:** [CynthiahL/DS_FUTURE_03](https://github.com/CynthiahL/DS_FUTURE_03)
* **Tools:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`), Power BI, Excel
* **Summary & Impact:** Mapped end-to-end customer acquisition funnels (*Contacted → Engaged → Qualified → Converted*) to pinpoint stage drop-offs and recommend segment-specific targeting improvements.
