**EXECUTIVE SUMMARY**  
This project presents a comprehensive analysis of GameZone’s sales performance across three key timeframes — Pre-COVID (2019–Feb 2020), COVID Period (Mar 2020–Dec 2021), and Post-COVID (Jan 2022–Dec 2023). 
The study focuses on understanding how customer behavior, order volume, and product preferences evolved during and after the pandemic. 
The analysis reveals that GameZone experienced a major sales boom during the COVID period, followed by a market correction post-COVID, as customer demand normalized.

**OBJECTIVE**  
The objective of this analysis is to:
1.	Examine sales trends over time (2019–2023).
2.	Compare key performance metrics — total sales, orders, customers, and average order value (AOV) — across the three periods.
3.	Identify top-performing products and regions during each period.
4.	Understand how COVID-19 influenced online purchasing behavior in the gaming industry.
5.	Provide data-driven recommendations for strategic business decisions.

**DATASET & METHODOLOGY**  
**Dataset Overview**  
The dataset consists of 25,117 records across two sheets in an Excel file:

**TABLE NAME: ORDERS**
|Coumn|Description|
|------|-------|
|USER_ID| Unique identifier for each customer|
|ORDER_ID	| Unique identifier for each order|
| PURCHASE_DATE	| Date when purchase was made|
|	PURCHASE_MONTH	| Month of purchase|
| SHIP_DATE	| Order shipment date |
|	PURCHASE_TO_SHIP_DATE	| Time taken to ship |
|	PRODUCT_NAME	| Name of purchased product |
|	PRODUCT_ID	| Unique product identifier |
|	USD_PRICE	| Order amount in USD |
|	PURCHASE_PLATFORM	| Platform used for purchase  |
|	MARKETING_CHANNEL	| Marketing source |
|	ACCOUNT_CREATION_METHOD	| How the customer created the account |
|	COUNTRY_CODE	| ISO code representing customer country |

**TABLE NAME: REGION**

|Coumn|Description|
|------|-------|
| COUNTRY_CODE	| Country ISO code |
| REGION	| Region category (NA, EMEA, APAC, LATAM, etc.) |

**DATA CLEANING**  
Before analysis, the dataset underwent a thorough data cleaning process to ensure accuracy, consistency, and readiness for visualization. The following issues were identified and addressed:  

**TABLE NAME: ORDERS**  
| Column | Issue Description | Affected Rows | Magnitude | Solved | Resolution |
|--------|--------|--------|-------|--------|--------|
| PURCHASE_DATE | Blank purchase dates found | 5 | 0.02% | N | Left unchanged, as missing dates could not be inferred reliably |
| PRODUCT_NAME | Inconsistent product naming (e.g., “27in 4K gaming monitor” instead of “27inches 4K gaming monitor”) | 5,023 | 19.88% | Y | Standardized inconsistent product names to maintain uniformity |
| USD_PRICE | Missing price values | 5 | 0.02% | N | Left as is, due to insufficient information to estimate | 
| MARKETING_CHANNEL | Missing marketing channel information | 83 | 0.33% | Y | Reclassified as “Unknown” |
| ACCOUNT_CREATION_METHOD | Missing account creation method (same records as missing marketing channels) | 83 | 0.33% | Y | Reclassified as “Unknown” |
| COUNTRY_CODE | Missing country codes | 38 | 0.15% | N | Left unchanged, as values could not be inferred |
| ORDER_ID | Duplicate order IDs detected | 147 | 0.58% | Y | Duplicates removed after stakeholder review |
| PURCHASE_DATE / SHIP_DATE | Shipping date recorded earlier than purchase date | 1,997 | 7.90% | N | Flagged for potential review in shipping time analysis |


**TABLE NAME: REGION**  
| Column | Issue Description | Affected Rows | Magnitude | Solved | Resolution |
|--------|--------|--------|-------|--------|--------|
| REGION | Inconsistent, blank, or nonsensical region values | 9 | 0.04% | Y | Corrected and filled with appropriate region data |

  After cleaning, the dataset was standardized for consistency in product naming, categorical fields, and regional mapping. Missing values that could not be logically inferred were left as-is, and all duplicates were removed to ensure integrity and reliability for further analysis.  

