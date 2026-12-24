# Is ultra-processed food cheaper?

A Databricks lakehouse that joins open food product data to shop prices and asks one question:

**Within the same food category and country, do ultra-processed products cost less per kilogram than less processed ones, and by how much?**

The intended reader is a grocery buyer planning a healthier own-brand range. Processing level is the [NOVA group](https://ie.openfoodfacts.org/nova), which runs from 1 (unprocessed) to 4 (ultra-processed).

This project is under construction. The sections below describe its design, and results will appear here only once the pipeline has produced them.

## Architecture

```mermaid
flowchart LR
  P[Product CSV snapshot] --> V[Unity Catalog volume]
  C[Daily product change JSON] --> V
  R[Open Prices Parquet] --> V
  X[Reference data: exchange rates, stores, income] --> V
  V --> B[Bronze: raw rows plus file name and load time]
  B --> S[Silver: typed, deduplicated, checked]
  S --> Q[Quarantine: rejected rows with a reason]
  S --> G[Gold: star schema and price gap summary]
  G --> D[AI/BI dashboard]
```

| Layer | What it holds | Rule |
|---|---|---|
| Bronze | Products, product changes, prices and reference data | Source values stay unchanged |
| Silver | Cleaned products and prices, with price per kilogram in euros | Every price is kept, removed as a duplicate, or quarantined with a reason |
| Gold | Price facts, with product, store and date dimensions | The dashboard reads only gold |

## Design decisions

- **Price per kilogram.** Some prices are per unit and some per kilogram, so unit prices need the pack weight from the product record.
- **Raw foods.** Fruit and vegetables often have no barcode. They are mostly unprocessed, so dropping them without comment would bias the comparison.
- **One category per product.** A product can sit in many categories. Joining prices to all of them would count the same price several times.
- **Product history.** Processing level and Nutri-Score can change, so the product dimension keeps history as SCD Type 2.
- **Volunteer data.** Contributors record the prices, so they are not a random sample of shops. Each result is shown with the number of prices behind it.

## Data sources and licences

| Source | Joined on | Licence |
|---|---|---|
| [Open Food Facts](https://world.openfoodfacts.org/data) | Barcode | [ODbL 1.0](https://www.opendatacommons.org/licenses/odbl/summary/) |
| [Open Prices](https://huggingface.co/datasets/openfoodfacts/open-prices), including store locations | Barcode, store | [ODbL 1.0](https://www.opendatacommons.org/licenses/odbl/summary/) |
| [ECB reference exchange rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html) | Currency and date | ECB terms |
| [World Bank GDP per person, PPP](https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.CD?lang=en) | Country and year | CC BY 4.0 |

Contains data from Open Food Facts and Open Prices, available under the Open Database License. Data files are not stored in this repository.
