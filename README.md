# Supply Chain Dataset Analysis (Exploratory Data Analysis)

**Author:** Suparna

## Problem statement
Analyse product, sales, inventory, supplier, manufacturing, quality and logistics data for 100 SKUs to find where a supply chain team should look first.

**Approach:** data understanding, quality checks, feature engineering, univariate, bivariate, multivariate and lifecycle analysis, statistical tests with multiple-testing correction, and recommendations.

## Summary of findings
- **Data consistency warning:** revenue is almost unrelated to price x units sold (r = 0.07).
- **Quality:** only 23% of SKUs passed inspection; 36% failed and 41% are pending.
- **Strongest lead:** Supplier 4 fails 67% of inspections against 29% for the others (unadjusted Fisher p = 0.0055). It was picked after looking at the data, so verify it.
- **Defects:** 32% of SKUs have a defect rate above 3% (an illustrative threshold).
- **Logistics:** Road is fastest and Sea slowest; shipping times differ by mode (p = 0.008), though this is weak after correction.
- **Inventory:** 7 SKUs sold over 600 units while holding 10 or fewer in stock.
- **Not found:** no economies of scale, no cost-based pricing, no 80/20 revenue concentration.
- **No predictive signal:** linear and random forest models scored below zero cross-validated R².
- No correlation and no group difference stayed significant after Benjamini-Hochberg correction.

## Recommendations
1. Audit Supplier 4 and tighten incoming inspection.
2. Clear the pending inspection backlog.
3. Set reorder points for high-selling, low-stock SKUs.
4. Pilot Road (urgent) against Sea (flexible) on the same lanes.
5. Review pricing against manufacturing cost.
6. Fix data capture: units, revenue definition, dates, stockout flag.

## Repository contents
| Path | Description |
|---|---|
| `Supply_Chain_EDA.ipynb` | Analysis notebook with outputs |
| `Supply_Chain_EDA_Presentation.pptx` | 71-slide presentation |
| `data/supply_chain_data.csv` | Original dataset |
| `images/` | Charts saved by the notebook |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Supply_Chain_EDA.ipynb
```

## Limitations
Only 100 SKUs, no dates, unstated units, inconsistent revenue figures and observational data. Treat results as leads, not proof.
