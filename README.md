# Olist: will first-time buyers come back, and what can we do about it?

Olist is a Brazilian e-commerce marketplace. This analysis measures how often first-time buyers return and how long it takes, tests what about the first order drives it, and turns the answer into segments and experiments. It also rebuilds my earlier [repeat-purchase model](https://github.com/aoshi15/analysis-notebooks) properly, and shows why the original 96.8% accuracy was misleading.

## Key findings

- **About 3% of first-time buyers return within a year.** Those who do come back quickly (median 76 days). Returners are about 2% of customers and about 4% of revenue: **Olist is an acquisition-led business.**
- **A late first delivery hurts reputation and repeat business.** The average review falls from 4.3 to 2.6 stars, and late customers are about **20% less likely to return**. This holds within the same state (hazard ratio 0.80, 95% CI 0.67–0.97).
- **Category matters.** Fashion accessories buyers return at about 3× the rate of the weakest category (cool stuff), and bed/bath, sports and furniture are well above average. Auto, computer accessories and electronics sit below.
- **A repeat-purchase propensity model isn't worth building yet.** Using only what's known at the first order and testing on a later cohort, the best model's PR-AUC is 0.024 against a 0.018 base rate.

![Return by first experience](figures/return_by_first_experience.png)

## Recommendation

1. **Plan around acquisition.** Retention is a supporting lever, not the main growth engine.
2. **Fix and recover late deliveries:** prioritise carrier performance on the worst routes, and A/B test an automatic apology-plus-voucher against a random holdout.
3. **Send a second-purchase nudge within 90 days,** weighted towards fashion, home and lifestyle categories, and measure it with a holdout group.
4. **Wait on a propensity model** until behavioural data (browsing, app, email) is available.

| Segment | Share | Action |
|---|---|---|
| One-time, good experience | 65.9% | Automated nudge within 90 days, in repeatable categories |
| One-time, poor first experience (late or 1–2★) | 16.3% | Service recovery voucher (test against a holdout) |
| One-time, high value, good experience | 15.6% | Personal follow-up, related-category offers |
| Returned | 2.1% | Loyalty perks, cross-sell |

![Repeat by category](figures/repeat_by_category.png)

## Before and after: the repeat-purchase model

| | Original notebook | This analysis |
|---|---|---|
| Question | "Will this customer ever have more than one order?" | "Will a first-time buyer return within 180 days?" |
| Features | Recency from the **last** order (leaks the answer) and total spend | Only first-order facts: value, items, freight, installments, payment, category, state, delivery time, lateness, review |
| Split | Random | **Time-based:** train on earlier customers, test on later ones |
| Imbalance | Ignored | Class weights |
| Metric | Accuracy **96.9%**, but **recall 0%** | PR-AUC and capture rate vs random |
| Verdict | Looked accurate, found no one | Honest: little signal, so invest in levers and experiments instead |

## Approach

| Step | What I did |
|---|---|
| Definitions | Used `customer_unique_id` as the customer key. A repeat must be at least one day later: 862 customers only had same-day split baskets. Cut the data at 1 Sep 2018, because the export is incomplete after that |
| Survival analysis | Kaplan-Meier curves for time to second purchase, with customers who hadn't returned yet treated as censored. Log-rank tests by delivery lateness and review score |
| Confounding check | Cox proportional-hazards model **stratified by state**, controlling for order value |
| Category analysis | 180-day return rate by first-order category (categories with 1,000+ customers) |
| Modelling | Logistic regression and gradient boosting on first-order features, time-based split, PR-AUC |

## Limitations

- Observational: the late-delivery effect is consistent within states but isn't proven causal. The voucher experiment would test it.
- The dataset is a roughly 20-month sample of Olist orders, and purchases through other channels aren't visible.

## Files

| File | Contents |
|---|---|
| [`olist_repeat_purchase.ipynb`](olist_repeat_purchase.ipynb) | Full analysis with narrative |
| `figures/` | Charts used above |

## Reproduce

The notebook is saved with all outputs, so results and charts display on GitHub without running anything. To re-run it, download the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle and place the CSVs in `data/` (the data isn't committed), then:

```bash
pip install -r requirements.txt
jupyter lab olist_repeat_purchase.ipynb
```

**Tools:** Python, pandas, statsmodels (Kaplan-Meier, log-rank, Cox), scikit-learn, matplotlib.
