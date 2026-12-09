# Data Analytics Interview Preparation — Cynthiah Lang'at

---

## Part 1: Five Technical Questions

### 1. Explain a `LEFT JOIN` vs. an `INNER JOIN`, and give a practical example of when you would use a `LEFT JOIN`.
* **Core Concept:** An `INNER JOIN` returns only rows that have matching keys in **both** tables. A `LEFT JOIN` returns **all rows from the left (primary) table**, together with matching columns from the right table—filling unmatched fields with `NULL` instead of dropping the record.
* **Practical Example:** In my **Mobile Money Agent Network** project, I joined `600` cleaned transactions (left table) onto the `20`-agent master register (right table) using `LEFT JOIN`. Seven valid transactions belonged to an unregistered agent ID (`AG099`). Using a `LEFT JOIN` preserved all `600` transactions so total cash volume reconciled 100%, while letting me label the missing county values as `"Unknown"` and flag `AG099` for operational follow-up. Similarly, in my **India COVID-19 Capstone**, pre-aggregating state-level CTEs before `LEFT JOIN`ing prevented many-to-many Cartesian row duplication.

---

### 2. How do you handle missing data in a dataset?
* **Core Approach:** I never delete or impute blindly; I first diagnose **why** values are missing (Missing Completely at Random vs. structural/reporting gaps) and choose a method based on data type, distribution skew, and downstream analysis goals:
  1. **Flag & Impute with a Robust Statistic (Skewed Numeric Data):** In my mobile-money dataset (`20` missing `amount` rows alongside `KES 250,000` spikes), I created a boolean flag (`amount_imputed = True`) for transparency and imputed with the **median (`KES 1,776.50`)** rather than the mean so extreme spikes would not distort typical transaction values.
  2. **Preserve Domain Totals Without Guessing (Incomplete Breakdowns):** In `StatewiseTestingDetails.csv`, ~65% of rows lacked separate `Positive` test counts because states stopped reporting breakdowns. Rather than fabricating values, I retained the complete `TotalSamples` column for testing coverage analysis and documented the limitation.
  3. **Drop Invalid / Unrecoverable Records:** When critical primary identifiers or corrupt trailing empty rows contain no usable information (such as trailing `NaN` rows in `covid_vaccine_statewise.csv`), I drop them and log exact row counts in a cleaning audit log.

---

### 3. When would you use the median instead of the mean?
* **Core Concept:** The **mean** is the arithmetic average and is sensitive to extreme outliers and skewed distributions. The **median** is the 50th-percentile middle value and remains stable when extreme values are present.
* **When to Use Median:** Use the median whenever data is **right- or left-skewed** or contains **outliers**—such as financial transaction amounts, household incomes, hospital lengths of stay, or state-level Case Fatality Rates (CFR). For example, in my mobile-money analysis, five `KES 250,000` spikes pulled the arithmetic mean upward, whereas the **median (`KES 1,776.50`)** accurately represented a typical customer transaction. Use the **mean** only when data is roughly symmetric and free of extreme outliers (or when total volume `Mean × N` must be preserved).

---

### 4. What does a p-value mean in hypothesis testing, and how do you interpret it for a non-technical stakeholder?
* **Core Definition:** Assuming the **null hypothesis ($H_0$)** is true (i.e., there is no real difference or effect), the **p-value** is the probability of observing a test result at least as extreme as the one found in your sample purely by random chance.
* **Plain-Language Interpretation:**
  * If **$p < \alpha$** (typically $0.05$), the observed difference is unlikely to be random noise, so we **reject $H_0$**. In my **PesaPap onboarding A/B test**, Group B lifted conversion by **+3.34 percentage points** with **$p = 0.0052$**—meaning there is only a ~0.5% probability of seeing that jump by chance if the two sign-up screens performed identically.
  * If **$p \ge 0.05$**, we **fail to reject $H_0$**. In my **India COVID-19 Capstone**, states above the median second-dose share had a lower median CFR (`1.10%` vs. `1.34%`), but **$p = 0.1325$**—telling stakeholders that raw state-level CFR differences are not statistically conclusive on their own due to testing and demographic confounders.
  * *Important Caveat:* A small p-value shows **statistical significance**, not automatic practical importance—I always pair it with **effect size** and a **95% confidence interval**.

