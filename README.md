# 📊 Marketing Campaign Analysis: Impact of Strategies on Sales Revenue

## 📌 Project Overview

This comprehensive analysis examines the effectiveness of different marketing strategies and sales contacts on revenue generation across various client types. The primary goals were to identify which marketing approaches yield the highest return on investment (ROI) and to determine whether different strategies perform better for specific client segments.

---

## 🎯 Key Business Questions

- What is the impact of each marketing strategy and sales visit on sales revenue?
- Is the same strategy effective across different client types?

---

## 📁 Dataset Structure

The dataset contains **2,976 observations** with **17 variables**, capturing client interactions, marketing campaigns, and sales performance over time.

### Key Variables

**Client Information**

- Client ID
- Client Type (Large / Medium / Small / Private Facility)
- Customer Count
- Monthly Target

**Sales Metrics**

- Amount Collected
- Units Sold

**Marketing Campaigns**

- Email Campaign
- Flyer Campaign
- Phone Campaign

**Sales Contacts**

- Five different sales representatives

**Market Context**

- Number of Competitors (High / Low)
- Zip Code
- Calendar Date

---

## 🔍 Analysis Methodology

### Step 1: Data Preparation & Quality Check

- Loaded and inspected `Campaign-Data.csv`
- No missing values found across all 2,976 records
- Created time-based features (Calendar Month and Year)
- Converted date formats and standardized column names

### Step 2: Exploratory Data Analysis

**Client Distribution**

- Large Facilities: 46%
- Small Facilities: 28%
- Medium Facilities: 17%
- Private Facilities: 9%

**Competition Distribution**

- 83% of observations fall under _Low Competition_ across all client types

**Key Finding**

- Higher competition correlates with higher average sales
  - High Competition: **$29.7M**
  - Low Competition: **$14.4M**

---

### Step 3: Correlation Analysis

- Units Sold ↔ Amount Collected: **0.9975** (near-perfect correlation)
- Sales Contact 2: **0.55** (strongest sales correlation)
- Campaign Flyer: **0.44** (most effective marketing channel)
- Campaign Phone: **0.03** (minimal impact)

---

### Step 4: Client-Segmented Analysis

#### Overall Impact Ranking (Correlation with Sales)

1. Sales Contact 2 (0.55)
2. Campaign Flyer (0.44)
3. Sales Contact 3 (0.36)
4. Sales Contact 1 (0.28)
5. Campaign Email (0.25)

#### Client-Specific Insights

- **Small Facilities**: Sales Contact 2 most effective (0.22)
- **Private Facilities**: Sales Contact 2 dominates (0.57)
- **Medium Facilities**: Campaign Flyer (0.45), Sales Contact 2 (0.51)
- **Large Facilities**: Multiple effective contacts, led by Sales Contact 2 (0.42)

---

### Step 5: Regression Analysis

#### Overall Model Results

- **R-squared**: 0.480
  - 48% of sales variance explained by marketing strategies
- **Significant Positive Impacts**:
  - Campaign Flyer
  - Sales Contacts 1–4
- **No Significant Impact**:
  - Campaign Email
  - Campaign Phone
  - Sales Contact 5

#### Client-Specific Regression Findings

- **Private Facilities**: Only Sales Contact 2 is significant
- **Large Facilities**: Multiple high-ROI channels
- **Small Facilities**: Limited impact; only Sales Contact 2 effective
- **Medium Facilities**: Strongest overall response to marketing efforts

---

## 📈 Key Findings & Recommendations

### Strategic Insights

- Marketing is **not one-size-fits-all**
- Flyer campaigns consistently deliver strong ROI
- Sales Contact 2 is universally effective
- Phone campaigns show minimal to negative impact

---

### 💰 Return on Investment (ROI) Analysis

| Client Type      | Most Effective Strategy | ROI ($) |
| ---------------- | ----------------------- | ------- |
| Large Facility   | Sales Contact 1         | 11.7    |
| Large Facility   | Sales Contact 4         | 10.6    |
| Private Facility | Sales Contact 2         | 6.6     |
| Medium Facility  | Campaign Flyer          | 4.1     |
| Large Facility   | Sales Contact 2         | 4.0     |
| Medium Facility  | Sales Contact 2         | 3.6     |
| Medium Facility  | Sales Contact 1         | 3.1     |
| Medium Facility  | Sales Contact 3         | 2.1     |
| Large Facility   | Campaign Flyer          | 2.7     |
| Large Facility   | Sales Contact 3         | 2.0     |
| Small Facility   | Sales Contact 2         | 0.8     |

---

### ⚠️ Warning Signs

- **Phone Campaigns for Large Facilities**: Negative ROI (-$3.5 per dollar spent)
- **Small Facilities**: Generally low responsiveness to marketing efforts

---

## 🎯 Actionable Recommendations

### 1. Resource Allocation Strategy

- Prioritize Sales Contact 2 across all client segments
- Increase Flyer Campaign budgets, especially for Medium Facilities
- Reduce or eliminate Phone Campaigns, particularly for Large Facilities

### 2. Client-Specific Approaches

- **Large Facilities**: Sales Contacts 1–4 supported by Flyer campaigns
- **Medium Facilities**: Heavy investment in Flyers and Sales Contacts 1–3
- **Private Facilities**: Focus exclusively on Sales Contact 2
- **Small Facilities**: Minimal marketing spend; target Sales Contact 2 only

### 3. Cost Optimization

- Discontinue Campaign Phone strategies
- Reevaluate Campaign Email effectiveness
- Consider reducing Sales Contact 5 allocations

---

## 🧪 Technical Notes

- **Tools**: Python, Pandas, NumPy, StatsModels, Seaborn
- **Methods**: Correlation analysis, OLS regression, cross-tabulation
- **Data Quality**: No missing values
- **Model Performance**: Strong explanatory power (R² up to 0.48)

---

## 🔮 Future Considerations

- Seasonal trends using time-series analysis
- Interaction effects between marketing channels
- Customer Lifetime Value (CLV) modeling
- Detailed cost-benefit analysis for precise ROI estimates
