# US shop equipment prices: daily index and category prices

Daily online prices of shop equipment sold in the US (welders, air compressors, hydraulic presses, jacks, hoists and more),
summarized by category. Series: 2026-11-29 to 2026-12-22, 15 categories. Updated weekly.

Live index, charts by category and the method: https://workshopprices.com/price-index/

## Files

**price_index_daily.csv**: `date`, `category` (`all` = every category with equal weight), `index` (2026-11-29 = 100).
Matched-model chained index: each day's price is compared with the price of the same model on the previous check; the category
moves by the geometric mean of those changes. Models entering or leaving the list do not move it.

**category_prices_daily.csv**: `date`, `category`, `models` (number of models priced that day), `lowest_usd`, `median_usd`.
The median moves when the list of models changes; use the index to measure price change.

| Category | Key | Index on 2026-12-22 |
|---|---|---|
| Air compressors | `air-compressors` | 102.3 |
| Hydraulic bottle jacks | `bottle-jacks` | 106.4 |
| Car lifts | `car-lifts` | 102.9 |
| Manual chain hoists | `chain-hoists` | 102.9 |
| Electric hoists | `electric-hoists` | 101.5 |
| Floor jacks | `floor-jacks` | 110.1 |
| Portable generators | `generators` | 102.9 |
| Ice makers | `ice-makers` | 109.8 |
| Hydraulic lift tables | `lift-tables` | 106.5 |
| Motorcycle and ATV lifts | `motorcycle-lifts` | 109.7 |
| Oscillating tool blades | `oscillating-tool-blades` | 103.9 |
| Pressure washers | `pressure-washers` | 105.1 |
| Hydraulic shop presses | `shop-presses` | 106.2 |
| Welders (MIG, TIG and stick) | `welders` | 105.5 |
| Electric winches | `winches` | 101.5 |

## Limits

- Three stores only (VEVOR US, ARCCAPTAIN, EZARC), so this is not the whole US market. Values up to 2026-12-17 use VEVOR only.
- The series starts during the Black Friday and Cyber Monday sales, so later values are compared with sale prices.
- Shipping and sales tax are not included.

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Source: Workshop Prices, https://workshopprices.com/price-index/
DOI (all versions): https://doi.org/10.5281/zenodo.25557674

Workshop Prices is an independent price comparison site. It earns affiliate commissions from some of the stores it lists; they do
not affect the data.
