# VPS Pricing Data: Renewal Prices and US State Sales Tax

Two small datasets about what a VPS actually costs after the first term and after tax. Both are copied from tables published on ServerBudget. Each row keeps the original wording, including the provider's own qualifiers such as "From", "Struck-through", and "not published". Nothing here is estimated.

## Files

- `vps-renewal-prices.csv` — first-term price vs renewal price at 10 VPS providers. 8 columns, 10 provider rows.
- `vps-sales-tax-by-state.csv` — US state and city sales-tax rates used in the VPS after-tax examples. 4 columns, 10 jurisdiction rows.

## Where the data came from

The renewal-price table is reproduced from the table on the ServerBudget page [First-term price vs renewal price at 10 VPS providers](https://serverbudget.com/vps-renewal-price), which also carries each provider's official pricing-page link.

The state sales-tax table is reproduced from the second table on the ServerBudget page [VPS Price Sales Tax: What the Advertised Price Actually Costs After Tax](https://serverbudget.com/vps-price-sales-tax), which also shows the after-tax worked examples.

## Checked dates

- Renewal prices: every row carries `2026-11-08` in its `Checked` column; the source page title also states "Checked 2026-11-08".
- Sales tax: the source page was published and last updated on Oct 29, 2026, and states its billing and tax documents were "fetched on 2026-10-29". The tax table itself has no per-row date column, so that page-level date is the check date.

These are the dates on the source pages. The figures were not re-fetched from the providers for this repository.

## Column meaning and method

`vps-renewal-prices.csv`

- `Provider` — the vendor name as printed on the source table.
- `Cheapest plan & configuration` — the specific plan and spec the prices refer to. A renewal number only means something next to its plan.
- `First-term price` — the introductory price, quoted with the provider's own conditions (term length, "from", struck-through amount).
- `Renewal price` — the provider's published renewal figure. Where the provider publishes none, the cell says so; a struck-through price is not treated as a renewal price.
- `Renewal ÷ first` — where both numbers exist, the source page shows the division and the result; where one number is missing, it reads "Cannot calculate". We did not recompute or infer it.
- `Add-on fees with published numbers` — separately priced items named on the same provider page, with the amounts that page printed.
- `Official pricing page` — the provider page the row was read from.
- `Checked` — date the row was read, in `YYYY-MM-DD`.

`vps-sales-tax-by-state.csv`

- `State / City` — the jurisdiction named in the source examples.
- `State Tax Rate` — the state-level rate as printed.
- `Local Tax Rate Range` — the local range where the source gives one; `N/A` where it does not.
- `Charged Since` — the start date printed on the source, including qualifiers such as "(SaaS only)".

## Scope and limits

The two tables describe the state of public provider pages on their checked dates. Prices, tax treatment, and "from" wording can change. The `Renewal ÷ first` and after-tax figures are arithmetic shown on the source pages from published inputs; this repository copies them as written rather than recomputing them. Rows marked "not published" or "Cannot calculate" are intentional — a missing number was not filled in.

## Reproduction

Both CSV files are UTF-8 with a header row and one row per provider or jurisdiction. Cells containing commas are quoted per RFC 4180. They can be opened directly in a spreadsheet or parsed with Python:

```python
import csv
with open("vps-renewal-prices.csv", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))
print(len(rows), "providers")
```
