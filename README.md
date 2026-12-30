# Insurance sales and customer trends in Power BI

**Chetan Lanjewar** · Codebasics Virtual Internship · November 2022 to April 2023

[View all seven dashboard pages](https://chetan-insurance-insights.chetanrl92.chatgpt.site) · [Explore the DAX measures](analysis/measures.dax) · [Check the calculations](analysis/methods.md)

Premium revenue fell **41.7%** from March to April. Was the business selling fewer policies, or were customers spending less per policy? I built this Power BI report to answer that question across five cities, four sales channels and nine insurance products.

[![Power BI overview with revenue, customers, daily growth, monthly trends, city totals and policy sales](dashboard/02-overview.png)](https://chetan-insurance-insights.chetanrl92.chatgpt.site/#overview)

## What changed after March?

| Metric | February 2023 | March 2023 | April 2023 |
| --- | ---: | ---: | ---: |
| Premium revenue | ₹14.26 crore | ₹26.38 crore | ₹15.37 crore |
| Customers | 3,885 | 7,081 | 4,149 |
| Average customers per calendar day | 139 | 228 | 138 |
| Average premium per customer | ₹36,715 | ₹37,260 | ₹37,057 |

**Fewer customers accounted for most of the decline.** April had 2,932 fewer buyers than March, a 41.4% drop. The average premium per buyer fell only 0.5%. Comparing daily averages also puts the peak in perspective. April was close to February, while March stood out at 228 buyers a day.

**I would start with offline agents.** Their premium revenue fell by ₹6.51 crore, about 59% of the overall ₹11.01 crore decrease. I would compare weekly enquiry counts, conversion rates and campaign dates with the sales team. The sales records alone cannot tell us why volumes changed.

## Four headline KPIs

| KPI | Result | Period |
| --- | ---: | --- |
| Total Revenue | ₹98.93 crore | November 2022 to April 2023 |
| Total Customers | 26,841 | November 2022 to April 2023 |
| Daily Customer Growth (DCG) | +51.1% | 30 April vs 29 April 2023 |
| Daily Revenue Growth (DRG) | +64.4% | 30 April vs 29 April 2023 |

On 30 April, 340 customers bought policies, up from 225 the day before. A strong final day and a weaker month can both be true because the comparisons cover different periods.

## Explore the report

The [public viewer](https://chetan-insurance-insights.chetanrl92.chatgpt.site) supports page navigation and zoom. It shows fixed snapshots. The original Power BI report also lets users filter by month, city, age group, sales mode and policy ID, and switch between customer and revenue trends.

| Page | What to look for |
| --- | --- |
| [Cover](dashboard/01-cover.png) | Compare the March peak with the other five months. |
| [Overview](dashboard/02-overview.png) | Delhi NCR generated 40.6% of premiums. Indore had the highest average premium per buyer. |
| [Sales modes](dashboard/03-sales-modes.png) | Offline agents accounted for 55.7% of premium revenue across the full period. |
| [Age groups](dashboard/04-age-groups.png) | Buyers aged 31–40 made up 41.2% of customers and contributed 35.1% of premiums. |
| [Preferences](dashboard/05-preferences.png) | Offline agents led in every age group, while the most popular policy varied by age. |
| [Customer mix](dashboard/06-customer-mix.png) | Buyers aged 31–40 made up 46.4% of website customers. Within that age group, 14.3% bought through the website. |
| [Daily trends](dashboard/07-daily-trends.png) | Compare daily spikes with monthly changes in premiums and customers. |

## How I built it

I modelled policy purchases in a star schema, wrote DAX measures for daily and monthly growth, and used a separate metric selector to switch chart values. I checked the KPI results against the daily and monthly totals.

The [model and calculation notes](analysis/methods.md) explain the customer-count assumption, the treatment of missing settlement rates and the checks behind the findings. The [DAX query](analysis/measures.dax) shows the calculations used in the report.

## Data and credit

I completed this practice project as part of the **Codebasics Virtual Internship**. The repository contains aggregate report images, calculation notes and selected measures. I kept the source data, customer records and Power BI model private.
