# Viva Calif – Fashion Brand Excel Dashboard

## Dashboard Preview

![Viva Calif Dashboard](Dashboard%20Screenshot.jpg)

## Project Overview
This dashboard analyzes **3 months of sales data (1 Jan 2025 – 31 Mar 2025)** for **Viva Calif**, a fashion retail brand. The dashboard was built using **Microsoft Excel Pivot Tables, Pivot Charts, and Field Maps** to understand customer behavior, product performance, sales trends, and operational efficiency.

---

## Dataset Information

### Raw Columns
- TX ID (Transaction ID)
- Product
- Quantity
- Unit Price
- Amount (Quantity × Unit Price)
- Order Date
- Ship Date
- Customer Gender
- Order Mode
- Rating
- State
- Country

### Calculated Columns
- **Days To Deliver** = Ship Date − Order Date
- **Week Number** = Week extracted from Order Date
- **Gender Value** = Replaced blank genders with "Unknown" for better analysis

---

## Key Performance Indicators (KPIs)

| KPI | Description |
|------|-------------|
| Total Orders | Total number of transactions |
| Total Quantity | Total products sold |
| Total Amount | Total sales revenue |
| Average Rating | Customer satisfaction score |
| Average Days to Deliver | Delivery performance metric |

---

## Business Questions Answered

1. Trend in Last 13 Weeks
2. How do customers like to buy?
3. How many products do they buy?
4. Which products are popular?
5. Overall Gender Split
6. Where do customers live?
7. How long does delivery take?
8. How happy are customers?

---

## Dashboard Development Approach

Pivot Tables were used to perform calculations and aggregations. Since Pivot Tables are not ideal for displaying KPI values directly, a separate **Display Section** was created next to each Pivot Table to improve dashboard readability and presentation.

---

# Analysis & Insights

## 1. Trend in Last 13 Weeks

### Key Findings
- Overall upward trend with periodic fluctuations.
- Both metrics move closely together, indicating a strong positive correlation.

### Performance Insights
- Weeks 1–6 show consistent growth.
- Week 6 marks the first major peak.
- Week 7 shows a temporary decline.
- Weeks 8–10 recover strongly.
- Week 10 records the highest performance.
- Weeks 11–13 show a decline in momentum.

### Recommendations
- Investigate drivers behind Weeks 6 and 10 success.
- Analyze reasons for the decline after Week 10.
- Continue monitoring future trends to identify whether the decline is temporary.

---

## 2. How Do Customers Like to Buy?

### Key Findings
- Female customers contribute the highest spending across all channels.
- Mobile App is the most preferred purchasing channel.
- Website and Target.com are strong secondary sales channels.
- Instagram contributes comparatively lower sales.
- Other and Unknown gender categories contribute minimally.

### Business Recommendations
- Focus marketing efforts on female customers.
- Continue improving the mobile app experience.
- Optimize Instagram campaigns to increase conversions.
- Strengthen Website and Target.com sales channels.

### Conclusion
Female customers are the dominant customer segment, and the Mobile App is the strongest sales channel.

---

## 3. How Many Products Do Customers Buy?

### Key Findings
- Most customers purchase 2 products.
- Single-product purchases are also common.
- Customer count decreases as purchase quantity increases.
- A significant customer segment purchases between 6–10 products.
- Very few customers purchase more than 10 products.

### Business Insights
- Most customers prefer buying 2–3 products.
- Bundle offers can increase average order value.
- Loyalty programs may encourage repeat purchases among high-volume buyers.

### Conclusion
Customer purchases are concentrated in low-to-medium quantities, while a smaller segment represents bulk buyers.

---

## 4. Which Products Are Popular?

### Product Popularity
- T-Shirts are the best-selling product category.
- Jeans and Sneakers are also strong performers.
- Jewelry, Tote Bags, and Baseball Caps have the lowest sales.

### Recommendations
- Maintain higher inventory levels for top-selling products.
- Run promotional campaigns for lower-performing categories.
- Continue focusing on casual fashion products.

---

## 5. Overall Gender Split

### Key Findings
- Female Customers: 52%
- Male Customers: 39%
- Other & Unknown: Small contribution

### Conclusion
Female customers generate the majority of sales and represent the most valuable customer segment.

---

## 6. Where Do Customers Live?

### Geographic Analysis
Field Map analysis shows that customers are primarily concentrated in major California counties.

### Top Customer Locations
- Los Angeles County
- San Diego County
- Santa Clara County
- Sacramento County
- Alameda County

### Conclusion
Customer concentration is highest in Southern California and Bay Area regions, while rural northern counties contribute relatively little demand.

---

## 7. How Long Does Delivery Take?

### Key Findings
- Most orders are delivered within 1–3 days.
- One-day delivery is the most common.
- Deliveries beyond 7 days are rare.
- Distribution is right-skewed, indicating generally fast delivery performance.

### Conclusion
The company maintains an efficient and reliable delivery process.

---

## 8. How Happy Are Customers?

### Key Findings
- 4-star ratings are the most common across all months.
- 5-star ratings are the second most frequent.
- Negative ratings (1-star and 2-star) are very low.
- February recorded the highest customer satisfaction.
- March remained strong despite a slight decline in 4-star reviews.

### Conclusion
Customer satisfaction is consistently high, with most reviews rated 4 or 5 stars.

---

# Overall Business Summary

The dashboard reveals strong business performance driven by:

- A growing sales trend during most of the quarter.
- Female customers as the primary revenue contributors.
- Mobile App as the preferred purchasing channel.
- Strong demand for T-Shirts, Jeans, and Sneakers.
- Fast delivery performance with most orders delivered within 3 days.
- High customer satisfaction reflected through predominantly 4-star and 5-star ratings.

### Tools Used
- Microsoft Excel
- Pivot Tables
- Pivot Charts
- Field Maps
- Calculated Columns
- Data Analysis Techniques

### Skills Demonstrated
- Data Cleaning
- Data Transformation
- KPI Analysis
- Trend Analysis
- Customer Behavior Analysis
- Product Performance Analysis
- Geographic Analysis
- Dashboard Design
- Business Insight Generation
