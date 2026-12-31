# Nordic telecom price data

Daily-refreshed prices and campaigns for Nordic mobile and broadband plans
(Norway, Sweden, Denmark, Finland), scraped from the operators' public websites.
Maintained by [telco-price-monitor](https://github.com/markusheiberg/telco-price-monitor);
this repo only receives the generated files and is overwritten daily.

| File | What it is |
|---|---|
| `latest_prices.csv` | One row per plan in the most recent snapshot — the market as it stands |
| `price_changes.csv` | Change log: one row per changed field per run (base-price moves, campaigns, plan additions/removals) |
| `campaign_index.csv` | Consumer-mobile campaign intensity per operator and country, as `from`/`to` spells (see below) |
| `campaign_plans.csv` | Per-plan breakdown behind the latest index value of each operator |
| `backfill_no_mobile.csv` | Norway consumer-mobile history Jan 2025 – May 2026, reconstructed from Internet Archive captures (`archive_url` links each row to its capture) |
| `manifest.json` | When this data was published |

## Reading the data

- **Currency**: every file has a `currency` column (NOK / SEK / DKK / EUR). Prices are as shown on
  the operator's site; never aggregate across currencies without converting.
- **`monthly_price`** is the regular list price. **`campaign_price`** (with `campaign_months`) is a
  time-limited offer price when one was visible; empty means no campaign.
- **`vat_included`**: consumer prices include VAT; business prices are ex-VAT.
- **`price_changes.csv`**: filter `is_campaign=no` for genuine base-price and lineup moves; `yes` is
  promo churn. `kind` is `added`, `removed`, `modified` or `replaced`. Most rows hold numbers in `old` and
  `new`; rows with `field=features_text` hold campaign wording instead (offers, hardware terms, end dates),
  showing only the parts that changed. One offer usually gives one row per plan.
- **`scraped_at`** older than the newest run in `latest_prices.csv` means that operator's scrape failed
  and the row was carried forward — the price may be stale.
- Coverage of the Norway backfill is uneven: Telia Jun 2025 →, Telenor list prices only (~8 captures),
  ice ~2/month, OneCall 2026 only, Talkmore none.

## Campaign index

`campaign_index.csv` answers "how hard is each operator campaigning?" for consumer mobile.

- **`effective_discount_pct`** — the headline number. What a new customer saves over 24 months
  against the plan's regular price, averaged over the operator's core handset plans. A 3-month
  teaser counts for 3/24 of its depth; a 24-month discount counts in full.
- **`headline_discount_pct`** — the first-month discount, i.e. the advertised depth.
- **`breadth_pct`** — share of core plans with any offer. **`data_bonus_plans`** — plans with a
  non-price data bonus (double data and similar), which the percentages do not value.
- The regular price is the list price the plan carried on most of the last 90 days, so a temporary
  list-price cut counts as a campaign and a lasting one becomes the new regular price.
- Core plans exclude broadband SIMs, prepaid, child/youth plans, trial offers and streaming bundles;
  `campaign_plans.csv` shows every plan with `in_index` and `excluded_reason`.
- `brand = ALL` is the country average across operators (equal weights). `status = stale` means the
  operator's scrape failed and its last known prices are being carried; `operators_stale` counts them.
- Each row holds from `from` through `to`; a new row starts when any value changes.
- `months_assumed_plans` counts campaigns whose length was not published; 12 months is assumed.
- Through 2026-12-20 Telia Norway's family-line price was mis-recorded as a campaign; the index
  ignores those rows, so Telia Norway reads 0 up to that date.

Prices are collected automatically from public pages and may lag or misread an operator's site.
Check the operator before relying on a figure.
