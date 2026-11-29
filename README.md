# Supermart Grocery Sales Dashboard

**Student:** Azeen Sattar |
**Course**: Data Analytics |
**Tool used:** Excel

---

## 1. Project overview

Supermart's management wanted one place where they can see how the grocery business is doing without scrolling through thousands of rows of sales data. So I built an interactive Excel dashboard that shows overall sales, product performance, profit and discounts, and how different regions and cities are doing. It is made for the management team so they can quickly see what is selling, what is making profit, and where things can be improved.

## 2. Dataset

- The dataset has 9,994 rows and 11 columns (Order ID, Customer Name, Category, Sub Category, City, Order Date, Region, Sales, Discount, Profit, State).
- The orders run from 2 January 2015 to 30 December 2018, so four full years.
- There are 7 categories, 23 sub-categories, 24 cities and 5 regions. Discounts go from 10% to 35%.
- The brief had 4 objectives:
  - **Objective 1:** overall sales performance (total sales and profit, category share, sales over time, sales by region)
  - **Objective 2:** product performance (top categories and sub-categories, products with high sales but low profit)
  - **Objective 3:** profit and discount (profit by category and region, and whether discount affects profit)
  - **Objective 4:** geographic performance (top cities and states, locations with high sales but low profit)

The original dataset is saved untouched in the `data` folder.

## 3. Data preparation

- **Checks done:** I checked for missing values (none), duplicate Order IDs and duplicate rows (none), and data types. Sales and Profit are numbers, Discount is a decimal between 0.10 and 0.35, and there are no negative profits.
- **Date problem I fixed:** The Order Date column was not consistent. Around 4,000 rows were written like `11-08-2017` (day-month-year with dashes) and around 6,000 rows were like `4/15/2018` (month/day/year with slashes). Because of this, Excel treated some as real dates and some as plain text, so grouping by year would have given wrong results. To fix it, I made a helper column with a formula that converts both formats into one proper date, and then formatted it as a Date. I used this cleaned column for all the time charts and the timeline slicer.
- **Fields I created:** `Cleaned Order Date`, which is the standard date column. I did not change the original Order Date column.
- **Cancelled and returned orders:** This dataset does not have an order status column, so there was no way to find cancelled or returned orders. I treated every row as a completed sale and did not remove any rows.
- **Formatting:** Money is shown with the ₹ sign and percentages are formatted as %, so the numbers are easy to read.

## 4. KPI definitions

The KPI cards are linked to the PivotTable totals, so they change when I use a slicer. They are not typed in.

- **Total Sales** = sum of the Sales column. Result: ₹1,49,56,982
- **Total Profit** = sum of the Profit column. Result: ₹37,47,121
- **Profit Margin %** = Total Profit ÷ Total Sales. Result: about 25%
- **Category share of sales** = category sales ÷ total sales (PivotTable "% of Grand Total")
- **Average profit by discount** = average of the Profit column for each discount level (used in the scatter chart)

I checked all of these against a simple SUM of the original columns and they match.

## 5. Dashboard preview

![Dashboard](screenshots/dashboard.png)

A PDF copy is also in `screenshots/dashboard.pdf`.

## 6. Key findings

1. **Sales are growing and the margin stays the same.** Sales went from about ₹29.8L in 2015 to ₹49.8L in 2018, which is around 67% growth. The growth was faster in 2017 (+24%) and 2018 (+29%), and the profit margin stayed at about 25% every year.
2. **All categories sell almost equally.** Every category sells between ₹20.4L and ₹22.7L. Eggs, Meat & Fish is the highest and Oil & Masala is the lowest, so the business does not depend on just one category.
3. **West and East bring most of the sales.** West gives about 32% and East about 28% of total sales, together around 60%. South gives only about 16%. The North region has only one order, so I treated it as a data gap and not a real region.
4. **Beverages are the top-selling sub-categories.** Health Drinks (about ₹10.5L) and Soft Drinks (about ₹10.3L) sell the most. Rice, Organic Fruits and Chicken sell the least at around ₹5L each.
5. **Some popular items have low margins.** Masalas (24.2%), Spices (23.8%) and Chicken (23.8%) sell well but earn the lowest profit margins. Oil & Masala is also the lowest profit category at 24.4%.
6. **Discount does not change profit.** The scatter chart looks random and the correlation between discount and profit is almost zero. Average profit stays between ₹358 and ₹396 at every discount level from 10% to 35%.
7. **Cities are close to each other.** Kanyakumari, Vellore and Bodi are the top cities (about ₹6.7L to ₹7.1L), and Trichy and Nagercoil are the lowest (about ₹5.4L to ₹5.5L). Kanyakumari sells the most but its margin is a bit low at about 24.3%.

## 7. Recommendations

1. **Focus marketing and stock on the South region.** South gives only 16% of sales while West gives 32%, so there is a lot of room to grow. Since the margin is a steady 25%, growing there should stay profitable.
2. **Check pricing or supplier cost for Masalas, Spices, Chicken and Oil & Masala.** They sell well but have the lowest margins, so a small price increase or cheaper buying price would add profit without hurting sales.
3. **Reduce deep discounts.** Discounts from 10% to 35% made no difference to profit, so cutting the biggest ones would save money. The company can test this on a few categories first.
4. **Keep Beverages well stocked and promote Snacks and Eggs, Meat & Fish.** They lead in sales and profit, so they should get the best shelf space and buying priority.
5. **Learn from the best cities and look into the weakest ones.** Copy what works in Kanyakumari, Vellore and Bodi (stock and offers), and check local competition and product availability in Trichy and Nagercoil before spending more there.

## 8. How to use the dashboard

- **Slicers:** There are 5 slicers (Category, Sub Category, City, Region, Discount). Click a value and all the charts and KPI cards change together. Hold Ctrl to pick more than one value. Click the funnel icon with the cross to clear the filter.
- **Timeline:** The Order Date timeline lets you drag over a period of time and see only that period.
- **KPI cards:** Total Sales and Total Profit are linked to the PivotTables, so they update when you use a slicer.
- **Sheets:** `Objective 1` to `Objective 4` have the PivotTables and charts for each objective. The `Dashboard` sheet puts everything together with the insights.

## 9. Limitations

- There is no order status in the data, so I could not look at cancelled or returned orders or calculate real net sales.
- All the data is from Tamil Nadu only, so I could not compare states. I analysed by region and city instead.
- The North region has only one order, so its numbers are not reliable.
- There are no product names in the dataset, so I analysed products at sub-category level.
- The sales trend is shown by year, not by month.
- The data only has the discount percentage, so I could not check how discounts affect the number of orders.
- Some charts do not have data labels (the sub-category charts, the city charts and the discount scatter chart). They have too many bars or points, so the labels overlapped, made the charts look very messy and were not even visible. I kept those charts clean, and the exact values can be seen in the PivotTables on the objective sheets.

---

## Repository structure

```
supermart-grocery-sales-dashboard/
├── README.md
├── data/
│   └── Supermart_Grocery_Sales_Retail_Analytics_Dataset.csv
├── dashboard/
│   └── Supermart_Grocery_Sales_Dashboard.xlsx
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```
