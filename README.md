# TokoBli Campaign Evaluation & A/B Test

**Which twin-date campaign should TokoBli repeat, and does a new product page make customers spend more?**

**Tools:** Google Sheets (pivot tables, calculated fields, QUARTILE, VAR, STDEV, SKEW, T.TEST) · ALS Stats add-on
**Context:** RevoU Full Stack Data Analytics – Module 1: Statistics & Spreadsheet · November 2026
**Full presentation:** [TokoBli_Campaign_Analysis.pdf](TokoBli_Campaign_Analysis.pdf)

---

## 1. Business Problem
TokoBli is an Indonesian e-commerce platform that runs big sales campaigns on twin dates (10/10, 11/11, 12/12) with discounts and free shipping.

- **Problem statement:** How can TokoBli increase Total Revenue by 10% in its Q1 2024 twin-date campaigns by adopting the best-performing campaign scenario from Q4 2023?
- **Second question:** Does a new product detail page increase transaction value per user?

**Business metrics:** Total Revenue (main metric), Total Discount (campaign budget), Revenue-to-Discount Ratio, Total Transactions, Unique Customers, Transactions per Customer, Products Sold.

**Baseline:** Rp46.28 B total revenue in Q4 2023 (excluding outliers) → +10% target ≈ Rp50.91 B.

## 2. Dataset
- **Campaign data:** 10,159 transactions × 14 columns from 3 campaigns in Q4 2023 (Transaction ID, Customer ID, Campaign, Price, QTY, Discount, Shipping Cost, Total Revenue, Category Name, Payment Method, and others).
- **A/B test data:** 1,000 users over 2 weeks, randomly split: 498 users saw the current page (A), 502 saw the new page (B). One value per user: transaction value.

_The dataset is not shared, following course policy. This README explains how the data was processed._

## 3. How I Processed the Data

### Step 1 – Data cleaning (10,159 → 10,154 rows)
| Issue found | How I checked | What I did |
|---|---|---|
| Duplicate rows | Data → Data cleanup → Remove duplicates (all columns) | 5 identical rows removed |
| `Status` column 99.5% empty | COUNTBLANK | Column deleted (more than 50% missing); all transactions assumed valid |
| `Shipping Cost` always 0 | Min / Max check | Column deleted (no information; free shipping in every campaign) |
| `Created At` has one date per campaign | Compared with `Campaign` | Column deleted (redundant) |
| 3 blank cells in Price, QTY, Discount | COUNTBLANK per column | Recalculated from the revenue formula: Price = (Total Revenue + Discount) ÷ QTY · QTY = (Total Revenue + Discount) ÷ Price · Discount = (Price × QTY) − Total Revenue |
| Scientific notation / numbers stored as text | Visual check, Format | Changed to Number / Currency |

Every change was logged in a separate *Data Cleaning Documentation* sheet (column, what changed, evidence).

### Step 2 – Outlier handling (10,154 → 10,142 rows)
Tukey method on Total Revenue:
- Q1 = `QUARTILE(range,1)` = Rp2,241,000 · Q3 = `QUARTILE(range,3)` = Rp6,987,500 · IQR = Rp4,746,500
- Lower fence = Q1 − 1.5 × IQR (negative) · Upper fence = Q3 + 1.5 × IQR = Rp14,107,250
- Flag column: `=OR(revenue < lower_fence, revenue > upper_fence)`
- **12 transactions above the upper fence removed.** 11 of them came from Campaign 10/10 (bulk orders of 8–31 units, Rp16–84 million each).

### Step 3 – Descriptive statistics
Count, min, max, mean, median, mode, range, Q1, Q3, VAR, STDEV, SKEW for QTY, Discount and Total Revenue. Results were cross-checked with the ALS Stats add-on.
- QTY (skew 17.01) and Discount (skew 2.50) are strongly right-skewed → median and mode describe them better than the mean.
- Total Revenue is close to symmetric (skew 0.37) → mean and median are both reliable.

