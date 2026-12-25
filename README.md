<h1 align="center">🛒 Superstore Sales Dashboard (Power BI)</h1>

<p align="center">
  <b>Where does the store make money, and where does it lose it?</b><br>
  An interactive Power BI dashboard for revenue, profit, discounts and regional performance.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-Measures-4C72B0" alt="DAX">
  <img src="https://img.shields.io/badge/Slicers-Interactive-217346" alt="Slicers">
</p>

<hr>

<h2>📑 Table of Contents</h2>

<ol>
  <li><a href="#overview">Overview</a><br></li>
  <li><a href="#questions">The Questions</a><br></li>
  <li><a href="#tools">Tools &amp; Features Used</a><br></li>
  <li><a href="#data">About the Data</a><br></li>
  <li><a href="#dashboard">The Dashboard</a><br></li>
  <li><a href="#insights">Key Insights</a><br></li>
  <li><a href="#recommendations">Business Recommendations</a><br></li>
  <li><a href="#run">How to Use This Project</a><br></li>
  <li><a href="#conclusion">Conclusion</a></li>
</ol>

<hr>

<h1 id="overview">🔎 Overview</h1>

<h3>Welcome to my Superstore Sales Dashboard.</h3>

<p>
This project turns retail sales data into a one-page, interactive <b>Power BI dashboard</b>.
It shows <b>revenue, units sold, net profit and profit margin</b> at a glance, and lets a reader explore performance by
<b>region, category and customer segment</b> with slicers. It also shows how <b>discounts affect profit</b>.
</p>

<br>

<h1 id="questions">❓ The Questions</h1>

<ol>
  <li><b>How much does the store sell and earn, and what is its profit margin?</b></li>
  <br>
  <li><b>Which regions bring the most revenue and profit?</b></li>
  <br>
  <li><b>Which category brings the most sales?</b></li>
  <br>
  <li><b>How do discounts affect profit?</b></li>
  <br>
  <li><b>How do sales and profit compare across categories?</b></li>
</ol>

<br>

<h1 id="tools">🛠️ Tools &amp; Features Used</h1>

<table align="center">
  <thead>
    <tr><th align="left">Tool / Feature</th><th align="left">Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><b>📈 Power BI Desktop</b></td><td>Building the report</td></tr>
    <tr><td><b>🧮 DAX measures</b></td><td>Total Revenue, Total Units Sold, Net Profit and Profit Margin (%)</td></tr>
    <tr><td><b>🔢 KPI cards</b></td><td>Headline numbers at the top of the page</td></tr>
    <tr><td><b>📊 Charts</b></td><td>Column, donut, pie and scatter charts</td></tr>
    <tr><td><b>🎚️ Slicers</b></td><td>Filtering by Region, Category and Segment</td></tr>
    <tr><td><b>🎯 Cross-filtering</b></td><td>Clicking one chart updates all the others</td></tr>
    <tr><td><b>🔀 Git &amp; GitHub</b></td><td>Version control and sharing the project</td></tr>
  </tbody>
</table>

<br>

<h1 id="data">📦 About the Data</h1>

<p>
The dashboard uses <code>superstore_cleaned.csv</code>: <b>9,977 rows</b> and <b>13 columns</b>, with no missing values and no duplicate rows.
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

<h1 id="dashboard">📈 The Dashboard</h1>

<p>
The dashboard is one interactive page. Use the slicers, or click any chart, and every other visual updates.
</p>

<p align="center">
  <img src="https://github.com/Sneha-AT12/Superstore-Data-Analysis/blob/main/Images/Screenshot%202026-12-25%20151443.png" width="900" alt="Superstore Power BI dashboard">
</p>
<p align="center"><i>Power BI dashboard: 2.30M revenue, 38K units sold, 286.24K net profit and 12.47% profit margin.</i></p>

