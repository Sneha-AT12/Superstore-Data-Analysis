<h1 align="center">🛒 Superstore Sales Analysis</h1>

<p align="center">
  <b>Where does the store make money, and where does it lose it?</b><br>
  A retail analysis using Python, SQL Server and an interactive Power BI dashboard.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Pandas-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SQL%20Server-Queries-CC2927" alt="SQL Server">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
</p>

<hr>

<h2>📑 Table of Contents</h2>

<ol>
  <li><a href="#overview">Overview</a><br></li>
  <li><a href="#questions">The Questions</a><br></li>
  <li><a href="#tools">Tools I Used</a><br></li>
  <li><a href="#data">About the Data</a><br></li>
  <li><a href="#dashboard">Power BI Dashboard</a><br></li>
  <li><a href="#analysis">Analysis and Insights</a><br></li>
  <li><a href="#sql">SQL Analysis</a><br></li>
  <li><a href="#recommendations">Business Recommendations</a><br></li>
  <li><a href="#run">How to Use This Project</a><br></li>
  <li><a href="#conclusion">Conclusion</a></li>
</ol>

<hr>

<h1 id="overview">🔎 Overview</h1>

<h3>Welcome to my Superstore Sales Analysis.</h3>

<p>
This project analyzes retail sales data to understand <b>sales performance, customer segments, regional trends, profitability and discounts</b>.
I cleaned the data with <b>Python and Pandas</b>, answered business questions with <b>SQL Server</b>,
and built an interactive <b>Power BI dashboard</b> that lets a reader filter by region, category and segment.
</p>

<br>

<h1 id="questions">❓ The Questions</h1>

<ol>
  <li><b>How much does the store sell and earn, and what is its profit margin?</b></li>
  <br>
  <li><b>Which regions, segments and categories perform best?</b></li>
  <br>
  <li><b>Which sub-categories lose money?</b></li>
  <br>
  <li><b>How do discounts affect profit?</b></li>
</ol>

<br>

<h1 id="tools">🛠️ Tools I Used</h1>

<table align="center">
  <thead>
    <tr><th align="left">Tool</th><th align="left">Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><b>🐍 Python (Pandas, NumPy)</b></td><td>Data cleaning, data type checks, duplicate removal and EDA</td></tr>
    <tr><td><b>🗄️ Microsoft SQL Server</b></td><td>Business queries: aggregation, filtering and joins</td></tr>
    <tr><td><b>📈 Power BI</b></td><td>Interactive dashboard with KPI cards, charts and slicers</td></tr>
    <tr><td><b>🔀 Git &amp; GitHub</b></td><td>Version control and sharing the project</td></tr>
  </tbody>
</table>

<br>

<h1 id="data">📦 About the Data</h1>

<p>
The cleaned dataset has <b>9,977 rows</b> and <b>13 columns</b>, with no missing values and no duplicate rows.
</p>

<details>
  <summary><b>👉 Click to see the columns</b></summary>
  <br>
  <table>
    <thead><tr><th align="left">Group</th><th align="left">Columns</th></tr></thead>
    <tbody>
      <tr><td><b>Customer and shipping</b></td><td>Ship Mode, Segment</td></tr>
      <tr><td><b>Location</b></td><td>Country, City, State, Postal Code, Region</td></tr>
      <tr><td><b>Product</b></td><td>Category, Sub-Category</td></tr>
      <tr><td><b>Measures</b></td><td>Sales, Quantity, Discount, Profit</td></tr>
    </tbody>
  </table>
</details>

<br>

<h1 id="dashboard">📈 Power BI Dashboard</h1>

<p>
The dashboard is one interactive page. Click any chart, or use the slicers, and all the other visuals update.
</p>

<p align="center">
  <img src="https://github.com/Sneha-AT12/Superstore-Data-Analysis/blob/main/Images/Screenshot%202026-12-22%20232546.png" width="900" alt="Superstore Power BI dashboard">
</p>
<p align="center"><i>Superstore sales dashboard in Power BI.</i></p>

<details>
  <summary><b>👉 Click to see what the dashboard includes</b></summary>
  <br>
  <ol>
    <li><b>KPI cards:</b> Total Revenue, Total Profit, Total Units Sold and Profit Margin</li>
    <li><b>Sales by Region:</b> column chart</li>
    <li><b>Sales by Category:</b> pie chart</li>
    <li><b>Profit by Region:</b> donut chart</li>
    <li><b>Discount vs Profit:</b> scatter chart</li>
    <li><b>Sales vs Profit by Category:</b> bubble chart sized by quantity</li>
    <li><b>Slicers:</b> Region, Category and Segment</li>
  </ol>
</details>

<br>

<h1 id="analysis">📊 Analysis and Insights</h1>

<h3>Overall performance</h3>

<table align="center">
  <thead>
    <tr><th align="left">Measure</th><th align="left">Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Total sales</td><td>$2.30M</td></tr>
    <tr><td>Total profit</td><td>$286K</td></tr>
    <tr><td>Profit margin</td><td>12.47%</td></tr>
    <tr><td>Units sold</td><td>37,820</td></tr>
  </tbody>
</table>

<h2>1️⃣ Regions</h2>

<p align="center">
  <img src="images/4_region_sales_margin.png" width="650" alt="Sales by region with profit margin">
