# 🏦 LendingClub Credit Risk & Collections Analysis · SQL & Tableau

🇪🇸 **[Leer en español](README.es.md)**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-analysis-4479A1)
![Python](https://img.shields.io/badge/Python-data%20prep-3776AB?logo=python&logoColor=white)
![Tableau Public](https://img.shields.io/badge/Tableau%20Public-dashboard-E97627?logo=tableau&logoColor=white)
![Git](https://img.shields.io/badge/Git%20%26%20GitHub-version%20control-F05032?logo=git&logoColor=white)

End-to-end credit risk analysis of **1,345,350 closed loans** (LendingClub, 2007–2018): from raw CSV to a cleaned PostgreSQL database, risk and return metrics in SQL, a bilingual Tableau dashboard and an executive summary with recommendations.

---

## 🎯 Key message

> **In every grade, LendingClub collected more interest than it lost. But the riskier the grade, the fewer times interest covers the loss (from 4.1 in grade A to about 1.7 in grades D to G), and when a loan fails only about 13% of the unpaid principal is recovered, whatever the grade.**

📄 **Full report:** [Executive Summary (EN)](docs/executive_summary_EN.md)

---

## 📊 Dashboard

👉 **[Open the interactive dashboard on Tableau Public](https://public.tableau.com/views/LendingClubCreditRiskCollectionsRiesgodecrditoycobranza/1Howmuchislent)**

**Page 1 · How much is lent**
[![How much is lent](images/en_1_how_much_is_lent.png)](https://public.tableau.com/views/LendingClubCreditRiskCollectionsRiesgodecrditoycobranza/1Howmuchislent)

**Page 2 · Risk or return**
[![Risk or return](images/en_2_risk_or_return.png)](https://public.tableau.com/views/LendingClubCreditRiskCollectionsRiesgodecrditoycobranza/1Howmuchislent)

**Page 3 · Who defaults**
[![Who defaults](images/en_3_who_defaults.png)](https://public.tableau.com/views/LendingClubCreditRiskCollectionsRiesgodecrditoycobranza/1Howmuchislent)

*The workbook is bilingual (3 pages in English, 3 in Spanish). Download it from the [`tableau/`](tableau/) folder.*

---

## ❓ Business questions

This is a simulated business case. I defined the questions myself, based on the available data:

1. How much is lent, and how is it evolving?
2. What share of loans is not repaid?
3. Which customer profiles and loan types are riskiest?
4. How much of the unpaid amount is recovered?

---

## 💡 Key findings

| Area | Finding |
|---|---|
| 📈 **Volume** | Issuance grew from **5 to 7,936 million dollars** between 2007 and 2018. Recent years are incomplete: only 11.4% of 2018 loans have closed. |
| ⚠️ **Risk** | From grade A to G, default rises about **6.8×** while the interest rate rises only about **3.4×**: risk grows faster than price. |
| 💰 **Return** | **Every grade was profitable**, and the riskiest earned more, but with a thinner cushion (interest covers the loss 4.1 times in A, about 1.7 times in D to G). |
| 🧾 **Collections** | Only about **13%** of the unpaid principal is recovered, almost the same in every grade. |
| 👥 **Customers** | A lower FICO score or more debt relative to income means more default (FICO under 680: 19.1% vs 4.7% at 780+). Verified customers also default more, most likely because of who gets verified, not because of verification itself. |

---

## ✅ Recommendations

Two ideas to **test**, not final conclusions.

| # | Recommendation | KPI target | Estimated impact |
|---|---|---|---|
| 1 | Evaluate whether the interest rate should take **debt-to-income (DTI)** into account more, or restrict, as an experiment, loans to customers with a DTI of 30% or more | Return of the DTI 30%–39.9% band: **8.39% → 9.07%** (12-month trial) | ≈ **$4.1M** (up to ≈ $9.8M) on $608M lent |
| 2 | Test **earlier collections, differentiated by segment**, in a pilot | Recovery rate: **12.8% → 14%** | ≈ **$9.6M** on historical unpaid principal |

*Rough estimates on historical cohorts, cumulative (not annual) and before the cost of the actions.*

**For follow-up:** watch grades D to G (thin cushion; grade G has only 1,866 loans) and always report risk by cohort, showing what share of each year has already closed.

---

## 🔧 Process

| Step | Tool | What I did |
|---|---|---|
| 1. Environment | WSL (Linux on Windows), Git, PostgreSQL, GitHub CLI | Set up the whole working environment from scratch |
| 2. Data profiling | Python, SQL | Downloaded the data, explored it and chose which loans and 29 columns to keep |
| 3. Cleaning & ETL | PostgreSQL (SQL) | Loaded the data as text into a staging table, then cleaned and typed it. **17 data-quality findings** documented |
| 4. Exploratory analysis | SQL | Looked at volume, default and profiles; built a view of comparable cohorts (`loans_mature`) |
| 5. Risk & return metrics | SQL | Default rate, gross and net loss, recovery rate and return by grade, plus FICO, DTI, purpose and term. Totals cross-checked through two paths |
| 6. Dashboard | Tableau Public | 3 pages in English and 3 in Spanish, with filters and calculated fields |
| 7. Storytelling | Markdown | Executive summary (ES/EN) with a key message, recommendations with KPI and impact, and limitations |

📚 **Technical details:** [Data-quality log](docs/data_quality_log.md) · [SQL scripts](sql/)

Tableau Public does not connect to databases, so the flow is: **PostgreSQL → SQL queries → CSV files in `clean/` → Tableau Public**.

---

## 🛠️ Skills demonstrated

`SQL (PostgreSQL)` · `Data cleaning` · `Data validation` · `Views & JOINs` · `CTEs (WITH)` · `Python (data prep)` · `Credit risk metrics` · `Cohort analysis` · `Tableau Public` · `Calculated fields` · `Bilingual dashboards` · `Git & GitHub CLI` · `Executive summary` · `Data storytelling`

---

## 📁 Repository structure

```
lending-club-credit-risk/
├── README.md                 ← You are here
├── README.es.md              ← Spanish version
├── images/                   ← Dashboard screenshots (ES/EN)
├── sql/                      ← SQL and Python scripts, in order (00 → 10)
├── clean/                    ← Clean data and the CSV files used by Tableau
├── tableau/
│   └── lending_club_credit_risk.twbx   ← Tableau workbook
└── docs/
    ├── executive_summary_EN.md
    ├── resumen_ejecutivo_ES.md
    └── data_quality_log.md   ← 17 documented findings and decisions
```

`raw/` (the original data) is not uploaded because of its size.

---

## ▶️ How to reproduce

1. Download `accepted_2007_to_2018Q4.csv.gz` from [Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club), unzip it and put it in `raw/`.
2. Run the scripts in `sql/` in this order:

| Script | Purpose |
|---|---|
| `00_make_subset.py` | Keeps closed loans and 29 columns: `clean/loans_subset.csv` |
| `01_create_staging.sql` | Creates the `loans_raw` table (all text) |
| *(load)* | `\copy loans_raw FROM 'clean/loans_subset.csv' WITH (FORMAT csv, HEADER true)` |
| `02_clean.sql` | Creates the typed `loans` table |
| `04_views.sql` | Creates the `loans_mature` view |
| `07_issued_by_year.py` | Counts all loans issued per year, from `raw/` |
| `08_create_issued_by_year.sql` | Creates `issued_by_year` (then load `clean/issued_by_year.csv` with `\copy`) |
| `06`, `09`, `10` `_export_*.sql` | Create the views that feed Tableau (export each with `\copy (...) TO ... CSV`) |

`03_eda.sql` and `05_risk_return.sql` hold the exploratory and risk-return queries.

3. Open `tableau/lending_club_credit_risk.twbx` in Tableau Public, or view the [published dashboard](https://public.tableau.com/views/LendingClubCreditRiskCollectionsRiesgodecrditoycobranza/1Howmuchislent).

---

## ⚠️ Assumptions & limitations

- Only approved loans are available; there are no rejected applications.
- Loans still current or late were excluded. Risk and return comparisons use only loans whose term has already ended. The cutoff (December 31, 2018) is my assumption.
- Returns are cumulative over the life of the loan, not annual, and exclude operating costs.
- Correlation is not causation: the effects of DTI and term were not fully separated from the effect of the grade.
- Small groups, such as grade G (1,866 loans), are less reliable.

Every assumption, with its reason, is in the [executive summary](docs/executive_summary_EN.md) and in [`docs/data_quality_log.md`](docs/data_quality_log.md).

---

## 🤝 How I worked on this project

This project was also my way of learning finance and strengthening my SQL, Git and Tableau. I ran and validated every query, decided what to include and built the dashboards. To better understand what the tables and charts were showing, I relied on an AI (Claude), which helped me understand finance and banking concepts I did not know.

---

## 👩‍💻 Author

**Dámaris Cubos Rosas** · Junior Data Analyst
🔗 Portfolio: [LINK_PORTFOLIO](LINK_PORTFOLIO)

*Data: LendingClub accepted loans 2007–2018, published on Kaggle by a third party (not by LendingClub). Used for educational and portfolio purposes.*
