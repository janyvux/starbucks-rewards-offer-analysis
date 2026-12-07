![Starbucks Rewards Offer Analysis](banner.png)
# Starbucks Rewards Offer Analysis

**Group project** · End-to-end data analytics project on the **Starbucks Rewards mobile app** dataset: data cleaning, merging three tables, offer funnel analysis, customer segments and machine-learning models that predict who will respond to an offer.

**Tools:** Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Google Colab

---

## Objective

We analyse how customers react to three kinds of promotional offers sent through the app: **BOGO** (buy one, get one), **Discount** and **Informational**. We answer four questions:

1. Which offers and communication channels perform best?
2. Which customer segments respond most to offers?
3. How many rewards are paid to customers who never saw the offer?
4. Can a machine-learning model predict, before sending, whether a customer will respond?

## Datasets

| File | Content | Size |
|---|---|---|
| `portfolio.csv` | the 10 offers: reward, difficulty (spend required), duration, channels, offer type | 10 rows |
| `profile.csv` | demographics of the members: age, gender, income, join date | 17,000 rows |
| `transcript.csv` | app activity log: offers received, viewed, completed, and transactions | 59,980 rows |

## Data cleaning

- **Portfolio:** the channels were split across four columns (`channels/0` to `channels/3`). We converted them into four 0/1 columns (`email`, `mobile`, `social`, `web`) and created a readable `offer_name`.
- **Profile:** 2,175 customers (12.8%) had `age = 118`, and all of them also had missing gender and income. 118 is a placeholder for an incomplete profile, so we replaced it with NaN, filled missing gender with `"Unknown"` and added a `profile_missing` flag. We also converted the join date and computed membership tenure (`tenure_days`).
- **Transcript:** we removed **19,997 exact duplicate rows** (39,983 unique events left) and merged `value/offer id` and `value/offer_id` into one `offer_id` column.
- **Merge:** one row per customer who received an offer (12,650 customers). The other 4,350 members received no offer and serve as a comparison group.
  - `success = 1` when the customer **viewed the offer before completing it**.
  - `unaware_completion = 1` when the customer completed the offer **without viewing it first**.

## Key findings

### 1. Offer funnel
![Funnel](images/03_funnel_by_offer_type.png)

80.2% of BOGO and 66.6% of Discount offers were viewed, but their success rates are close: **27.4% (BOGO)** and **25.4% (Discount)**.

### 2. The specific offer matters more than its type
![Success by offer](images/04_success_by_offer.png)

The best offers are **BOGO 5/5 (5d)** (39.2%) and **Discount 3/7 (7d)** (39.1%). The worst is **Discount 5/20 (10d)** at only **7.2%**: the $20 spend requirement is too high, and it is sent neither on social media nor on mobile.

### 3. Social media is the strongest channel
![Social media](images/05_social_media.png)

| | View rate | Success rate |
|---|---|---|
| Sent on social media | **91.0%** | **27.9%** |
| Not sent on social media | 44.0% | 10.9% |

### 4. Rewards paid on offers nobody saw
Of 3,453 completed offers, **784 (22.7%)** were completed by customers who never viewed the offer first: **$3,951** in rewards paid for purchases that would probably have happened anyway.

### 5. Who responds most?

- **Income:** success rises from 21.0% ($30–50k) to **37.5%** ($75–100k).
- **Missing profile:** customers who never completed their profile almost never respond (**3.9%**).
- **Gender:** women respond more than men (35.1% vs 25.5%), partly because of their higher average income ($71k vs $61k).

### 6. Offers are linked to higher spending
![Spending](images/06_spend_by_offer_group.png)

| Group (complete profiles) | Average spend | Made a purchase |
|---|---|---|
| No offer | $6.00 | 35.4% |
| Informational | $10.76 | 51.3% |
| Discount | $15.21 | 55.5% |
| BOGO | $15.67 | 59.1% |

### 7. Predicting who will respond
We kept only BOGO and Discount offers and used features known **before** sending: reward, difficulty, duration, channels, age, income, tenure, profile missing, offer type and gender. Data split: 70% train / 30% test, stratified.

| Model | Accuracy | Precision | Recall | F1-score |
| :--- | :---: | :---: | :---: | :---: |
| Logistic Regression | 0.734 | 0.463 | 0.055 | 0.098 |
| Decision Tree | **0.779** | 0.628 | **0.398** | **0.487** |
| Random Forest | **0.779** | **0.648** | 0.361 | 0.464 |

![Confusion matrices](images/08_confusion_matrices.png)

Decision Tree and Random Forest clearly beat Logistic Regression, which struggles with the imbalanced target (only 26.4% successes). Random Forest has the highest precision; Decision Tree has the best recall and F1-score.

![Feature importance](images/07_feature_importance.png)

**Top drivers (Random Forest):** `tenure_days` (0.355), `income` (0.130), `social` (0.100), `age` (0.085), `profile_missing` (0.070).

## Recommendations

1. **Always include social media** on promotional offers, to maximise views and reduce unaware completions.
2. **Redesign or drop Discount 5/20 (10d)** (7.2% success) and focus on low-difficulty offers such as BOGO 5/5 and Discount 3/7.
3. **Target offers with the model** instead of sending them to everyone, and avoid high-cost rewards for incomplete profiles (3.9% response).

## Limitations

- The transcript covers only the first 90 hours (~3.75 days), while some offers last up to 10 days.
- Each customer received only one offer, so we cannot compare several offers for the same person or measure long-term behaviour.
- The dataset is a simulation released by Starbucks for learning purposes.

## How to run

1. Open `Starbucks_Rewards_Offer_Analysis.ipynb` in **Google Colab**.
2. Run the cells in order. When the upload button appears, upload the three files from the `data/` folder.

To run locally instead (Jupyter), skip the `google.colab` upload cell and place the CSV files next to the notebook:

```bash
git clone https://github.com/janyvux/starbucks-rewards-offer-analysis.git
cd starbucks-rewards-offer-analysis
pip install -r requirements.txt
```

## Repository structure

```
├── Starbucks_Rewards_Offer_Analysis.ipynb   # full analysis with outputs
├── data/                                    # portfolio.csv, profile.csv, transcript.csv
├── images/                                  # charts used in this README
├── requirements.txt
└── README.md
```

## Team

Group project, MSc International Management, Rennes School of Business.

- **Huong Diu Vu** · [LinkedIn](https://www.linkedin.com/in/diu-vu-huong-b559ab263)
- **Daniela Garcia Oliden** [LinkedIn](https://www.linkedin.com/in/dgarciaoliden/)
- **Vasantharaja Velusamy** · [LinkedIn](https://www.linkedin.com/in/vasantharaja-velusamy/)
- **Tsai-Hsuan Li** · [LinkedIn](https://www.linkedin.com/in/%E9%87%87%E7%92%87-%E6%9D%8E-234b60416/)
- **Hsiao-Han Huang** · [LinkedIn](https://www.linkedin.com/in/hsiao-han-huang-a75030147/)
