# Data Aggregation: Global Trade Network

Builds the trade network dataset used in my thesis on spatial/small-world network analysis.

**Pipeline**
1. Load yearly UN Comtrade/WITS export files (HS, 1988–2021)
2. Remove aggregate entities (EUN, WLD, OAS, EUR), harmonize Belgium-Luxembourg (BLX → BEL), drop self-loops and non-positive values
3. Aggregate product-level rows to country-pair-year totals (TradeValue, NetWeight) and assign 4-year intervals
4. Merge country names and centroid coordinates from the country-codes file
5. Validate (value ranges, coordinate bounds, missing values, top-exporter check)
6. Build one weighted directed graph per interval (NetworkX)

**Data:** not included (large files). Place the raw zips in `data/raw/`; outputs are written to `data/processed/`.
