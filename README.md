# Hotel Revenue Optimization Project

##  Project Overview
This project focuses on **increasing revenue growth across all hotel operations** without sacrificing demand in any branch or customer segment. The core challenge was **unstructured pricing**, which led to lost profit and unnecessary customer churn. 

The project established a full **analytical infrastructure** using Fact and Dimension tables and executed a **10% scenario analysis**, providing the first quantifiable benchmark of customer demand sensitivity.  

**Recommendation:** Transition to a **segmented dynamic pricing strategy** to replace uniform rates with data-backed, customized adjustments for maximum revenue efficiency.

## Business Goal
- Increase revenue growth across all hotel operations.
- Maintain stable customer demand.
- Replace intuition-based pricing with data-driven, segmented pricing.

## 📊 Key Performance Indicators (KPI)
| KPI | Result | Interpretation |
| --- | --- | --- |
| Revenue Growth | +9.53% | Revenue can be grown aggressively. |
| Demand Stability | –0.19% drop in bookings | Demand remains stable despite higher prices. |
| Mandate: Segment Divergence | Extreme | Uniform rates are the primary obstacle to optimal profit. |

## Data Sources and Methodology

### Data Sources
Data was extracted from the hotel’s SQL Server database and processed in Python using a **data warehouse schema**.

#### Fact Tables
- **Sales:** Transaction amount, payment method, sales date  
- **Booking:** Booking type, room type, status (Confirmed, Cancelled, No-show)  
- **Feedback:** Ratings and comments linked to specific sales  

#### Dimension Tables
- **Customer:** Name, gender, age, income, guest type, location type  
- **Branches:** Branch name, region, manager  
- **Room Types:** Room category and standard pricing  
- **Promotions:** Discount % and descriptions  
- **Loyalty:** Tier (Gold, Silver, Platinum), accumulated points  

### Analytical Approach
- Merged fact and dimension tables into unified datasets  
- Feature engineering (lead time, rolling averages)  
- Customer segmentation analysis  
- Revenue trending (daily, monthly, quarterly, cumulative)  
- Price Elasticity of Demand (PED) estimation by segment  
- Simulation of 10% price increase  
- Validation of demand impact under capacity constraints
- 
## Phase 1: Foundation, Challenge & Initial Insights

### Addressing the Business Challenge
The company lacked structured pricing. Steps taken:  
- Created **database structure**  
- Loaded raw data and organized it into **Facts and Dimensions**  
- Enabled reliable measurement of customer behavior  

### Insights from Exploratory Data Analysis (EDA)
- **Primary Revenue Drivers:** Local Guests in Urban areas and Deluxe Rooms are most critical.  
- **Structural Gap:** Pricing decisions were previously based on intuition rather than data.
  
##  Phase 2: Quantification & Validation (Scenario Analysis)

Scenario analysis quantified **market behavior** and provided a benchmark for **customer price tolerance**.

### Top Segments by Revenue Gain
| Branch | Location | Room Type | Guest Type | Current Revenue (₦) | Forecast Revenue (₦) | Revenue Increase % | Occupancy Change % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B001 | Rural | Deluxe | Local | 571,869 | 656,548 | 14.81% | 4.37% |
| B003 | Rural | Deluxe | Local | 9,306,040 | 10,427,684 | 12.05% | 1.87% |
| B002 | Urban | Deluxe | Local | 7,311,021 | 8,186,705 | 11.98% | 1.80% |

**Insights:**  
- Extreme variance in **demand sensitivity** across segments  
- Segmented pricing strategy is necessary to maximize revenue
- 
## Phase 3: Final Recommendation

### Strategic Action Plan

#### Pricing Actions by Segment
1. **Aggressively Increase Prices (Inelastic/Veblen):** Segments with high revenue gain and low occupancy change.  
2. **Moderately Increase Prices (Standard Inelastic):** Revenue gain outweighs small occupancy loss.  
3. **Maintain or Offer Incentives (Elastic/Sensitive):** Protect segments with high sensitivity; use promotions or loyalty discounts.

#### Channel & Lead-Time Pricing
- **Walk-in:** Maintain premium rates (highest reliability)  
- **Online/Short Lead Time (0–3 days):** Implement stricter, non-refundable cancellation policies  

##  Projected Business Impact
| Impact Area | Expected Outcome |
| --- | --- |
| Revenue | Significant increase from segment-optimized pricing |
| Occupancy | Maintained or improved by shifting demand to profitable price points |
| Operational Stability | Reduced revenue variance across quarters through peak/off-peak pricing |

## Technologies Used
- **Python** (pandas, numpy, matplotlib, seaborn)  
- **SQL Server** for data extraction  
- **Scenario Analysis & Price Elasticity Estimation**  
- **Data Warehouse Architecture** with Fact and Dimension tables  

## Conclusion
The uniform pricing strategy is the **primary obstacle** to maximizing profitability. Adopting a **segmented dynamic pricing approach** is the only viable method to achieve the business goal of increased revenue while sustaining demand.