---

### 5. How would you investigate a sudden drop in sales (or key metric) reported on a dashboard?
I follow a structured **four-step diagnostic funnel** from data integrity to external drivers:
1. **Verify Data Pipeline & Tracking Integrity First:** Check whether the drop is a reporting bug rather than a business drop—inspect ETL logs, missing/delayed batch loads, duplicate filtering, timezone shifts, or schema changes (for example, checking whether one branch or channel failed to upload yesterday's file).
2. **Isolate the Scope & Timing:** Pinpoint the exact date/hour the drop began and determine whether it was a sudden step-change (pointing to an outage, pricing bug, or stockout) or a gradual slide (pointing to competition or seasonal shift).
3. **Segment Across Dimensions:** Break down total revenue into `Orders × Average Order Value (AOV)` and slice by **branch/region, product category, sales channel (`In-store`, `Online`, `Phone order`), and customer segment (new vs. returning)**. In Duka Electronics, for instance, a drop in Laptop stock in Nairobi alone would disproportionately pull down company revenue even if order counts looked stable.
4. **Check External & Operational Context:** Cross-check inventory stockouts, payment gateway downtime, marketing campaign changes, competitor promotions, or public holidays, then summarize the root cause and quantified recovery action for leadership.

---

## Part 2: Two Behavioural Questions (STAR Method)

### 1. Tell me about a time you identified a critical data quality issue that could have misled decision-makers.
* **Situation:** While building the SQLite database and KPI scorecard for my **India COVID-19 Surveillance & Vaccination Capstone** (and similarly during my **PesaPap** transaction audit), my initial SQL join produced unrealistically inflated national totals (`3.2 trillion` cumulative cases instead of `32.24 million`).
* **Task:** I needed to diagnose why the numbers were inflated, fix the data model so every state-level metric was 100% accurate, and ensure reproducibility before sharing findings.
* **Action:** I audited the query execution step by step and discovered two issues: (1) national `"India"` aggregate rows embedded inside the state-level vaccination table were double-counting state totals, and (2) joining three daily tables without pre-aggregating the latest date per state created a many-to-many Cartesian product. I updated `src/cleaning.py` to strip `"India"` aggregate rows and harmonize variant state spellings (`Telengana`, `Bihar****`), and rewrote `Query 1` using pre-aggregated CTEs (`1 row per State/UT = 36 rows`).
* **Result:** National totals reconciled exactly to India's official baseline (**32,241,029 cases**, **432,686 deaths**, **509.78M vaccine doses**), and the corrected Mann-Whitney test (`n = 18` vs. `n = 18`, $p = 0.1325$) prevented an inaccurate causal claim in my final executive summary.

---

### 2. Describe a time you had to synthesize complex technical or quantitative findings for a non-technical audience under a tight deadline.
* **Situation:** During my **Research and Communications Internship at Make Every Woman Count (MEWC)** (and mirrored in my **Duka Electronics Board Report** project), I had to synthesize dense legal frameworks, institutional reports, and statistical indicators on the domestication of the Maputo Protocol in Senegal into a concise policy brief for non-technical advocacy and policy stakeholders.
* **Task:** My goal was to distill complex multi-source evidence into a clear, accurate, and accessible brief that decision-makers could read quickly and act upon—while meeting strict publication deadlines.
* **Action:** I structured the narrative around the **Situation–Complication–Resolution (SCR)** framework: leading with a single "Big Idea" takeaway, organizing supporting statistics into clean comparison tables and plain-language bullet points without technical jargon, and performing a thorough citation and data-accuracy check before submission.
* **Result:** The policy brief was published on schedule, praised by supervisors for clarity and coherence, and used directly to guide stakeholder advocacy discussions—a communication discipline I now apply to every executive summary and Looker Studio dashboard I build.
