# Matter certified products (open data)

Every Matter certified smart home product model that [MatterCatalog](https://mattercatalog.com) lists, as CSV and JSON. Facts only: no store links, no prices, no photos.

| File | What it holds |
| --- | --- |
| `matter-certified-products.csv` / `.json` | One row per certified product model: brand, model, category, CSA certificate ID, certification date, Matter network (Thread, Wi-Fi, Ethernet), whether MatterCatalog has a verified US store link, and the product's page. |
| `matter-catalog.csv` / `.json` | Every catalog record, with its listing group, certification answer, certificate ID, certification date, network and listed platforms. |

The JSON files carry their own `dataAsOf` date, field notes and sources.

## Where the data comes from

Certificate IDs and certification dates are public records of the Connectivity Standards Alliance (the CSA's Distributed Compliance Ledger and its certified products list). MatterCatalog matches certificates to products, sorts them into categories and checks store links.

- Look up one product or certificate: <https://mattercatalog.com/matter-certified>
- Newly certified products: <https://mattercatalog.com/new>
- The same files on the site, with the method: <https://mattercatalog.com/open-data>

## Ask it from an AI assistant

The same certification data answers questions through a read-only MCP connector, no sign-in: `https://mattercatalog.com/api/mcp` (Streamable HTTP). Its first tool, `check_matter_certification`, takes a product name, model or CSA certificate ID and returns the matching ledger records. Set-up notes: <https://mattercatalog.com/developers>

[![MatterCatalog MCP connector](https://glama.ai/mcp/connectors/com.mattercatalog/catalog/badges/score.svg)](https://glama.ai/mcp/connectors/com.mattercatalog/catalog)

## Updates

These files are copies of the ones published at `https://mattercatalog.com/data/`. They are refreshed from the site after its data run.

Each dated [release](https://github.com/DPWonder/matter-certified-products/releases) lists the models certified in the seven days before it, by brand and network, with their CSA certificate IDs. The same week on the site: <https://mattercatalog.com/new/this-week>.

## License

[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse the data, also commercially, if you credit MatterCatalog and link to <https://mattercatalog.com/matter-statistics>.

## Found a mistake?

Open an issue here, or write to team@mattercatalog.com. A wrong fact gets fixed at the source, so the site and these files both change.
