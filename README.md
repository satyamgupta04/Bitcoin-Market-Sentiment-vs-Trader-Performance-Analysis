# 📊 Bitcoin Market Sentiment vs Trader Performance Analysis

## 📌 Project Overview

This project explores the relationship between Bitcoin market sentiment and trader performance using historical trading data from Hyperliquid along with the Fear & Greed Index.

The main objective is to understand whether market emotions such as Fear and Greed have a measurable impact on trader profitability, win rate, risk behavior, and overall trading performance.

Additionally, the project aims to uncover hidden patterns in trading behavior and evaluate whether profitability can be partially predicted using sentiment and trading-related features.

---

## 📂 Datasets Used

### 1. Bitcoin Market Sentiment Dataset
- Columns: `date`, `classification`, `value`
- Represents daily market sentiment such as Fear, Greed, Extreme Fear, etc.

### 2. Hyperliquid Historical Trader Dataset
- Columns include: `account`, `execution_price`, `size_usd`, `side`, `timestamp`, `closed_pnl`, `fee`, etc.
- Contains detailed trade-level transaction data for multiple traders.

Both datasets were merged using the `date` column to align trading activity with market sentiment.

---

## 🛠️ Libraries Used

The following Python libraries were used:

- **pandas** – data manipulation and analysis  
- **numpy** – numerical computations  
- **matplotlib** – data visualization  
- **seaborn** – statistical visualization  
- **scipy.stats** – statistical testing (ANOVA)  
- **sklearn** – machine learning modeling and evaluation  

---

## ⚙️ Methodology

The project follows a structured data analysis workflow:

### 1. Data Cleaning & Preprocessing
- Converted timestamps into proper datetime format  
- Standardized column names for consistency  
- Created new features such as `is_profit` and `risk_ratio`  

### 2. Data Integration
- Merged trader dataset with sentiment dataset using the `date` column  

### 3. Exploratory Data Analysis (EDA)
- Analyzed sentiment distribution  
- Studied profitability trends across sentiment categories  
- Evaluated win rate and trading volume patterns  

### 4. Statistical Analysis
- Applied ANOVA test to check if sentiment significantly affects profitability  

### 5. Correlation Analysis
- Examined relationships between profitability and numerical trading features  

### 6. Machine Learning
- Built a Logistic Regression model to predict trade profitability  
- Evaluated using accuracy score and classification report  
- Interpreted feature importance for behavioral insights  

---

## 🔍 Key Findings

- Market sentiment has a noticeable impact on trader behavior, especially risk-taking and trading activity.  
- Traders generally perform better during **Greed and Extreme Greed** phases compared to Fear-driven markets.  
- Profitability differences across sentiment categories are statistically significant.  
- Trade size (`size_usd`) shows a stronger relationship with profitability than sentiment alone.  
- Sentiment influences profitability indirectly through behavioral changes rather than acting as a direct predictor.  
- Machine learning results indicate that predicting profitability is challenging due to market complexity and noise.  
- A small group of traders contributes disproportionately to overall profits, indicating uneven profit distribution.  

---

## 📊 Visualizations

The project includes multiple visual analyses:
- Sentiment distribution charts  
- Profitability comparison across sentiment phases  
- Win rate analysis  
- Risk analysis  
- Correlation heatmap  
- Daily profitability trend analysis  
- Top trader performance visualization  

---

## 📦 Final Submission Note

Along with this project, I have also submitted:

- A PDF report(Final Key Insights and Findings .pdf) containing key insights and conclusions with visualizations and charts supporting the analysis  

These materials provide a complete understanding of the workflow, insights, and findings from the analysis.

---

## 🧠 Final Conclusion

While market sentiment plays an important role in shaping trader behavior, profitability is influenced by multiple factors including trade size, risk management, and execution quality.

The analysis shows that financial markets are highly complex, and sentiment alone is not sufficient to predict profitability. However, it remains a strong behavioral indicator that affects trading decisions indirectly.
