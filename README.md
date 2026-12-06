<p align="center">
  <img src="./banner.png" alt="Starbucks Rewards Offer Analysis" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Google Colab">
  <img src="https://img.shields.io/badge/Machine_Learning-00754A?style=for-the-badge" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Data_Analytics-0078D4?style=for-the-badge" alt="Data Analytics">
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/janyvux/starbucks-rewards-offer-analysis?style=flat-square" alt="Stars">
  <img src="https://img.shields.io/github/forks/janyvux/starbucks-rewards-offer-analysis?style=flat-square" alt="Forks">
  <img src="https://img.shields.io/github/contributors/janyvux/starbucks-rewards-offer-analysis?style=flat-square" alt="Contributors">
  <img src="https://img.shields.io/github/last-commit/janyvux/starbucks-rewards-offer-analysis?style=flat-square" alt="Last Commit">
  <img src="https://img.shields.io/github/repo-size/janyvux/starbucks-rewards-offer-analysis?style=flat-square" alt="Repository Size">
</p>

# Which Starbucks offers actually change customer behaviour?

End-to-end data analytics project on the **Starbucks Rewards mobile app** dataset: data cleaning, merging three tables, funnel analysis, customer segmentation and a machine-learning model that predicts who will respond to an offer.


---

## The business problem

Starbucks sends its Rewards members three kinds of offers through the app: **BOGO** (buy one, get one), **discounts** and **informational** messages. Offers cost money, and not every customer reacts the same way. This project answers four questions:

1. Which offers are seen and used most, and through which channels?
2. Which customers respond, and which do not?
3. Are rewards paid to customers the offer never reached?
4. Can we predict, before sending, whether a customer will respond?

## The data

| File | One row = | Size |
|---|---|---|
| `portfolio.csv` | one of the 10 offers (reward, spend required, duration, channels, type) | 10 rows |
| `profile.csv` | one Rewards member (age, gender, income, date joined) | 17,000 rows |
| `transcript.csv` | one app event: offer received / viewed / completed, or a transaction | 59,980 rows |

**Data quality issues found and fixed**

- `age = 118` for 2,175 members: a placeholder for "profile not filled in" (the same members have no gender and no income). Replaced with missing values plus a `profile_missing` flag.
- **19,997 exact duplicate events** (one third of the transcript), which would have doubled every count.
- The offer id stored under two different keys (`offer id` and `offer_id`), merged into one column.
- Channels spread over four columns, converted to one 0/1 column per channel.

## Key findings

### 1. About 1 in 4 customers sees an offer and then uses it
![Funnel](images/02_funnel.png)

### 2. The best offer converts 5× more than the worst, and social media makes the difference
![Offers](images/03_offers.png)

- The three weakest offers are the three **not sent on social media**.
- Same offer (BOGO 5/5), with and without social: **96% vs 47%** viewed, **39% vs 18%** used.
- Offers on social are viewed by **91%** of recipients, against **44%** otherwise.

### 3. 23% of redeemed offers were never seen
784 of 3,453 completed offers were completed by customers who **had not viewed the offer**: **$3,951** in rewards paid for purchases the offer did not trigger.

### 4. Who responds
![Income](images/05_income.png)

- Response grows with **income** (20–22% under $50k → 35–40% at $75–100k).
- Members with **no profile** almost never respond (3–5%).
- **Loyal members** (joined 2015–2016) respond 36–41%; **new 2018 members** only 13%.

### 5. Offers are linked to more spending
![Spend](images/06_spend.png)

Compared with 3,800 members who received **no offer** (similar income), members who received an offer spent 1.8 to 2.6 times as much in the first four days. Even a free informational message is linked to +80%.

### 6. Predicting who will respond
| Model | Accuracy | Recall | ROC AUC (test) | ROC AUC (5-fold CV) |
|---|---|---|---|---|
| Baseline (always "no") | 0.736 | 0.000 | 0.500 | 0.500 |
| Logistic regression | 0.669 | 0.769 | 0.772 | 0.752 |
| Decision tree | 0.669 | 0.789 | 0.779 | 0.761 |
| **Random forest** | **0.726** | **0.758** | **0.808** | **0.790** |

![Model](images/07_model_eval.png)

The random forest finds 76% of real responders, and about half of the customers it flags do respond (twice the 26% base rate). Top drivers: membership tenure, social channel, missing profile, income and spend required.

## Recommendations

1. **Always add social media** to offers: it doubles views and multiplies success by 2.5.
2. **Redesign "spend $20, get $5"**: 7% success. Lower the threshold and add mobile and social.
3. **Favour easy offers** (spend $5–7): up to 39% success.
4. **Stop paying unseen rewards**: count an offer only once it has been opened in the app.
5. **Target by segment**: BOGO for incomes above $75k, simple offers for new members, profile completion first for members without one.
6. **Use the model** to pick the best offer for each customer before a campaign.

## Limitations

- The data covers only ~90 hours after sending, while offers last 3–10 days.
- The dataset is a **simulation** released by Starbucks for learning purposes: patterns are realistic, numbers are not Starbucks' real results.
- Each customer received only one offer, and the spending comparison is observational (an A/B test would confirm it).

## How to run

```bash
git clone https://github.com/<your-username>/starbucks-rewards-offer-analysis.git
cd starbucks-rewards-offer-analysis
pip install -r requirements.txt
jupyter notebook Starbucks_Rewards_Offer_Analysis.ipynb
```

**Google Colab:** open the notebook in Colab, upload the three files from `data/`, and set `DATA = ""` in section 2.

## Repository structure

```
├── Starbucks_Rewards_Offer_Analysis.ipynb   # full analysis, executed, with comments
├── data/                                    # portfolio.csv, profile.csv, transcript.csv
├── images/                                  # charts used in this README
├── requirements.txt
└── README.md
```

## Author

**Vu Huong Diu (Jany)**, MSc International Management-Data Analytics specialization, Rennes School of Business
[LinkedIn](https://www.linkedin.com/in/diu-vu-huong-b559ab263)

**Tsai-Hsuan Li (Vera)**, MSc International Management-Data Analytics specialization, Rennes School of Business
[LinkedIn](https://www.linkedin.com/in/采璇-李-234b60416)

[Vasantharaja Velusamy](https://github.com/vasanth-techspace) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vasantharaja-velusamy/)

**Hsiao-Han Huang (Roxanne)**, MSc International Management-Data Analytics specialization, Rennes School of Business
[LindedIn](https://www.linkedin.com/in/hsiao-han-huang-a75030147/)

**Daniela García Oliden**, MSc International Management-Data Analytics specialization, Rennes School of Business
[www.linkedin.com/in/dgarciaoliden]