### Step 4 – Exploratory Data Analysis (pivot tables)
| Analysis | Pivot setup |
|---|---|
| A. Key metrics by campaign | Rows = Campaign · COUNTA Transaction ID, COUNTUNIQUE Customer ID, SUM QTY / Total Revenue / Discount |
| B. Revenue-to-Discount ratio by campaign | Total Revenue ÷ Total Discount, plus average revenue per transaction |
| C. Best product category | Rows = Category Name · same metrics + Revenue ÷ Discount |
| D. Best category per campaign | Rows = Category, Columns = Campaign · calculated field `SUM(Total Revenue)/SUM(Discount)` · categories with fewer than 30 transactions per campaign excluded |

### Step 5 – Hypothesis testing (A/B test)
- H0: mean transaction value A = B · H1: mean A ≠ B · alpha = 0.05
- Variance ratio = VAR(B) ÷ VAR(A) = 1.47 (≤ 4) → equal variance assumed
- `=T.TEST(group_A, group_B, 2, 2)` (two-tailed, equal variance)

### Step 6 – Recommendations
Findings turned into actions with the **OBIPR** framework: Observation → Business Impact → Isolation → Prioritization → Recommendation.

## 4. Key Insights

![Key metrics by campaign](images/campaign-key-metrics.png)

- **11/11 brought the most revenue:** Rp16.62 B (about 12% above the other campaigns), plus the most customers and the highest revenue per transaction (Rp4.89 M).
- **12/12 used its discount most efficiently:** Rp58.54 revenue for every Rp1 of discount, compared with Rp54.92 (11/11) and Rp53.83 (10/10).
- **Men's Fashion is the strongest category:** 32% of total revenue and the highest ratio (116.03). It ranks #1 in two campaigns and #2 in the third, so its performance is consistent.

![Category ratio per campaign](images/category-ratio-per-campaign.png)

- **The new product page increases spending:** Group B spent Rp830,460 per user vs Rp746,103 in Group A (+Rp84,358, +11.3%). p-value = 3.38 × 10⁻¹⁵ < 0.05 → reject H0.

![A/B test result](images/ab-test-result.png)

- **Customer behaviour:** most transactions are 1 unit (median QTY = 1) and at least half get no discount (median discount = Rp0). Revenue grows through more transactions, not bigger baskets.

## 5. Recommendations
1. **Use 11/11 as the base scenario** and keep its discount budget, but allocate discounts selectively like 12/12, prioritising high-ratio categories. Track a revenue-to-discount ratio of at least 58 per campaign.
2. **Roll out the new product page before 1/1** and monitor transaction value, conversion rate and transaction count for 2–4 weeks with a small holdout group.
3. **Put Men's Fashion front and centre** on homepage and banners.
4. **Move School & Education promotions** to the new school year (June–July), since its strong 10/10 result rests on only 53 transactions.
5. **Create a tiered bulk-buyer program**, since 11 of the 12 largest orders came from 10/10.

_Simulation: keeping the 11/11 budget at 12/12 efficiency gives ≈ Rp53.15 B (+14.9%); adding the new page lift gives ≈ Rp55.50 B (+19.9%). Assumes the discount ratio holds at a larger budget and Q1 customers behave like Q4 customers._

## 6. Files
- `TokoBli_Campaign_Analysis.pdf` – full presentation (17 slides)
- `images/` – key slides used in this README

## 7. What I Learned
- **Match the metric to the question.** For "which category uses the lowest discount budget", my mentor pointed out that Total Discount or a **Discount-to-Revenue ratio** (discount ÷ revenue) describes budget consumption more directly than the Revenue-to-Discount ratio I used in EDA C.
- **Filter small samples.** Excluding categories with fewer than 30 transactions prevented a category with only 16 transactions from looking like the "best" one.
- **End with actions.** Every insight should lead to a concrete next step the business can take.
