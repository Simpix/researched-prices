# Changelog

Published files are not edited after release. A correction ships as a new release and is listed here.

## v2026.12.1 - 2026-12-26

Major global expansion adding 14 Western/global VPS providers (plus direct Hetzner CX/CAX/CPX/CCX lineup) and 13 Western/budget proxy providers, verified live on 2026-12-26.

- `data/vps-plans.csv`: 4,964 rows (1,371 distinct provider/spec/price combinations, 41 providers, 45 countries). Replaced partial Hetzner with full live CX/CAX/CPX/CCX lineup (66 rows) and added Linode/Akamai Cloud (120 rows, 15 countries incl. Brazil +40% & Indonesia +20%), DigitalOcean (232 rows, 8 countries), Contabo direct (54 rows, 7 countries/9 regions), Hostinger (40 rows, 9 countries incl. Brazil & Lithuania), AWS Lightsail (133 rows, 17 countries/19 regions), RackNerd (84 rows, 5 countries), Scaleway (111 rows, 4 countries incl. Milan), Oracle Cloud OCI (390 rows, 26 countries incl. Always Free notes), Kamatera (98 rows, 14 countries), IONOS (16 rows, 4 countries), Leaseweb (60 rows, 8 countries), BuyVM/FranTech (44 rows, US & CH, out-of-stock marked honestly), HostHatch (192 rows, 14 countries), and GreenCloud (150 rows, 10 countries). Added `Pricing notes` and `Availability` columns.
- `data/proxy-prices.csv`: 2,205 rows (140 product lines, 43 active brands, 166 countries, 2,138 country-level rows). Added Decodo (formerly Smartproxy), Bright Data, Oxylabs (149 DC + 29 ISP countries), DataImpulse ($1/GB), NetNut (live on netnut.ai after netnut.io seizure), Evomi ($0.99/GB Core Residential), ProxyEmpire (24 ISP + 4 Dedicated Mobile countries), MarsProxies (65 DC + 45 ISP + 32 Dedicated Mobile countries), Rayobyte (28 per-country DC + 6 ISP), Massive, Proxy-Cheap (77 ISP + 71 DC + 26 Dedicated Mobile countries via live REST API), PacketStream ($1/GB), and Infatica (36 DC + 27 ISP).
- `datapackage.json`, `README.md`, `CITATION.cff`, `.zenodo.json`: updated counts, regional medians, caveats, and SHA-256 checksums.

## v2026.12 - 2026-12-25

Full per-country live re-check of all VPS and proxy providers for the interactive Price Atlas (`/atlas`). Same files and columns as v2026.10.1.

- `data/vps-plans.csv`: 3,224 rows (1,056 distinct provider/spec/price combinations, 27 providers, 37 countries), all verified live on 2026-12-25. Expanded OVHcloud (1 to 19 countries), Cherry Servers (1 to 7), Spacecore (2 to 9), Cloud4box (9 to 12), Firstbyte (11 to 12, added Brazil), Aeza (8 to 10), Selectel (1 to 4, added Uzbekistan, Kazakhstan and Kenya), FirstVDS (1 to 3), Beget (1 to 2), Xorek (1 to 4), HOSTKEY (11 to 13, added Iceland), REG.RU (5 to 32), and added live Hetzner (4 countries) and Play2go (5 countries).
- `data/proxy-prices.csv`: 1,496 rows (88 product lines, 30 active brands, 124 countries, 1,463 country-level rows). Expanded per-country calculators across Static DC/ISP (993 rows across 124 countries, up from 201 across 99), Mobile per-port (252 rows across 53 countries from 12 providers, up from 182 across 52 from 7), and Shared mobile ports (45 rows across 21 countries from 5 providers, up from 23 across 17 from 3). Added `Proxy.Monster` (DC, ISP, Residential), removed closed/dropped `Asocks` and `One Dash`, and updated SOAX residential to represent all 3 live geographic pricing tiers (United States $5.00, Brazil $3.75, Kenya $2.00). Anti-bot-gated `Frigate-Proxy` and `BeeProxies` keep their verified 2026-12-24 prices.
- RUB and EUR converted to USD at the Bank of Russia snapshot of 2026-12-25 (82.0458 RUB per USD, 1.0678 USD per EUR).
- `datapackage.json`, `README.md`, `CITATION.cff`, `.zenodo.json`: counts, examples, dates and SHA-256 checksums updated.

