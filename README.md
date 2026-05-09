# Marketing Budget Optimization using Linear Regression

## Project Overview:-

This project focuses on analyzing marketing channel performance and optimizing marketing budget allocation using Machine Learning and Business Analytics techniques. The main objective is to identify which marketing channels contribute the most to sales revenue and help businesses make data-driven budget decisions.

The project uses Exploratory Data Analysis (EDA), Multiple Linear Regression, ROI analysis, and channel effectiveness evaluation to understand the impact of different marketing channels on sales revenue.

---

# Business Problem:-

Companies invest heavily in multiple marketing channels such as TV, Radio, Social Media, Search Ads, and Influencer Marketing. However, businesses often struggle to identify which channels generate the highest return and which channels should receive more or less budget allocation.

This project helps solve the following business problems:

- Identify the most effective marketing channels
- Predict sales revenue based on marketing spend
- Optimize marketing budget allocation
- Improve Return on Ad Spend (ROAS)
- Support data-driven business decision making

---

# Dataset Description:-

The dataset contains marketing campaign information including advertising spend across different channels and corresponding sales revenue.

### Features Used

| Column Name | Description |
|---|---|
| CampaignID | Unique campaign identifier |
| Month | Campaign month |
| Region | Campaign region |
| TV_Spend | Amount spent on TV advertisements |
| Radio_Spend | Amount spent on radio advertisements |
| SocialMedia_Spend | Amount spent on social media marketing |
| SearchAds_Spend | Amount spent on search advertisements |
| Influencer_Spend | Amount spent on influencer marketing |
| Sales_Revenue | Total sales revenue generated |



---

# Data Cleaning and Preprocessing:-

The following preprocessing steps were performed before model building:

- Dataset overview and structure checking
- Missing value detection
- Duplicate value checking
- Data type verification
- Summary statistics generation
- Outlier detection using boxplots
- Feature selection for regression analysis

### Missing Value Handling

Missing values found in the dataset were handled using mean imputation for numerical columns.

### Outlier Detection

Boxplots were used to identify outliers in marketing spend and sales revenue columns.

---

# Exploratory Data Analysis (EDA):-

EDA was performed to analyze relationships between marketing channels and sales revenue.

### Analysis Performed

- Distribution plots of marketing spend channels
- Distribution plot of sales revenue
- Scatter plots between each channel and sales revenue
- Correlation heatmap
- Channel-wise business impact analysis

### Key Insights

- Radio Spend showed a strong positive relationship with sales revenue.
- Search Ads Spend had a significant contribution to customer conversion.
- TV Spend moderately impacted sales growth and brand visibility.
- Social Media Spend improved engagement but had relatively lower revenue impact.
- Influencer Spend showed high ROAS but lower direct contribution in regression analysis.

---

# Model Building

A Multiple Linear Regression model was built using marketing spend variables as input features and sales revenue as the target variable.

### Input Variables

- TV_Spend
- Radio_Spend
- SocialMedia_Spend
- SearchAds_Spend
- Influencer_Spend

### Target Variable

- Sales_Revenue

### Steps Performed

- Train-test split
- Model training using Linear Regression
- Sales prediction on test data
- Model evaluation using regression metrics
- Coefficient interpretation

---

# Model Evaluation Results:-

| Metric | Value |
|---|---|
| MAE | 19.87 |
| MSE | 913.16 |
| RMSE | 30.22 |
| R² Score | 0.86 |

### Evaluation Interpretation

- The model achieved an R² score of approximately 0.86, which means the model explains around 86% of the variance in sales revenue.
- Low error values indicate that the model predictions are reasonably accurate.
- The regression model performs effectively for marketing budget analysis and sales prediction.

---

# Channel Effectiveness Analysis

### Marketing Channel Coefficients:-

| Channel | Coefficient |
|---|---|
| Radio Spend | 3.41 |
| Search Ads Spend | 2.67 |
| TV Spend | 1.45 |
| Social Media Spend | 0.69 |
| Influencer Spend | 0.20 |

### Business Interpretation

- Radio Spend has the strongest positive impact on sales revenue.
- Search Ads are highly effective for customer conversion.
- TV advertisements contribute positively to brand awareness.
- Social Media marketing supports engagement but has lower sales impact.
- Influencer marketing generated high ROAS but lower regression impact.

---

# ROI and ROAS Analysis

Return on Ad Spend (ROAS) analysis was performed to measure marketing efficiency across channels.

### Key Findings

- Influencer marketing showed the highest ROAS.
- Radio advertising demonstrated strong effectiveness and high business impact.
- Search Ads provided consistent customer conversion performance.
- TV marketing delivered moderate returns.
- Social Media marketing showed average effectiveness.

---

# Budget Recommendations:-

Based on the analysis:

- Increase budget allocation for Radio Spend.
- Increase investment in Search Ads campaigns.
- Maintain moderate budget for TV advertising.
- Optimize Social Media campaigns carefully.
- Monitor Influencer campaigns before increasing investment.

### Risks to Consider

- Seasonal demand changes
- Market competition
- Customer behavior shifts
- Campaign performance uncertainty

---

# Visualizations

The project includes the following visualizations saved in the `images/` folder:

- Distribution plots
- Scatter plots
- Correlation heatmap
- ROAS analysis chart
- Marketing channel efficiency chart
- Outlier detection plots

---

# Project Structure

```bash
Part-4/
│
├── marketing_budget_optimization.ipynb
├── part_4_marketing_budget_optimization.csv
├── README.md
├── requirements.txt
├── dataset_source.md
│
└── images/
    ├── distribution plots
    ├── scatter plots
    ├── heatmap
    ├── roas analysis
    └── coefficient analysis
```

---

# How to Run the Project:-

## Step 1: Clone the Repository

```bash
git clone <repository_link>
```

## Step 2: Install Required Libraries

```bash
pip install -r requirements.txt
```

## Step 3: Open Jupyter Notebook

```bash
jupyter notebook
```

## Step 4: Run the Notebook

Open:

```bash
marketing_budget_optimization.ipynb
```

Run all cells sequentially.

---

# Conclusion

This project successfully demonstrates how Machine Learning and Business Analytics can help optimize marketing budget allocation. Using regression analysis and ROI evaluation, businesses can identify high-performing marketing channels and improve revenue generation through better budget planning.

---