</p>
<p align="center"><i>Sales by region, with profit margin.</i></p>

<ul>
  <li><b>West</b> leads in sales ($725K) and profit ($108K), with a 15% margin.</li>
  <li><b>Central</b> has the lowest margin, only <b>8%</b> ($40K profit on $501K of sales), even though it sells more than the South.</li>
</ul>

<h2>2️⃣ Categories and Segments</h2>

<ul>
  <li><b>Technology</b> earns the most profit ($145K, 17% margin), followed by <b>Office Supplies</b> ($122K, 17% margin).</li>
  <li><b>Furniture</b> sells $741K but earns only <b>$18K</b> profit, a margin of about 2.5%.</li>
  <li>The <b>Consumer</b> segment brings the most sales ($1.16M), while <b>Home Office</b> has the best margin (14%).</li>
</ul>

<h2>3️⃣ Loss-making Sub-Categories</h2>

<p align="center">
  <img src="images/2_profit_by_subcategory.png" width="700" alt="Profit by sub-category">
</p>
<p align="center"><i>Profit by sub-category (Python chart).</i></p>

<ul>
  <li><b>Tables</b> lose about <b>$17.7K</b>, <b>Bookcases</b> about $3.5K and <b>Supplies</b> about $1.2K.</li>
  <li><b>Copiers</b> ($56K), <b>Phones</b> ($45K) and <b>Accessories</b> ($42K) earn the most profit.</li>
</ul>

<h2>4️⃣ Discounts</h2>

<p align="center">
  <img src="images/3_discount_vs_profit.png" width="600" alt="Total profit by discount level">
</p>
<p align="center"><i>Total profit by discount level (Python chart).</i></p>

<ul>
  <li>Sales with <b>no discount</b> earn <b>$321K</b> profit, and discounts <b>up to 20%</b> still earn $101K.</li>
  <li>Discounts of <b>20% to 40%</b> lose about <b>$36K</b>, and discounts <b>above 40%</b> lose about <b>$100K</b>.</li>
  <li>Together, orders with a discount above 20% lose about <b>$135K</b>, which is close to half of the store's total profit.</li>
</ul>

<br>

<h1 id="sql">🗄️ SQL Analysis</h1>

<p>
The SQL queries are in <a href="superstore_analysis.sql"><code>superstore_analysis.sql</code></a> and were written for Microsoft SQL Server.
</p>

<details>
  <summary><b>👉 Click to see what the queries cover</b></summary>
  <br>
  <ol>
    <li>Creating the database and the table</li>
    <li>Counting total records and viewing sample rows</li>
    <li>Finding distinct regions and filtering by region</li>
    <li>Sales by region and by segment (<code>GROUP BY</code>)</li>
    <li>Loss-making sub-categories (<code>HAVING SUM(Profit) &lt; 0</code>)</li>
    <li>Products with a discount above 20%, sorted by sales</li>
    <li>Average, maximum and minimum sales</li>
    <li>Joining sales with a regional manager table (<code>JOIN</code>)</li>
  </ol>
</details>

<details>
  <summary><b>👉 Click to see an example query</b></summary>
  <br>

```sql
-- Loss-making sub-categories
SELECT
    Sub_Category,
    SUM(Profit) AS Total_Profit
FROM superstore1
GROUP BY Sub_Category
HAVING SUM(Profit) < 0;
```

</details>

<br>

<h1 id="recommendations">🎯 Business Recommendations</h1>

<ol>
  <li><b>Limit discounts above 20%.</b> They lose money, so set a maximum discount, or approve high discounts case by case.</li>
  <br>
  <li><b>Review Tables and Bookcases.</b> Check prices, costs and discounts for these furniture items.</li>
  <br>
  <li><b>Investigate the Central region.</b> Its 8% margin is much lower than the 14% to 15% of the East and West.</li>
  <br>
  <li><b>Grow Technology and Office Supplies.</b> They give the best margins (17%).</li>
</ol>

<br>

<h1 id="run">▶️ How to Use This Project</h1>

<ol>
  <li>Open <code>dash.pbix</code> in <b>Power BI Desktop</b> (free) and use the slicers and charts.</li>
  <br>
  <li>Read <code>superstore_cleaned.csv</code> with Pandas to repeat the analysis.</li>
  <br>
  <li>Open <code>superstore_analysis.sql</code> in SQL Server Management Studio and run one query at a time.</li>
</ol>

<p>
<b>Note:</b> GitHub cannot preview Power BI files. Click the file, then the download icon, and open it on your computer.
</p>

<h3>📁 Project Structure</h3>

```text
📦 Superstore-Data-Analysis
 ┣ 📂 images/                    # Dashboard screenshot and charts
 ┣ 📈 dash.pbix                  # Power BI dashboard
 ┣ 📄 superstore_cleaned.csv     # Cleaned dataset
 ┣ 📄 superstore_analysis.sql    # SQL Server queries
 ┗ 📄 README.md
```

<br>

<h1 id="conclusion">✅ Conclusion</h1>

<p>
The store sells well and earns a healthy 12.47% margin overall, but the profit is uneven.
Heavy discounts, a few furniture sub-categories and the Central region hold it back.
Controlling discounts and fixing these weak spots would raise profit without needing more sales.
</p>

<hr>

<p align="center">⭐ If you found this project useful, please consider giving it a star!</p>
