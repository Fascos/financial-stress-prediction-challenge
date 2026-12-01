# Financial Risk Prediction & Liquidity Stress Analytics

**Predictive Modelling | Financial Behaviour Analytics | Machine Learning**

## Overview

Financial institutions need reliable ways to identify customers who may face short-term liquidity challenges. Recognising early warning signals in customer financial behaviour can support better risk monitoring, customer engagement, and financial decision-making.

This project focuses on developing a machine learning solution to predict the likelihood of a customer experiencing liquidity stress within the next 30 days.

Using historical financial activity, transaction behaviour, account balances, and customer profile information, the solution identifies patterns associated with potential liquidity stress and generates probability-based predictions.

The model was developed and benchmarked through the **Zindi Financial Stress Prediction Challenge (October 2026)**.

**Competition:** [Financial Stress Prediction Challenge – Zindi](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-10-09)

## Business Problem

Liquidity stress can affect a customer's ability to meet immediate financial obligations. However, changes in financial stability are not always visible through a single transaction or account balance.

This project addresses the problem by analysing multiple months of customer financial behaviour to identify early indicators of potential liquidity stress.

The objective is to move beyond static financial indicators and use behavioural patterns to generate forward-looking risk predictions.

## Solution

A supervised machine learning approach was developed to estimate the probability that a customer would experience liquidity stress within the next 30 days.

The solution incorporates:

- Historical account balance analysis.
- Customer inflow and outflow patterns.
- Transaction frequency and amount trends.
- Cash flow behaviour.
- Balance depletion and drawdown indicators.
- Customer profile and financial activity information.
- Engineered behavioural and peer-relative features.

The output is a probability score that can support customer risk segmentation and further financial analysis.

## Dataset

The modelling dataset contained:

| Dataset component | Records |
|---|---:|
| Training dataset | 40,000 |
| Test dataset | 30,000 |
| Original features | 184 |

The target variable was:

`liquidity_stress_next_30d`

The dataset included customer demographic information, monthly financial balances, deposits, withdrawals, transfers, payments, transaction activity, and customer segmentation variables.

## Technical Implementation

### 1. Data Analysis and Preparation

Performed structured exploratory data analysis to understand financial behaviour, investigate target distribution, identify important patterns, and prepare the data for predictive modelling.

### 2. Behavioural Feature Engineering

Developed additional features to capture financial patterns across six months of historical data.

Key feature groups included:

- Monthly inflows, outflows, and net cash flow.
- Rolling averages, volatility, and trends.
- Balance and cash flow slopes.
- Outflow-to-inflow ratios.
- Balance depletion and drawdown.
- Changes in withdrawal and transaction behaviour.
- Peer-relative account balance indicators.

This enabled the model to learn from financial behaviour over time rather than relying only on individual raw variables.

### 3. Predictive Modelling

Evaluated multiple machine learning algorithms:

- Random Forest
- XGBoost
- LightGBM

LightGBM was selected for further optimisation based on its validation performance.

### 4. Model Optimisation

Applied systematic model experimentation, including:

- Hyperparameter tuning.
- Feature importance analysis.
- Feature selection experiments.
- Evaluation of engineered behavioural indicators.
- Probability-based performance assessment.

### 5. Model Validation

Used a stratified 80/20 training-validation split to assess model generalisation.

The model was evaluated using Log-Loss, ROC-AUC, and Brier Score.

## Model Performance

<text>**Best recorded local validation results**</text>

| Evaluation metric | Result |
|---|---:|
| Log-Loss | **0.269282** |
| ROC-AUC | **0.891016** |
| Brier Score | **0.081566** |

These metrics demonstrate the model's ability to distinguish between customers with different liquidity stress outcomes while generating probability estimates.

*Note: These are local validation results and should not be confused with the Zindi competition leaderboard score.*

## Competition Benchmark

The model was evaluated through the Zindi Financial Stress Prediction Challenge.

| Benchmark | Result |
|---|---:|
| Final leaderboard position | **120 / 204** |
| Final competition score | **0.693947871** |
| Leading participant's score | 0.744678223 |

The competition provided an external benchmark for assessing the predictive solution against submissions from other participants.

[View the competition leaderboard and challenge](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-10-09)

## Final Prediction Pipeline

After model selection and validation, the final model was trained using the complete training dataset of 40,000 records.

It then generated probability predictions for 30,000 unseen test records.

The final submission followed the competition's required format:

- `ID`: Customer record identifier.
- `Target`: Predicted probability of liquidity stress.

All 30,000 test records received predictions, with no missing prediction values.

## Technology Stack

| Area | Tools |
|---|---|
| Programming | Python |
| Data processing | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Machine learning | Scikit-learn |
| Gradient boosting | LightGBM, XGBoost |
| Development | Google Colab, Jupyter Notebook |
| Model benchmarking | Zindi |

## Business Applications

The modelling approach demonstrates how historical financial behaviour can be translated into predictive risk indicators.

Potential applications include:

- Early identification of customers showing signs of liquidity stress.
- Customer financial risk monitoring.
- Data-driven customer segmentation.
- Supporting targeted financial wellness interventions.
- Improving financial behaviour analysis and risk assessment.

The predictions are intended as decision-support indicators, not standalone financial decisions.

## Project Outcomes

- Developed an end-to-end financial stress prediction pipeline.
- Engineered behavioural features from six months of financial activity.
- Evaluated and optimised multiple machine learning algorithms.
- Achieved a validation ROC-AUC of **0.891016**.
- Generated predictions for 30,000 unseen records.
- Achieved position **120 out of 204 participants** in the Zindi competition.

## Conclusion

This project demonstrates the application of machine learning to financial behaviour analytics, with a focus on identifying potential liquidity challenges before they occur.

By combining historical transaction analysis, behavioural feature engineering, and gradient boosting models, the solution provides a practical foundation for probability-based financial risk assessment.

**Project Category:** Financial Risk Analytics & Predictive Modelling

**Benchmark:** Zindi Financial Stress Prediction Challenge – October 2026

**Leaderboard Position:** 120 / 204
