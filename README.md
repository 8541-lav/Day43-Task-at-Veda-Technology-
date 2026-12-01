# E-Commerce Customer Segmentation (RFM Analysis)

Segmenting online-retail customers by **Recency, Frequency and Monetary value (RFM)** and turning the result into a campaign recommendation: who to target, with what offer, and why.

**Tools:** Python (pandas, scikit-learn, matplotlib, seaborn), Excel
**Dataset:** [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (`online_retail_II.xlsx`, Dec 2009 - Dec 2011, ~1.07M transaction lines)

## Business question
Which customers deserve a loyalty offer, and which need a win-back campaign?

## Approach
1. **Clean:** combined both sheets and removed 34,335 duplicate rows (the sheets overlap on 1-9 Dec 2010), rows with no Customer ID, cancellations (invoices starting with `C`) and rows with zero/negative quantity or price. This leaves 779,425 rows, 5,878 customers and about GBP 17.4M revenue.
2. **RFM table:** Recency = days since last purchase (snapshot 10 Dec 2011), Frequency = distinct invoices, Monetary = total revenue.
3. **Score:** quintile scores 1-5 for each metric (5 = best), giving an RFM score such as `555`.
4. **Rule-based segments:** nine named segments (Champions, Loyal Customers, Can't Lose Them, At Risk, Lost / Hibernating, etc.).
5. **K-Means:** log-transformed and standardised RFM, k = 4 chosen using elbow and silhouette analysis, clusters named from their median RFM profile.
6. **Recommend:** a campaign for each segment, ranked by recoverable value.

## Key findings
| K-Means segment | Customers | % of customers | % of revenue | Median recency | Median orders | Median spend |
|---|---|---|---|---|---|---|
| Champions | 1,117 | 19.0% | 72.1% | 15 days | 13 | GBP 5,232 |
| At-Risk Loyals | 1,474 | 25.1% | 17.9% | 162 days | 5 | GBP 1,587 |
| Promising Newcomers | 1,231 | 20.9% | 5.9% | 23 days | 3 | GBP 721 |
| Lost | 2,056 | 35.0% | 4.0% | 400 days | 1 | GBP 291 |

- The top 10% of customers generate about 64% of revenue.
- **Recommendation:** run a personalised win-back campaign for **At-Risk Loyals** (priority, including the high-value "Can't Lose Them" group), protect **Champions** with a VIP/loyalty programme (no discounts), nurture **Promising Newcomers** toward a second and third order, and use only low-cost email for **Lost** customers.
- Test the win-back campaign with an A/B test against a holdout group before scaling.

Full write-up: [`RFM_Customer_Segmentation_Report.docx`](RFM_Customer_Segmentation_Report.docx)

## Visuals
| | |
|---|---|
| ![Clusters](charts/02_cluster_pca.png) | ![Share of customers vs revenue](charts/04_segment_size_vs_revenue.png) |
| ![Recency vs Frequency](charts/03_recency_frequency.png) | ![Elbow and silhouette](charts/01_elbow_silhouette.png) |

## Repository structure
```
.
├── rfm_analysis.py                        # full pipeline: clean -> RFM -> segments -> K-Means -> charts -> exports
├── RFM_Customer_Segmentation_Report.docx  # report with one-page recommendation
├── data/
│   ├── rfm_scores_all_customers.csv       # RFM score table for all 5,878 customers
│   ├── rfm_results.xlsx                   # Excel workbook (scores + segment summaries)
│   ├── segment_summary_rule_based.csv
│   └── segment_summary_kmeans.csv
└── charts/                                # all figures (PNG)
```

## How to run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl
# download online_retail_II.xlsx from the UCI link above into this folder
python rfm_analysis.py
```
Outputs are written to `data/` and `charts/`.

## Limitations
- About 23% of transaction lines have no Customer ID and are excluded, so results cover identified customers only.
- Many customers appear to be trade/wholesale buyers, so spend is heavily skewed. Log-scaling is used before clustering.
- RFM ignores product mix, margin and returns, which are not netted off.
- The campaign uplift figure in the report is an illustrative assumption, not a forecast.

## Next steps
- Build a Power BI or Tableau dashboard by importing `data/rfm_scores_all_customers.csv`.
- Add margin and product-category data, and run the win-back A/B test.
