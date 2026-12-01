# Customer Shopping Behavior Analysis

**Python · MySQL · Power BI**

An end-to-end analytics project on 3,900 retail purchases. It cleans the raw data in Python, answers 15 business questions in MySQL, and presents the results in an interactive Power BI dashboard and a presentation.

**Author:** Shivam Vilas Raut

![Dashboard](dashboard/Customer_Behaviour_Analysis_Dashboard.png)

---

## Business problem

A retail company sells clothing, accessories, footwear and outerwear. Management wants to know which factors (discounts, reviews, subscriptions, shipping) actually drive spending and repeat purchases, so it can plan sales and marketing with evidence instead of assumptions.

The full brief is in [`docs/Business_Problem_Statement.pdf`](docs/Business_Problem_Statement.pdf).

## Key findings

| Area | Finding |
|---|---|
| Revenue | Total revenue is **$233,081**. Male customers bring **67.7%** ($157,890 vs $75,191 for female). |
| Discounts | Discounts raise average spend **only in Footwear** (+$2.72). Spend is lower with a discount in Clothing (-$0.47), Accessories (-$2.40) and Outerwear (-$3.34). |
| Subscriptions | Only **27%** of customers subscribe, and they spend about the same as non-subscribers ($59.49 vs $59.87). |
| Loyalty | **79.9%** of customers are Loyal (more than 10 previous purchases), but **554** of them gave a rating below 3. These at-risk customers are split Clothing 264, Accessories 156, Footwear 86 and Outerwear 48. |
| Shipping | Express averages $60.48 and Standard $58.46. |
| Products | Clothing is the top category in every season. Outerwear in Summer is the weakest combination ($4,278). Gloves is the highest-rated product (3.86). |
| Quality | Blouse, Shirt, Dress, Pants and Scarf have high revenue but ratings at or below the 3.75 average. |

## Project workflow

1. **Python (data preparation):** Fill the 37 missing ratings with the category mean, rename columns to snake_case, add `age_group` and `purchase_frequency_days`, and drop the redundant `promo_code_used` column. Save the result as `customer_cleaned.csv` (3,900 rows, 19 columns, no missing values) and load it into MySQL.
2. **MySQL (analysis):** Answer 15 business questions using aggregate queries, CTEs and window functions.
3. **Power BI (visualization):** Build a one-page interactive dashboard with slicers for subscription status, gender, category and shipping type.
4. **Presentation:** Summarize the insights and recommendations in a 10-slide deck.

## SQL questions

The queries are in [`sql/customer_shopping_analysis.sql`](sql/customer_shopping_analysis.sql).

| Topic | Questions |
|---|---|
| Revenue and customers | Q1 revenue by gender · Q5 subscribers vs non-subscribers · Q10 revenue by age group · Q14 top 5 states |
| Discounts and pricing | Q2 discount users who still spend above average · Q6 most discount-dependent products · Q11 discount effect per category |
| Loyalty and retention | Q7 New / Returning / Loyal segments · Q9 repeat buyers who subscribe · Q15 at-risk loyal customers |
| Products and seasons | Q3 top-rated products · Q8 top 3 products per category · Q12 high-sales, low-rating products · Q13 category and season revenue |
| Shipping | Q4 Standard vs Express average spend |

## Repository structure

```
.
├── README.md
├── data/
│   ├── customer_shopping_behavior.csv     # raw dataset (3,900 rows, 18 columns)
│   └── customer_cleaned.csv               # cleaned dataset (3,900 rows, 19 columns)
├── notebooks/
│   └── Customer_Shopping_Behavior_Analysis_Final.ipynb
├── sql/
│   └── customer_shopping_analysis.sql
├── dashboard/
│   ├── Customer_Behaviour_Analysis_Dashboard.pbix
│   └── Customer_Behaviour_Analysis_Dashboard.png
└── docs/
    ├── Business_Problem_Statement.pdf
    ├── Customer-Shopping-Behavior-Analysis-Final.pptx
    └── Customer-Shopping-Behavior-Analysis-Final.pdf
```

## How to run

1. **Clean the data.** Open the notebook in Jupyter or Google Colab and upload `customer_shopping_behavior.csv`. Run all cells to produce `customer_cleaned.csv`.
2. **Load into MySQL.** The last section of the notebook writes the cleaned table to a MySQL database named `customer_behavior`. Replace `your_password` with your own MySQL password before running it.
3. **Run the queries.** Open `sql/customer_shopping_analysis.sql` in MySQL Workbench and run it. It starts with `USE customer_behavior;`. MySQL 8.0 or later is needed for the CTEs and window functions.
4. **Open the dashboard.** Open the `.pbix` file in Power BI Desktop. If it asks for the data source, point it to `customer_cleaned.csv` or to the MySQL table.

**Tools:** Python (pandas, SQLAlchemy, PyMySQL), MySQL 8.0, Power BI Desktop.

## Definitions and notes

- **Loyal / Returning / New:** Loyal means more than 10 previous purchases, Returning means 2 to 10, and New means 1.
- **At-risk loyal customer:** a Loyal customer with a review rating below 3.
- **Repeat buyer (SQL Q9 and the presentation):** more than 5 previous purchases.
- **Age groups:** the SQL queries and the presentation use fixed ranges (18–24, 25–39, 40–54, 55+). The Power BI dashboard uses four equal-sized groups (Young Adult, Adult, Middle-aged, Senior), so the percentages differ between them.
- **Discount and subscription results** are observed differences in this dataset, not proof of cause.

## Credits

The dataset and the overall project idea are based on the open tutorial project by **Amlan Mohanty**: [customer-trends-data-analysis-SQL-Python-PowerBI](https://github.com/amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI). That project has 10 questions in PostgreSQL.

**My own work:**
- 5 additional SQL questions (15 in total) in MySQL
- A MySQL database
- A different dashboard design
- A discount-effect chart
- An at-risk loyal customers analysis
- The business problem statement, presentation and written findings