<details>
  <summary><b>👉 Click to see what is on the page</b></summary>
  <br>
  <table>
    <thead><tr><th align="left">Visual</th><th align="left">What it answers</th></tr></thead>
    <tbody>
      <tr><td><b>KPI cards</b> (Total Revenue, Total Units Sold, Net Profit, Profit Margin)</td><td>How is the store doing overall?</td></tr>
      <tr><td><b>Revenue by Region</b> (column chart)</td><td>Which region sells the most?</td></tr>
      <tr><td><b>Profit by Region</b> (donut chart)</td><td>Which region earns the most profit?</td></tr>
      <tr><td><b>Sales by Category</b> (pie chart)</td><td>Which category brings the most sales?</td></tr>
      <tr><td><b>Discount vs Profit</b> (scatter chart)</td><td>Do discounts hurt profit?</td></tr>
      <tr><td><b>Sales vs Profit Distribution</b> (scatter chart by category)</td><td>Which category earns well for its sales?</td></tr>
      <tr><td><b>Slicers:</b> Region, Category, Segment</td><td>Filter the whole page</td></tr>
    </tbody>
  </table>
</details>

<br>

<h1 id="insights">💡 Key Insights</h1>

<table align="center">
  <thead>
    <tr><th align="left">Overall</th><th align="left">Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Total revenue</td><td>$2.30M</td></tr>
    <tr><td>Net profit</td><td>$286.24K</td></tr>
    <tr><td>Profit margin</td><td>12.47%</td></tr>
    <tr><td>Units sold</td><td>37,820</td></tr>
  </tbody>
</table>

<ul>
  <li><b>West</b> is the strongest region: the most revenue ($725K) and the most profit ($108K), with a 15% margin.</li>
  <li><b>Central</b> has the weakest margin, only <b>8%</b> ($40K profit on $501K of sales).</li>
  <li><b>Technology</b> brings the most sales (36.41% of the total, $836K) and the most profit ($145K, 17% margin).</li>
  <li><b>Furniture</b> sells $741K (32%) but earns only $18K profit, a margin of about 2.5%.</li>
  <li><b>Discounts above 20% lose money.</b> Together these sales lose about $135K, while sales with no discount earn $321K.</li>
  <li>The <b>Consumer</b> segment brings the most sales ($1.16M), and <b>Home Office</b> has the best margin (14%).</li>
</ul>

<br>

<h1 id="recommendations">🎯 Business Recommendations</h1>

<ol>
  <li><b>Limit discounts above 20%.</b> They turn sales into losses.</li>
  <br>
  <li><b>Review Furniture pricing and discounts.</b> It has high sales but almost no profit.</li>
  <br>
  <li><b>Investigate the Central region.</b> Its 8% margin is far below the East and West.</li>
  <br>
  <li><b>Grow Technology and Office Supplies.</b> They give the best margins (17%).</li>
</ol>

<br>

<h1 id="run">▶️ How to Use This Project</h1>

<ol>
  <li>Download <code>dash.pbix</code> from this repository.</li>
  <br>
  <li>Open it in <b>Power BI Desktop</b> (free to download from Microsoft).</li>
  <br>
  <li>Use the <b>Region</b>, <b>Category</b> and <b>Segment</b> slicers, and click the charts to explore.</li>
</ol>

<p>
<b>Note:</b> GitHub cannot preview Power BI files. Click the file, then the download icon, and open it on your computer.
</p>

<h3>📁 Project Structure</h3>

```text
📦 Superstore-Data-Analysis
 ┣ 📂 Images/                       # Dashboard screenshot
 ┣ 📈 dash.pbix                     # Power BI dashboard
 ┣ 📄 superstore_cleaned.csv        # Cleaned dataset used by the dashboard
 ┣ 📄 superstore_analysis.sql       # SQL Server queries
 ┣ 📓 code (5).ipynb                # Python notebook
 ┗ 📄 README.md
```

<br>

<h1 id="conclusion">✅ Conclusion</h1>

<p>
This dashboard shows how a single Power BI page can answer the key questions about a retail store.
The store earns a healthy 12.47% margin overall, but heavy discounts, Furniture and the Central region hold profit back.
</p>

<hr>

<p align="center">⭐ If you found this project useful, please consider giving it a star!</p>
