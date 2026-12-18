# 📉 Telco Customer Churn Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mahamoudHassan-glitch/telco-churn-analysis/blob/main/telco_churn_analysis.ipynb)

Analysing why customers leave a telecom company and building a model that predicts which customers are likely to churn, so the business can act before they go.

---

## 🎯 Business Question

> **Which customers are most likely to leave, and what can the company do to keep them?**

Keeping an existing customer is usually cheaper than winning a new one. This project finds the main drivers of churn and ranks customers by risk so a retention team knows who to contact first.

---

## 📂 Dataset

| Item | Detail |
|------|--------|
| Source | [Kaggle – Telco Customer Churn (blastchar)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (IBM sample data) |
| File | `WA_Fn-UseC_-Telco-Customer-Churn.csv` |
| Size | 7,043 customers × 21 columns |
| Target | `Churn` – Yes / No (did the customer leave in the last month?) |

**Main column groups**

- **Customer info:** gender, SeniorCitizen, Partner, Dependents
- **Account info:** tenure (months), Contract, PaperlessBilling, PaymentMethod, MonthlyCharges, TotalCharges
- **Services:** PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies

---

## 🛠️ Tools Used

- **Google Colab** – running the notebook
- **Python:** pandas, numpy, matplotlib, seaborn, scikit-learn
- **GitHub** – storing the data, notebook and version history

---

## 🔄 Project Steps

1. **Load data** from this repository into Colab
2. **Clean data**
   - Converted `TotalCharges` from text to numbers
   - Removed 11 rows with blank `TotalCharges` (new customers with 0 tenure)
   - Dropped `customerID`
   - Encoded `Churn` as 1 = Yes, 0 = No
3. **Explore (EDA)** – churn rate by contract, internet type, payment method, tenure and services
4. **Model** – Logistic Regression and Random Forest (80/20 train-test split, balanced classes)
5. **Evaluate** – recall, precision, F1 and ROC-AUC (not just accuracy, because only ~26% of customers churn)
6. **Explain** – feature importance to see what drives churn
7. **Recommend** – business actions based on the findings

---

## 📊 Key Findings

> ⚠️ *Example figures – replace with the exact numbers from your own notebook.*

| Finding | Result |
|---------|--------|
| Overall churn rate | ~26.5% |
| Month-to-month contract churn | ~43% (vs ~11% one-year, ~3% two-year) |
| Fiber optic internet churn | ~42% |
| Electronic check payers churn | ~45% |
| Highest-risk period | First 6–12 months of tenure |
| No tech support / online security | Much higher churn than customers who have them |

**Model results (test set)**

| Model | ROC-AUC | Recall (Churn) | Precision (Churn) |
|-------|---------|----------------|-------------------|
| Logistic Regression | ~0.84 | ~0.78 | ~0.52 |
| Random Forest | ~0.83 | ~0.70 | ~0.55 |

**Top churn drivers:** contract type, tenure, monthly charges, internet service type, payment method, tech support.

---

## 💡 Business Recommendations

1. **Move customers to longer contracts** – offer discounts or perks for switching from month-to-month to 1- or 2-year plans.
2. **Strong onboarding for new customers** – extra support and check-ins during the first 6 months.
3. **Bundle tech support & online security** – customers with these services stay longer.
4. **Encourage automatic payments** – nudge electronic-check users toward bank transfer or card auto-pay.
5. **Review fiber pricing and quality** – high churn among fiber users suggests price or service issues.
6. **Use the model weekly** – score all customers and give the top-risk list to the retention team.

---

## 📁 Repository Structure

```
telco-churn-analysis/
├── README.md                                  ← this file
├── WA_Fn-UseC_-Telco-Customer-Churn.csv       ← dataset
└── telcochurn.ipynb                 ← Colab notebook
```

---

## ▶️ How to Run

1. Click the **Open in Colab** badge at the top of this page.
2. In Colab, go to **Runtime → Run all**.
3. The notebook loads the data directly from this repository – no downloads or API keys needed.

---

## 🚀 Next Steps

- Try XGBoost / LightGBM for better accuracy
- Use SHAP to explain predictions for individual customers
- Tune the decision threshold to balance catching churners vs. cost of offers
- Build a simple Streamlit dashboard for the retention team

---

## 👤 Author

**Your Name**
Arusha, Tanzania
📧 your.email@example.com · 🔗 [LinkedIn](https://www.linkedin.com/in/your-profile)

*Last updated: December 2026* 
