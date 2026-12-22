# Inventory_clearance_decisions

# LogiMax Spain could recover €2.21 million more from its existing inventory. Three pricing decisions from 5,000 SKUs

Python (pandas, openpyxl, SQL) · 5,000 SKUs across 26 product groups · 

## Executive summary ##

LogiMax Spain holds 5,000 products across 26 product groups in its distribution centre, including cables, chargers, filters and spare parts. Some products sell quickly, while others remain in storage for months, generating additional costs.

The COO, wanted to understand which products the business should clear immediately, which should be sold at a discount and which could continue selling at full price.

Taking the role of a supply chain analyst, I combined inventory and product data using SQL and evaluated different pricing scenarios in Python. I considered monthly sales, holding costs, expected increases in demand under different discounts and the time value of money.

### My recommendation to the COO: ###

Clear 751 SKUs immediately, offer targeted discounts on 427 SKUs and continue selling the remaining 3,822 SKUs at full price.

If LogiMax continued selling everything at full price, the business could recover an estimated €3.24 million after holding costs. By implementing these recommendations, it could recover €5.44 million, an improvement of approximately €2.21 million (68.2%) from its existing inventory.


## The three decisions

To determine the best course of action for each product, I asked three questions:

- Which products cost more to hold than they will generate in sales?
- Which products could recover more money through discounts than immediate clearance?
- Which products should continue selling at full price?

### 1. Clear 751 SKUs immediately to avoid further holding costs

Of the 5,000 SKUs analysed, 1,178 (23.56%) were expected to generate a loss if the business continued selling them at full price.

For these products, I compared the financial return from immediate clearance against four promotional discount levels: 10%, 15%, 25% and 40%.

For 751 SKUs, immediate clearance offered the best financial outcome.

Take SKU **S-XS-2596**, for example.

| Metric | Value |
| --- | ---: |
| Current inventory | 806 units |
| Average monthly sales | 23 units |
| Full selling price | €4.34 |
| Clearance price | €1.01 |
| Monthly holding cost per unit | €0.32 |
| Time required to sell at full price | 36 months |
| Estimated loss at full price | €1,166 |
| Immediate clearance value | €814 |

At the current sales rate, it would take three years to sell the remaining inventory. During that time, the accumulated holding costs would exceed the revenue generated from selling the product.

Clearing the stock immediately would recover approximately €814 and prevent further holding costs.

### 2. Discount 427 SKUs to recover an additional €174,200

Clearing every loss-making product immediately would recover an estimated €5.27 million across the entire inventory.

However, some products respond well enough to discounts that the increase in sales makes it worthwhile to continue holding them for a shorter period.

For 427 SKUs, offering a discount would generate a better financial return than immediate clearance.

| Recommended discount | Number of SKUs | Percentage of discounted SKUs |
| --- | ---: | ---: |
| 10% | 27 | 6.32% |
| 15% | 243 | 56.91% |
| 25% | 108 | 25.29% |
| 40% | 49 | 11.48% |
| **Total** | **427** | **100%** |

A 15% discount was the most common recommendation, accounting for almost 57% of all products selected for discounting.

For example, SKU **J-MC-4334** has 923 units in stock. Clearing all units immediately would recover approximately €425. Offering a 25% discount could instead recover €1,710 after holding costs, based on the expected increase in sales.

That is approximately €1,286 more from a single SKU.

Across all 427 products, targeted discounts could recover approximately €174,200 more than immediate clearance.

### 3. Keep 3,822 SKUs at full price

The remaining 3,822 SKUs (76.44%) are expected to generate enough revenue to cover their future holding costs.

A product taking a long time to sell does not automatically mean it should be cleared.

For example, SKU **W-EA-6759** has 841 units in stock and sells an average of 29 units per month. It would take approximately 29 months to sell all available stock.

However, its monthly holding cost is only €0.02 per unit. Even after accounting for future holding costs, the product could still recover approximately €1,021 at full price.

Under LogiMax's decision rule, these products should remain at full price and be reviewed monthly.

## Financial impact

| Inventory strategy | Estimated value recovered after holding costs |
| --- | ---: |
| Continue selling all products at full price | €3,235,229 |
| Clear all loss-making products immediately | €5,266,089 |
| Apply targeted clearance and discounts | €5,440,290 |
| **Potential improvement compared with selling everything at full price** | **€2,205,061** |

The recommended strategy could increase the value recovered from existing inventory by approximately **68.2%**.

All financial figures are expressed in today's money using a 3% annual financial discount rate.

The figures represent what LogiMax can still recover from its existing inventory after future holding costs. The original purchase cost is excluded because the business has already incurred that expense, regardless of the decision it makes today.

## Recommendations

| Priority | Action | Expected impact | Metric to track | Owner |
| --- | --- | --- | --- | --- |
| 1 | Clear 751 SKUs immediately and confirm any disposal fees | Avoid further holding costs and release warehouse space | Clearance proceeds, holding costs avoided and units cleared | Warehouse Manager and Finance |
| 2 | Apply targeted discounts to 427 SKUs, starting with the 243 SKUs recommended for a 15% discount | Recover approximately €174,200 more than immediate clearance | Actual sales uplift against forecast and remaining inventory | Merchandising Manager |
| 3 | Continue selling 3,822 SKUs at full price | Avoid unnecessary discounts and protect the value of profitable inventory | Monthly sales, stock cover and holding costs | Inventory Planner |
| 4 | Repeat the analysis monthly using updated inventory and sales data | Identify loss-making inventory earlier and support future purchasing decisions | Number of loss-making SKUs and estimated value recovered | Supply Chain Analyst |

## Assumptions, limits and what needs further investigation

**Business inputs**

- The Spanish finance team provided an annual financial discount rate of 3%.
- Market research provided expected increases in monthly sales at promotional discounts of 10%, 15%, 25% and 40%.
- Each product has a defined selling price, clearance price and monthly holding cost.
- Products that break even or generate a positive return at full price remain at full price.
- Negative clearance prices represent the cost of paying another company to dispose of inventory.

**Assumptions**

- Average monthly sales remain constant until the existing inventory is sold.
- Discounted products experience the increase in sales estimated by the market research.
- Holding costs are calculated on the inventory available at the beginning of each month.
- Clearance removes all remaining inventory immediately.
- No additional inventory is purchased during the analysis.
- No additional transportation or handling costs are incurred.

**Limits**

- Market research estimates customer responses at the product-group level. Individual products may respond differently.
- The analysis does not account for seasonality, competitor pricing or changes in customer preferences.
- The model does not measure whether discounting one product affects the sales of similar full-price products.
- Under the company's decision rule, promotional discounts are only evaluated for products expected to lose money at full price.
- The financial results are estimates based on the model's assumptions. Actual results may differ.

**What needs further investigation**

- Why did 1,178 SKUs become unprofitable to hold at full price?
- Were these products overordered, or did customer demand decline?
- Does a 15% discount generate the expected increase in sales across all 243 recommended SKUs?
- Could alternative sales channels recover more value from products with negative clearance prices?
- Which products repeatedly appear on the clearance list, and should their future purchasing quantities be reduced?
- How would changes in holding costs, customer demand and financial discount rates affect the recommendations?
