# U.S. electric utility residential rates 2025

Average residential electricity price, usage and bill for every U.S. electric utility that reports residential sales, every Texas retail provider and the six Texas delivery utilities, one row per utility and state. Built from the EIA Form 861 annual survey (data year 2025) and cleaned for direct use: readable names, a comparability flag and links to an explanation page for each larger utility.

- **1,510 rows**, all 50 states + DC
- 1,328 `utility`, 62 `retail_provider`, 6 `tx_delivery_utility`, 114 `behind_the_meter_solar`
- Files: [`data/electricbillmath-utilities-2025.csv`](data/electricbillmath-utilities-2025.csv) (CSV, UTF-8) and [`data/electricbillmath-utilities-2025.json`](data/electricbillmath-utilities-2025.json) (JSON)
- Mirrors: [GitHub](https://github.com/electricbillmath/us-utility-rates) · [Kaggle](https://www.kaggle.com/datasets/plainnumbers/us-electric-utility-rates-2025-eia-861) · [Hugging Face](https://huggingface.co/datasets/electricbillmath/us-utility-rates)
- Browse it: [electricbillmath.com](https://electricbillmath.com/) · [average electric bill by state](https://electricbillmath.com/average-electric-bill/) · [methodology](https://electricbillmath.com/methodology/)

## Columns

| Column | Type | Description |
|---|---|---|
| `eia_id` | integer | EIA utility number (Form 861). Stable across years; join key for other EIA data. |
| `state` | string | Two-letter state code (incl. DC). A utility serving several states has one row per state. |
| `name_eia` | string | Name exactly as reported to EIA. |
| `name_common` | string | Name customers know (e.g. "Pacific Gas & Electric" for "Pacific Gas & Electric Co."). For Texas holding companies the retail brands are added, taken from the PUCT REP directory. |
| `ownership` | string | EIA ownership class: Investor Owned, Cooperative, Municipal, Political Subdivision, State, Federal, Retail Power Marketer, Behind the Meter. Empty for Texas delivery utilities. |
| `type` | string | utility = sells energy and delivery together; retail_provider = competitive retailer (mainly Texas); behind_the_meter_solar = rooftop solar lease/PPA company; tx_delivery_utility = Texas wires company (TDU). |
| `residential_customers` | integer | Residential customers (annual average) for bundled or retail service. |
| `avg_cents_per_kwh` | number | Residential revenue divided by residential sales, in cents per kWh. All-in average, including fixed charges. |
| `avg_kwh_per_month` | integer | Residential sales per customer per month, in kWh. |
| `avg_bill_usd_per_month` | number | Residential revenue per customer per month, in US dollars. |
| `delivery_only_customers` | integer | Customers that buy only delivery from this utility (energy from a competitive supplier). Empty where not reported. |
| `delivery_cents_per_kwh` | number | Delivery revenue divided by delivery sales for those customers, in cents per kWh. |
| `comparable` | string | no = not comparable, should not be ranked against utilities: solar lease/PPA companies, and Texas retail providers reporting below 12 cents/kWh (see methodology: https://electricbillmath.com/methodology/#not-comparable). |
| `page_url` | string | Page on electricbillmath.com with the explanation for this utility. Empty for small utilities without a page. |

## State-level tables (updated monthly)

| File | Content | Explained on |
|---|---|---|
| [`data/state/electricity-prices-by-state-press.csv`](data/state/electricity-prices-by-state-press.csv) | Latest monthly residential price per state, change from a year earlier, average bill and usage, real 10-year change, price rank | [page](https://electricbillmath.com/press/) |
| [`data/state/winter-electric-bill-by-state.csv`](data/state/winter-electric-bill-by-state.csv) | Average winter (Dec–Feb) residential bill per state, change from the winter before and vs summer, outlook for this winter | [page](https://electricbillmath.com/winter-electric-bill-by-state/) |
| [`data/state/christmas-lights-cost-by-state.csv`](data/state/christmas-lights-cost-by-state.csv) | Cost to run holiday lights for a season in every state (LED, incandescent, inflatable) | [page](https://electricbillmath.com/christmas-lights-cost/) |
| [`data/state/electricity-bill-statistics-2026.csv`](data/state/electricity-bill-statistics-2026.csv) | National electricity bill statistics with a source for every figure | [page](https://electricbillmath.com/electricity-bill-statistics/) |

Same license (CC BY 4.0). Sources: EIA Electric Power Monthly and EIA-861M (monthly prices, revenue, sales and customers per state), BLS CPI-U for inflation-adjusted figures. Each file has `source` and `updated` columns.

## Things to know before you use it

- **These are averages, not tariffs.** `avg_cents_per_kwh` is the average revenue per kWh reported to the EIA: residential revenue divided by kWh sold, as reported by each utility or retail provider to the U.S. Energy Information Administration on Form EIA-861. Fixed monthly charges and riders are included. It is an average over all residential customers and plans in 2025, not the rate on a tariff sheet ([method](https://electricbillmath.com/methodology/#average-price)).
- **Deregulated states.** Where customers can choose a supplier, the utility reports delivery-only customers separately (`delivery_only_customers`, `delivery_cents_per_kwh`). The energy part is reported by the retail providers.
- **Texas.** Most of Texas has no bundled utility. Retail providers report their own revenue. Texas retail providers that report an average below 12¢/kWh are marked "not comparable": that is less than Texas delivery charges plus wholesale energy, so they most likely reported revenue without the delivery charges they pass through. Their figures are shown unchanged but left out of all rankings. Those rows are marked `comparable = no` ([method](https://electricbillmath.com/methodology/#not-comparable)). The six Texas delivery utilities (Oncor, CenterPoint, AEP Texas Central/North, TNMP, Lubbock P&L) are included as `tx_delivery_utility` from EIA's Delivery Companies table. Current 2026 delivery tariffs are on [electricbillmath.com/texas-delivery-charges/](https://electricbillmath.com/texas-delivery-charges/).
- **Solar leases and PPAs** (Tesla, Sunrun, SunPower Capital and others) report as "Behind the Meter". They are kept as `behind_the_meter_solar` with `comparable = no`, because they do not supply a whole household.
- **What is left out.** Rows EIA marks as adjustments, rows without residential customers, and figures outside 3 to 80 cents/kWh (reporting errors). Energy-only suppliers outside Texas (EIA Part B) are not listed one by one.
- **Names.** `name_eia` is unchanged. `name_common` only changes display names; nothing is merged or dropped.

## Sources

- U.S. Energy Information Administration, [Form EIA-861 annual electric power industry report](https://www.eia.gov/electricity/data/eia861/), data year 2025: tables Sales to Ultimate Customers and Delivery Companies. Public domain.
- Public Utility Commission of Texas, REP directory: brand names of Texas retail providers.
- Open Energy Data Initiative (OEDI), NREL: "U.S. Electric Utility Companies and Rates: Look-up by Zip Code", CC BY 4.0. Used on the website for ZIP lookups; not part of this file.

## License and citation

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may copy, adapt and use the data commercially. Please cite:

> ElectricBillMath.com, utility electricity rates 2025, based on EIA Form 861 and OEDI ZIP-to-utility data. CC BY 4.0.

A [CITATION.cff](CITATION.cff) file is included; GitHub shows a "Cite this repository" button for it.

## Updates

EIA publishes the final Form 861 data about ten months after the data year ends. This repository is updated once a year when it does. Corrections: open an issue or write to contact@electricbillmath.com.
