<H1>Customer Shopping Behavior Analysis — Data Analytics Project</H1>

<h2>📝 Overview</h2>

This project explores customer shopping behavior using a real-world transactional dataset.
It covers the complete data analytics lifecycle — from loading and cleaning data in Python, performing Exploratory Data Analysis (EDA), running SQL queries in a relational database, visualizing insights in Power BI, and presenting business findings through a report and presentation.

The goal of this project is to identify spending patterns, customer segments, product performance, and behavior trends that support data-driven business decisions.

<h2>📂 Dataset</h2>

Rows: ~3900

Columns: 18

<h2>Contains:</h2>

Customer demographics (Age, Gender, Location, Subscription Status)

Purchase details (Item, Category, Amount, Season, Size, Color)

Behavior indicators (Discount, Promo Code, Frequency, Review Rating, Shipping Type)

Missing Values: Present in the Review Rating column and handled during cleaning.

Note: Dataset is included (or provide instructions if unavailable).

<h2>🛠 Tools & Technologies</h2>
Task	Tools Used
Data Loading, Cleaning, EDA	Python, Pandas, NumPy, Matplotlib/Seaborn
Database Analysis	PostgreSQL / MySQL / SQL Server
Data Visualization	Power BI
Presentation	Gamma App
Documentation	Markdown
<h2>🔍 Project Steps</h2>
1. Data Loading (Python)

Imported the dataset using pandas

Previewed data structure with info() and describe()

2. Data Cleaning

Identified missing values

Imputed missing ratings using median by category

Standardized column names

Performed type corrections & consistency checks

Created engineered features (age groups, purchase frequency)

3. Exploratory Data Analysis (EDA)

Distribution of customer demographics

Purchase amount trends

Product category performance

Discount and shipping behavior insights

Rating and satisfaction patterns

4. SQL Analysis (PostgreSQL/MySQL/SQL Server)

Executed business-focused SQL queries to analyze:

Revenue by gender

High-spending discount users

Top-rated products

Shipping type comparison

Subscribers vs non-subscribers

Customer segmentation (New/Returning/Loyal)

Discount-dependent products

Top products per category

Repeat buyer behavior

Revenue by age group

5. Power BI Dashboard

Created an interactive dashboard showing:

Revenue breakdowns

Customer segments

Product performance

Behavior patterns (discount, shipping, frequency)

Key KPIs & trends

6. Report & Presentation

Summarized insights in a written analytical report

Designed a presentation using Gamma to communicate results and recommendations

<h2>📈 Key Results & Insights</h2>

Identified the most profitable customer demographics

Found strong correlation between discounts and product performance

Highlighted top-rated and high-frequency purchase products

Revealed differences in spending behavior between subscribers vs non-subscribers

Provided business recommendations related to loyalty programs, marketing targeting, and discount optimization