## v2026.11 - 2026-11-29

The catalog re-checked in November 2026. Same files and columns as v2026.10.1; prices, plans and dates follow the current site.

- `data/vps-plans.csv`: 1,572 rows (573 offers, 25 providers, 33 countries; 535 distinct provider/spec/price combinations). Prices observed 2026-11-28 for 19 providers, 2026-11-28 and 2026-11-29 for Zomro, 2026-11-29 for WAICORE, 2026-11-17 to 2026-11-29 for HOSTKEY; Selectel (2026-09-22), 1cent.host and REG.RU (2026-08-30) were not re-checked.
- `data/proxy-prices.csv`: 469 rows (86 product lines, 31 brands, 4 proxy types; 403 country-level rows). 83 product lines observed 2026-11-28, 3 still dated 2026-09-24. The same three product lines without a published price are still absent (Proxy.Market mobile, Proxy.Market shared mobile, Frigate-Proxy shared mobile).
- `data/promo-codes.csv`: brand name spelled "ProxyWing" (was "Proxywing"); the 40 codes and their check date (2026-10-06) are unchanged.
- RUB and EUR still converted at the Bank of Russia snapshot of 2026-09-24 (84.3969 RUB per USD, 1.1463 USD per EUR), so price changes between releases come from the providers, not from exchange rates.
- `datapackage.json`, Kaggle metadata, `README.md`, `CITATION.cff`, `.zenodo.json`: counts, examples, dates and checksums updated.

## v2026.10.2 - 2026-10-09

Same prices as v2026.10.1. Country names unified across both files (United States, Czechia, United Arab Emirates). `data/promo-codes.csv` and the promo-code table in `README.md` were added after this release.

## v2026.10.1 - 2026-10-09

Readable columns, English locations, source URL fixes. No price, date or provider changed.

- Both CSVs: human-readable headers (`Provider`, `Price (USD/month)`, `Pricing page`, `Checked on`, ...). Internal ids and helper columns dropped: `card_id`, `plan_variants`, `os`, `cpu_share_pct`, `price_period`, `catalog_row`, `price_scope`, `price_status`, `payment_methods`, `country_code`. true/false became Yes/No, empty still means unknown.
- `data/vps-plans.csv`: 1,686 rows, 17 columns. `City` replaces the free-text `location`: English city names only (Russian place names translated, country prefixes, port speeds and airport or country-code lists removed). Beget's 11 daily prices are shown as monthly in `Price (original)` (30 times the daily price), matching the USD column. Without `card_id`, offers can no longer be counted from the CSV (603 offers on the site, 569 distinct provider/spec/price combinations in the file).
- `data/proxy-prices.csv`: 455 rows, 14 columns (3 rows without a published price dropped: Proxy.Market mobile, Proxy.Market shared mobile, Frigate-Proxy shared mobile). Variant is part of `Provider` ("Proxywing (ISP)"), `Country` is "All countries" when one price covers every location, `Unit` reads "per IP", "per GB" or "per port", and `Free trial` is shortened plain English.
- Source URL fixes: 6 Proxy-Seller static rows (France, Netherlands, Russia, Ukraine, United Kingdom, United States) pointed to the German page `proxy-seller.com/german-proxy/`; they now link the Proxy-Seller home page. The German row keeps its page. A scan of all proxy and VPS rows found no other page that names a different country.
- `datapackage.json`, `kaggle/` metadata, `README.md`: column dictionary, counts, examples and checksums updated.

## v2026.10 - 2026-10-09

First release.

- `data/vps-plans.csv`: 1,686 rows (603 offers, 25 providers, 32 countries). Prices observed 2026-08-30 (23 providers), 2026-09-22 (Selectel), 2026-09-24 (HOSTKEY).
- `data/proxy-prices.csv`: 458 rows (89 catalog rows, 31 brands, 4 proxy types). Prices observed 2026-09-24 (79 catalog rows) and 2026-08-30 (8 catalog rows).
- RUB and EUR converted to USD at the Bank of Russia snapshot of 2026-09-24 (84.3969 RUB per USD, 1.1463 USD per EUR).
