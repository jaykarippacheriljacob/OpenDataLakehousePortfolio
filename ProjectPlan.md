# Project plan: is ultra-processed food cheaper?

Dataset: Open Food Facts products, joined to Open Prices. Plan dated 24 December 2026. Statements marked "Guess" are not confirmed by an official page.

## Business question

**Within the same food category and country, do ultra-processed products cost less per kilogram than less processed ones, and by how much?**

The reader is a grocery buyer planning a healthier own-brand range. Processing level is the NOVA group, which runs from 1 (unprocessed) to 4 (ultra-processed), as [Open Food Facts explains](https://ie.openfoodfacts.org/nova). The gold tables answer with four measures:

- median price per kilogram in euros, by NOVA group and category
- the price gap between group 4 and groups 1 to 3 in the same category
- the same gap by Nutri-Score grade
- the number of products and prices behind each figure

Volunteers record these prices, so they are not a random sample of shops. The README should say so, and the dashboard should hide any group with too few prices. Pick that minimum in weekend 4 and explain it.

## Dataset choice

NYC taxi data is ruled out because it is already covered by an earlier project.

| | Open Food Facts with Open Prices | data.gov.in: daily market (mandi) prices |
|---|---|---|
| Size | [About 4.85 million food products](https://huggingface.co/datasets/openfoodfacts/product-database) and [about 358,000 prices](https://huggingface.co/datasets/openfoodfacts/open-prices). The product CSV is [0.9 GB compressed, 9 GB uncompressed](https://se.openfoodfacts.org/data) | A processed copy covers [344 commodities and about 4,000 markets](https://agmarknet.ceda.ashoka.edu.in/README.html), but stops at February 2022. The [official page](https://www.data.gov.in/resource/variety-wise-daily-market-prices-data-commodity), as I could read it, gives no record count |
| Licence | ODbL 1.0, stated on both sources | The platform's licence allows [commercial and non-commercial use](https://app.indiapost.gov.in/documents/media/OGD.pdf). The full licence page could not be opened |
| Joins | Barcode links products to prices. Date, currency and store link to further data | Market, commodity and date. Weather would need market coordinates (Guess) |
| Databricks Free Edition | The CSV fits under the 5 GB browser upload limit. Daily change files suit incremental loads | Should fit, but bulk download is unconfirmed |

**Choice: Open Food Facts with Open Prices.** It has nested JSON, daily change files and messy volunteer data, so each layer has real work to do. The barcode gives a direct join between two large open sources. Mandi prices are the runner-up, because an Indian subject would be a good story if a current bulk file were easy to get.

### Licence

- Products: [Open Database License (ODbL) 1.0](https://se.openfoodfacts.org/data), with contents under the Database Contents License.
- Prices: [ODbL](https://huggingface.co/datasets/openfoodfacts/open-prices/blob/main/README.md). Proof images have a separate licence and are not used.
- Licence text and summary: [opendatacommons.org](https://www.opendatacommons.org/licenses/odbl/summary/).
- What it asks: credit the source, and offer any processed database you make public under ODbL too.
- In practice: keep data files out of the repository, and put this line in the README and on the dashboard: "Contains data from Open Food Facts and Open Prices, available under the Open Database License."

## Files to use

Download these in your browser, then [upload them to a Unity Catalog volume](https://docs.databricks.com/aws/en/volumes/volume-files).

| File | Use |
|---|---|
| [Product CSV](https://static.openfoodfacts.org/data/en.openfoodfacts.org.products.csv.gz) | Starting snapshot. It is tab-separated despite the name |
| [Daily product changes](https://static.openfoodfacts.org/data/delta/index.txt) | Compressed JSON, about one file a day. Only the last 14 days are kept |
| [Open Prices Parquet](https://huggingface.co/datasets/openfoodfacts/open-prices/tree/main) | About 82 MB in one file |

Save the snapshot and that day's change files on the same day, then download the new change files every weekend. A gap longer than 14 days cannot be filled later.

The product Parquet file is 7.7 GB, above the 5 GB browser limit, so this plan uses the CSV.

## Architecture

```mermaid
flowchart LR
  P[Product CSV snapshot] --> V[Unity Catalog volume]
  C[Daily product change JSON] --> V
  R[Open Prices Parquet] --> V
  X[ECB exchange rates CSV] --> V
  L[Store locations JSON] --> V
  I[World Bank income CSV] --> V
  V --> B[Bronze: raw rows plus file name and load time]
  B --> S[Silver: typed, deduplicated, checked]
  S --> Q[Quarantine: rejected rows with a reason]
  S --> G[Gold: star schema and price gap summary]
  G --> D[AI/BI dashboard]
```

| Layer | Tables | Rule |
|---|---|---|
| Bronze | `bronze.products_snapshot`, `bronze.product_changes`, `bronze.prices`, `bronze.exchange_rates`, `bronze.store_locations`, `bronze.country_income` | Keep source values unchanged. Add source file and load time |
| Silver | `silver.products`, `silver.product_categories`, `silver.prices`, `silver.prices_quarantine`, and one cleaned table per reference source | Every bronze price is kept, removed as a duplicate, or quarantined with a reason |
| Gold | `gold.fact_prices`, `gold.dim_product`, `gold.dim_store`, `gold.dim_date`, `gold.price_gap_summary` | The dashboard reads only gold |

### Design points to defend in an interview

- **Price per kilogram.** `price_per` says whether a price is per unit or per kilogram. A unit price needs the pack weight from the product record, and some weights will be missing or in litres.
- **Prices without a barcode.** `product_code` is empty for raw foods such as fruit and vegetables. Those are mostly NOVA group 1, so dropping them would bias the answer. Decide how to treat them and say so.
- **One product, many categories.** Joining prices to exploded categories multiplies rows. Choose one comparison category per product before averaging.
- **Snapshot plus changes.** The change files do not list deleted products, so silver drifts from the source until the next full snapshot.
- **One large compressed file.** Spark cannot split a gzip file, so one task reads the whole 9 GB CSV. Read it once into Delta and work from there.

### Free Edition limits that shape the design

From the [official limits page](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations):

- Compute is serverless only, with one 2X-Small SQL warehouse, at most 5 job tasks running at once, and one active pipeline per type.
- Going over the quota stops compute for the rest of the day, or in extreme cases the month. Select only the product columns you need after bronze.
- Outbound internet is limited to trusted domains, which is why the files are uploaded by hand.
- Use is non-commercial only, which suits a portfolio.

## What each weekend adds

Each part is sized for 3 to 4 hours. The study topics follow the module order in the study plan; the exact days are a Guess until the day-by-day syllabus is final.

### Weekend 1: 26 and 27 December 2026. Bronze products

- **Data:** the product CSV snapshot. Also save the available change files for next weekend.
- **Skill:** Unity Catalog schemas and volumes, Delta tables.
- **Build:** load `bronze.products_snapshot`. Count missing barcodes, NOVA groups, Nutri-Score grades and pack weights. Check that the CSV has NOVA and Nutri-Score columns (Guess: it does, but the field list I read does not define them).
- **Done when:** the README records the row count, the duplicate barcodes and the share of products with a NOVA group.

### Weekend 2: 2 and 3 January 2027. Prices and incremental loading

- **Data:** Open Prices, joined on barcode (`product_code` to `code`).
- **Skill:** Auto Loader with schema evolution for the nested change files, COPY INTO for prices.
- **Build:** `bronze.product_changes` and `bronze.prices`, plus a count of prices that match a product.
- **Done when:** a second run with no new files adds 0 rows, and the README records the match rate. If too few matched products have a NOVA group to compare categories, change the question now.

### Weekend 3: 9 and 10 January 2027. Silver, quality checks and exchange rates

- **Data:** [ECB daily reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html), joined on currency and date. No rates are published on bank closing days, so use the last earlier rate. Read the ECB copyright page before publishing.
- **Skill:** PySpark cleaning, deduplication, explode, quarantine, broadcast joins.
- **Build:** the silver tables, with price per kilogram in euros.
- **Done when:** bronze prices = silver prices + duplicates removed + quarantined prices.

### Weekend 4: 16 and 17 January 2027. Gold, product history and a scheduled job

This follows the planned Databricks exam (14 to 16 January).

- **Data:** the Open Prices [store locations dump](https://openfoodfacts.github.io/open-prices/guides/data/), joined on `location_id`. Guess: it includes the store's country, which the Parquet price file does not list.
- **Skill:** SCD Type 2 on NOVA group and Nutri-Score using the change files, and Lakeflow Jobs with dependencies and retries.
- **Build:** the gold tables, one job from bronze to gold, and a first dashboard.
- **Done when:** the job runs end to end, each product has exactly one current row, and the dashboard gives a first answer in numbers.

### Weekend 5: 23 and 24 January 2027. Income by country and a Fabric gold layer

- **Data:** World Bank [GDP per person at purchasing power parity](https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.CD?lang=en), CC BY 4.0, joined on country and year. It shows whether the price gap differs with income.
- **Skill:** rebuild one layer in Microsoft Fabric, for DP-700 practice.
- **Build:** income beside the price gap, and `gold.price_gap_summary` in a Fabric lakehouse.
- **Done when:** the Fabric and Databricks totals match.
- **Fallback:** the [Fabric trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial) lasts 60 days and eligibility is not guaranteed. Test sign-up before this weekend; [these steps](https://learn.microsoft.com/en-us/fabric/fundamentals/free-trial-account-personal-email) cover a personal email. Without a trial, add Unity Catalog grants and mask the contributor columns (`creator`, `owner`) in Databricks instead.

### Weekend 6: 30 and 31 January 2027. Wrap-up

Kept light because the DP-700 deadline falls on this weekend. No new dataset.

- **Skill:** package the job as a Declarative Automation Bundle. Deploy from your own computer: one [community report](https://community.databricks.com/t5/administration-architecture/asset-bundle-on-free-edition/m-p/127259) says this worked on Free Edition while deploying from the workspace failed. Skip this if exam revision needs the time.
- **Build:** one full pipeline run, the final README and a 150-word LinkedIn post.
- **Interview check:** open `main` as an interviewer would. It should hold only the README and finished project folders, with no task lists, plans, empty folders or unfinished notebooks. Every number in the README should match the last pipeline run. Practise a 5-minute walkthrough in this order: question, architecture, one hard problem, result, limits.
- **Done when:** the README answers the business question with real numbers, its limits and a dashboard screenshot, and `main` passes the interview check.

## Branches

- `main` is what an interviewer sees: `README.md` and finished project folders only.
- `planning` holds this plan, task lists and working notes. Do not merge it into `main`.
- Build each weekend's part on its own branch, such as `weekend1`, and merge it into `main` when its "Done when" line is met.

## Repository layout

Folders and files are numbered or named without spaces, hyphens or underscores: `01Bronze`, `02Silver`, `03Gold`, `04Jobs`, `05Dashboard`, `06Fabric`, `README.md`. `ProjectPlan.md` lives only on `planning`.

## Before Saturday

1. Sign in to Databricks Free Edition and check that a notebook starts.
2. Download the product CSV. On the same day, download the change files listed in the index.
