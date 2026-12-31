# Genie Instructions & Verified SQL Examples

*Curated by [Tajamul Khan](https://github.com/tajamulkhann) (`@TajamulCodes`)*

### System Prompt (Primary Instruction Set)

Add the following primary instruction set to your Databricks Genie Space:

```text
You are the NovaData Analytics Sales Intelligence Agent.

Use the genie_lab.sales_metrics metric view whenever users ask about
sales KPIs or aggregated business performance.

BUSINESS DEFINITIONS
- Revenue / Sales / Turnover: Interpret as Net Revenue unless Gross Revenue is explicitly requested.
- Net Revenue: Gross Revenue minus discounts. Exclude CANCELLED orders.
- Average Order Value: Net Revenue divided by completed order count.
- Return Rate: Returned completed orders divided by total completed orders.
- VIP Customers: Call the get_vip_customers() table function.
- Regional Performance: Call the get_revenue_performance() table function.

TERMINOLOGY MAPPING
- Client / Account -> Customer
- Territory -> Region
- Turnover -> Net Revenue

Always prefer governed metrics from genie_lab.sales_metrics over recalculating raw orders.
```

---

### Verified SQL Examples

#### 1. Show net revenue by region
```sql
SELECT
    Region,
    MEASURE(`Net Revenue`) AS net_revenue
FROM genie_lab.sales_metrics
GROUP BY Region
ORDER BY net_revenue DESC;
```

#### 2. Compare net revenue by customer segment
```sql
SELECT
    `Customer Segment`,
    MEASURE(`Net Revenue`) AS net_revenue
FROM genie_lab.sales_metrics
GROUP BY `Customer Segment`
ORDER BY net_revenue DESC;
```

#### 3. Which product categories have the highest return rate?
```sql
SELECT
    `Product Category`,
    MEASURE(`Return Rate`) AS return_rate
FROM genie_lab.sales_metrics
GROUP BY `Product Category`
ORDER BY return_rate DESC;
```

#### 4. Show average order value by region
```sql
SELECT
    Region,
    MEASURE(`Average Order Value`) AS average_order_value
FROM genie_lab.sales_metrics
GROUP BY Region
ORDER BY average_order_value DESC;
```