**DATA TRANSFORMATION**  
- Segmented the data into three time periods: Pre-COVID (Before Mar 2020), COVID Period (Mar 2020–Dec 2021), and Post-COVID (Jan 2022–Dec 2023).
- Calculated the following KPIs:
    - Total Sales: SUM(USD_PRICE)
    - Number of Orders: COUNT(ORDER_ID)
    - Number of Customers: COUNT(DISTINCT USER_ID)
    - Average Order Value (AOV): Total Sales / # of Orders
- Built interactive dashboards highlighting:
    - Monthly sales trends
    - Sales by product and region
    - KPI summaries for each COVID period

**Comparative Analysis**
- Conducted cross-period comparisons to identify trends in sales performance, product demand, and regional shifts influenced by the pandemic.

**KEY INSIGHTS**  

**1. Pre-COVID (Before March 2020)**
- Total Sales: $1.82M
- Orders: 7,584
- Customers: 6,962
- AOV: $240
  
**Insights:**
- Stable but modest growth; sales relatively consistent month-to-month.
- Top Products: 27-inch 4K Monitor, Nintendo Switch, PS5 Bundle.
- Top Region: North America (dominant market).
- The gaming market was steady, with most customers making occasional hardware purchases.
- Customer base was primarily one-time buyers preparing for digital entertainment setups.

**2. COVID Period (March 2020 – Dec 2021)**
- Total Sales: $4.5M
- Orders: 14,930
- Customers: 13,182
- AOV: $301
  
**Insights:**  
- Sales more than doubled compared to pre-COVID — clear surge due to stay-at-home restrictions.
- December 2020 peak: strongest month, likely due to holiday season and increased gaming adoption.
- Top Products:
    - 27-inch 4K Monitor (highest seller)
    - PS5 Bundle
    - Nintendo Switch
- Top Region: North America again leads, followed by EMEA.
- Customer base doubled, reflecting increased online engagement and first-time buyers.

**3. Post-COVID (Jan 2022 – Dec 2023)**  
- Total Sales: $937K
- Orders: 2,603
- Customers: 2,453
- AOV: $360
- 
**Insights:**  
- Sharp sales decline (–79%) from the COVID peak as global conditions normalized.
- Fewer orders and customers, but AOV increased, indicating higher-value purchases from loyal customers.
- Top Products:
    - 27-inch 4K Monitor (still the leader)
    - Acer Nitro V Gaming Laptop — strong post-pandemic growth.
- Top Region: EMEA overtook NA, showing regional diversification and potential in Europe.
- Sales stabilized but did not return to pre-pandemic highs.
  
**Marketing Channel Performance**  
- Direct channel dominates (74%), reflecting strong brand recognition and repeat purchases from loyal users.
- Email marketing (12%) is a cost-effective contributor — demonstrating good engagement with the existing customer base.
- Affiliate and social media channels are underperforming, representing potential areas for growth and experimentation.
- “Unknown” category (3.6%) may hide untracked campaigns; better attribution tracking could refine marketing spend analysis.

**RECOMMENDATIONS**  

**Customer Retention & Growth**  
- Despite only 19% returning customers, focus on building long-term loyalty:
    - Introduce reward programs, early access to game launches, or exclusive bundles for repeat buyers.
    - Use email marketing, which already shows strong ROI, to nurture relationships and improve retention.
      
**Regional Diversification**  
- Expand strategic marketing in EMEA and APAC, where post-COVID demand remains stable.
- Optimize logistics and pricing in these regions to maintain competitive advantage.

**Marketing Optimization**  
- Reinvest in affiliate and social media marketing to balance customer acquisition channels.
- Implement UTM tracking or advanced attribution models to reduce the “Unknown” category.
- Run cross-channel campaigns that blend social media discovery with direct checkout conversion.

**Product Strategy**  
- Promote high-margin products like monitors and gaming laptops.
- Introduce bundle offers (e.g., laptop + accessories) to boost AOV and upsell existing customers.

**Data & Analytics**
- Track returning vs. new customer behavior monthly to monitor loyalty trends.
- Automate customer segmentation for personalized marketing actions.

**CONCLUSION**  
The GameZone Sales Analysis highlights the transformational impact of COVID-19 on consumer behavior in the gaming market.
- The pandemic period saw record-breaking sales driven by digital entertainment demand.
- Post-COVID, sales normalized but higher AOV indicates that serious gamers continue investing in quality gear.
- By leveraging post-pandemic regional growth (especially in EMEA) and enhancing customer loyalty programs, GameZone can sustain profitability in a more competitive environment.

Overall, this analysis demonstrates the value of data visualization and segmentation for uncovering meaningful business trends across dynamic global events.

