# Telco Churn Retention: Financially-Driven Strategy Analysis

## 📖 Project Overview

Customer churn is a critical issue for telecom companies, costing significant revenue in lost Customer Lifetime Value (CLV). While predicting *who* will churn is a common data science problem, this project focuses on the more profitable question: **Who is worth saving?**

This project compares two retention strategies:
1.  **Blind Strategy:** A standard model approach targeting customers based on churn probability thresholds.
2.  **Smart Strategy:** A financially-driven model that targets customers only when the cost to save them is lower than the expected loss of their churn.

By analyzing a dataset of customer attributes, churn probabilities, and financial metrics, we demonstrate that optimizing for **profitability** rather than just **accuracy** yields significantly higher returns.

## 📊 Dataset & Features

The analysis utilizes `telco_churn_analysis.csv`, which includes customer demographic data, service usage, financial estimates, and strategy outcomes.

**Key Columns:**
*   **Demographics & Usage:** `SeniorCitizen`, `tenure`, `MonthlyCharges`, `TotalCharges`, Service types (Internet, Phone, etc.).
*   **Risk Analysis:** `Prob_Churn` (Predicted probability of leaving).
*   **Financials:**
    *   `Potential_CLV`: Estimated Customer Lifetime Value.
    *   `Cost_of_Discount`: The cost incurred to offer a retention incentive.
    *   `Expected_Loss`: The calculated financial loss if the customer churns ($P(Churn) \times CLV$).
*   **Actions:** `Smart_Strategy_Action` vs. `Blind_Strategy_Action`.

## 🧠 Methodology

### 1. The Blind Strategy (Standard Model)
This approach relies solely on the probability of churn. If a customer's churn probability exceeds a specific threshold, a discount is offered.
*   **Logic:** `If Prob_Churn > Threshold -> Offer Discount`
*   **Limitation:** It ignores the financial value of the customer. A customer might be likely to churn, but if their CLV is low, offering them a discount might result in a net loss.

### 2. The Smart Strategy (Financial Model)
This approach incorporates economic constraints. It compares the `Expected_Loss` against the `Cost_of_Discount`.
*   **Logic:** `If Expected_Loss > Cost_of_Discount -> Offer Discount`
*   **Advantage:** It ensures that every dollar spent on retention has a positive Expected Value (EV), maximizing the efficiency of the marketing budget.

## 📈 Results

### Profitability Comparison
The financial impact of shifting from a Blind Strategy to a Smart Strategy is substantial. By targeting only the customers where the retention cost is justified by the potential loss, the company significantly increases its Net Profit.

![Comparison: Strategy Impact on Profit]([Strategy.png])

**Net Profit Breakdown:**
*   🟩 **Smart Strategy (Financial Model):** **$274,838**
*   ⬜ **Blind Strategy (Standard Model):** **$178,461**
*   📈 **Profit Increase:** **+$96,377** (~54% improvement)

### The Profitability Matrix
The scatter plot below visualizes the decision-making process for the Smart Strategy.
*   **Y-Axis (Expected Loss):** How much money we lose if the customer leaves.
*   **X-Axis (Cost to Save):** How much the discount costs us.
*   **Decision Boundary:** The diagonal dashed line represents the "Break-even Point".

![The Profitability Matrix: Which Customers Should We Save?]([Matrix.png])

**Interpretation:**
*   🟢 **Green Dots (Offer Discount):** High-value customers where the expected loss outweighs the retention cost. These are our top priority.
*   🔴 **Red Dots (Do Nothing):** Customers where the cost to retain is too high relative to their value, or their churn probability/value is too low to justify the spend.

## 💡 Key Takeaways

1.  **Probability is not Profit:** High churn probability does not always mean a customer should be saved.
2.  **Economic Thresholds:** Establishing a financial cutoff (`Expected_Loss` > `Cost_of_Discount`) is more effective than arbitrary probability cutoffs.
3.  **Resource Allocation:** The Smart Strategy allows the company to focus retention efforts on high-value segments, significantly boosting the bottom line.

## 📂 Files Included

*   `telco_churn_analysis.csv`: The dataset containing customer features and calculated financial metrics.
*   `Strategy.png`: Bar chart showing the Net Profit comparison.
*   `Matrix.png`: Scatter plot illustrating the Profitability Matrix.

## 🚀 Usage

To replicate this analysis or apply it to your own data:
1.  Calculate the `Potential_CLV` for your customer base.
2.  Predict churn probability (`Prob_Churn`) using a classification model (e.g., Logistic Regression, Random Forest).
3.  Calculate `Expected_Loss = Prob_Churn * Potential_CLV`.
4.  Determine your `Cost_of_Discount`.
5.  Apply the rule: **Offer Discount only if Expected_Loss > Cost_of_Discount**.

***

*Note: This analysis highlights the importance of aligning Data Science models with business financial objectives.*
