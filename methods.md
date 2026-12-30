# Model and calculation notes

[Project overview](../README.md) · [DAX measures](measures.dax) · [Daily trends](../dashboard/07-daily-trends.png)

## How the model works

One row in `Sales` represents a policy purchase. Each customer in this six-month snapshot made one purchase. That makes a distinct count of `Sales[Purchase key]` a valid customer count here. A model with repeat purchases would need a persistent customer ID to avoid counting a buyer twice.

Each dimension has one row per key and filters the sales table through a one-to-many relationship.

| Dimension | Shared key | Use |
| --- | --- | --- |
| `Dates` | Day key | Calendar dates and consecutive month indexes |
| `Cities` | Market key | Five city markets |
| `Channels` | Channel key | Agent, direct, app and website sales |
| `Ages` | Band key | Seven age groups based on age at purchase |
| `Policies` | Plan key | Nine policy IDs and their base cover |

The separate `Trend` table has no relationship to `Sales`. The selected metric determines whether the charts display revenue or customers. Monthly premiums use crore (₹10,000,000) and daily premiums use lakh (₹100,000).

## Checking the four cards

The two totals cover the selected period. The daily measures find its final calendar date, then compare that date with the previous calendar day. They clear the date filter for the comparison and retain the city, age, sales mode and policy filters.

| Check | Calculation | Display |
| --- | --- | ---: |
| Total Revenue | ₹989,252,849 ÷ 10,000,000 | ₹98.93 crore |
| Total Customers | 3,787 + 4,020 + 3,919 + 3,885 + 7,081 + 4,149 | 26,841 |
| Daily Customer Growth | (340 − 225) ÷ 225 | +51.1% |
| Daily Revenue Growth | (₹13,214,310 − ₹8,038,245) ÷ ₹8,038,245 | +64.4% |

The daily figures compare 30 April with 29 April 2023. A missing or zero denominator returns a blank growth rate. The KPI card displays `n.a.` for that case.

## Breaking down the March-to-April change

Premium revenue equals the number of buyers multiplied by the average premium per buyer. I used March's average premium as the starting point to separate the effects of volume and price mix.

| Component | Calculation | Change |
| --- | --- | ---: |
| Change in buyer count | (4,149 − 7,081) × March's average premium | −₹10.925 crore |
| Change in average premium | 4,149 × (April's average premium − March's average premium) | −₹0.084 crore |
| Total change | April revenue − March revenue | −₹11.009 crore |

The calculation uses unrounded amounts. Average premium reflects the mix of policies and buyers, so a change in the average alone cannot establish a change in prices.

All nine products recorded fewer purchases in April. Offline agent premiums fell from ₹13.42 crore to ₹6.91 crore. This channel comparison describes the same overall decline from a different angle. Adding it to the two components above would double-count part of the decline.

## Interpreting the age analysis

- **Share of website customers** asks how many website buyers were aged 31–40. The denominator is all website buyers.
- **Website share within the age group** asks how many buyers aged 31–40 used the website. The denominator is all buyers aged 31–40.
- **Expected settlements** use age-specific probabilities for 26,534 purchases. The remaining 307 purchases had no matching rate and still count toward customers and revenue. The full-cover scenario assumes that each settlement pays the entire base cover. Actual payouts were unavailable.

## Reading the DAX

[measures.dax](measures.dax) groups the report's measures by purpose. The final `EVALUATE` statement returns a one-row summary when run against a compatible model. The query requires the tables and columns described above. The private model and its records are excluded from this repository.
