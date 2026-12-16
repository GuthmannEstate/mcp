[Deutsch](README.md) · **English**

<img src="assets/readme-banner.png" width="800" alt="GUTHMANN® – Berlin real estate data in your AI assistant. Property listings, prices and transactions, demographics and census, interest rates and the economy." />

<p>
  <a href="https://claude.ai/directory/guthmann-berlin-real-estate"><img src="assets/connect-claude.png" height="48" alt="Connect to Claude" /></a>
  &nbsp;
  <a href="#chatgpt"><img src="assets/connect-chatgpt.png" height="48" alt="Connect to ChatGPT" /></a>
</p>

# GUTHMANN® – Berlin real estate data for Claude and ChatGPT

Ask Claude or ChatGPT about the average sale price per square meter in your neighborhood, how asking rents have changed or which properties are currently for sale.

The public MCP server from [GUTHMANN®](https://guthmann.estate/en/), a Berlin real estate broker, connects your AI assistant to the same data we publish on our [Market Intelligence](https://guthmann.estate/en/market-intelligence/) pages. The data covers all 12 Berlin boroughs, 97 districts and 542 neighborhoods.

**Access is free. You don’t need a GUTHMANN® account or an API key.**

## What you can ask

- Which Berlin boroughs have seen the biggest increases in apartment sale prices over the past three years?
- Which districts make up the Berlin borough of Pankow?
- Show me apartments for sale in Prenzlauer Berg for less than €500,000.
- What does Milieuschutz mean for buyers? Show me what GUTHMANN® has written about it.
- How has the population around Kollwitzplatz changed over time?
- How have German mortgage rates and ECB policy rates changed since 2024?

## Connect your AI assistant

Use the same server address in every application.

```
https://mcp.guthmann.estate/mcp
```

### Claude

Open [GUTHMANN® in the Claude connector directory](https://claude.ai/directory/guthmann-berlin-real-estate) and select **Connect**. You can then enable the connector from the tools menu in a chat.

You can also [set up the connector manually](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp). In [Claude](https://claude.ai) or the desktop app, open **Connectors → Add**. Choose a custom web connector, paste the server address above and select **No sign-in**.

### ChatGPT

1. In ChatGPT on the web, open **Plugins → + → Add custom MCP server**.
2. Enter `GUTHMANN` as the name and paste the server address above. Choose **No authentication**.
3. Read the risk warning. If you agree, acknowledge it and select **Create as a plugin**.
4. Review the tools and install the plugin. Start a new chat, type `@` and select `GUTHMANN`.

In the older interface, use **Settings → Apps → Create**. Availability depends on your plan and [ChatGPT permissions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

<details>
<summary><strong>Claude Code, Cursor, VS Code and other clients</strong></summary>

Use the server address in any MCP client that supports Streamable HTTP. No credentials are required.

**Claude Code**

```bash
claude mcp add --transport http guthmann https://mcp.guthmann.estate/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "guthmann": { "url": "https://mcp.guthmann.estate/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "guthmann": { "type": "http", "url": "https://mcp.guthmann.estate/mcp" }
  }
}
```

</details>

You can also find the server in the official [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=guthmann) under `estate.guthmann/mcp` and on [Glama](https://glama.ai/mcp/connectors/estate.guthmann/mcp).

## What's inside

| Topic | Available data |
|---|---|
| **Property listings** | Apartments, apartment buildings and commercial properties currently for sale through GUTHMANN®, each with a link to the full listing. |
| **Prices & rents** | Apartment sale prices by neighborhood, asking prices and asking rents by district. Sale prices, price-to-rent ratios and transaction volumes for apartment buildings, plus Germany-wide price indices. |
| **Demographics & census** | Population, age, origin and migration, and the 2022 census on buildings, households, dwellings, vacancy and rents. |
| **Interest rates & economy** | ECB policy rates, German government bond yields, mortgage rates and lending volumes, inflation, construction prices, GDP and the labor market. |
| **Areas** | Berlin’s 12 boroughs (Bezirke), 97 districts (Ortsteile), 542 neighborhoods (Planungsräume) and social conservation areas (Milieuschutz). |
| **Articles** | Search across market reports, neighborhood profiles and guides on guthmann.estate. |

If fewer than ten apartments sold in a neighborhood in a given year, the server reports only the number of sales for that year.

We update the data nightly. The server indicates when the figures were last updated. Sources include the Berlin committee of valuation experts (Gutachterausschuss), the Berlin-Brandenburg Statistics Office, the 2022 census and the European Central Bank.

<details>
<summary><strong>All 37 tools</strong></summary>

All tools are read-only. The server returns JSON with German field names. The `field_metadata` tool explains each field in German and English, including its label, unit and source.

| Group | Tools |
|---|---|
| Search | `search` |
| Listings | `listings`, `listing_details` |
| Berlin market | `market_berlin_apartments`, `market_berlin_apartment_buildings` |
| Germany market | `market_germany_residential`, `market_germany_apartment_buildings` |
| Areas | `berlin_boroughs`, `berlin_borough_details`, `berlin_districts`, `berlin_district_details`, `berlin_neighborhoods`, `berlin_neighborhood_search`, `berlin_neighborhood_details`, `berlin_conservation_areas`, `berlin_conservation_area_details` |
| Population and construction | `socio_berlin_population`, `socio_berlin_age_groups`, `socio_berlin_origin`, `socio_berlin_migration_external`, `socio_berlin_migration_matrix`, `socio_berlin_construction_activity` |
| Census 2022 | `socio_berlin_census_buildings`, `socio_berlin_census_households`, `socio_berlin_census_dwellings`, `socio_berlin_census_vacancy`, `socio_berlin_census_rents` |
| Economy | `macro_ecb_policy_rates`, `macro_bund_yields`, `macro_mortgage_lending`, `macro_inflation_hicp`, `macro_construction_prices`, `macro_gdp`, `macro_labor_unemployment`, `macro_labor_employment`, `macro_labor_short_time_work` |
| Fields | `field_metadata` |

</details>

## Data use and privacy

You may use the market data for your own purposes and quote it in answers, analyses and articles if you **credit GUTHMANN® as the source**. This permission excludes property brochures, photos, floor plans and other property documents. Third-party data, such as official statistics, is also subject to the provider’s terms. See our [terms of use](https://guthmann.estate/en/terms/) for details.

The server allows **60 requests per minute per IP address**. Further requests return HTTP 429. Please respect this limit.

Our server receives the query parameters your assistant sends, such as a district or search term. It has no access to your chat history. The “Public MCP Server for AI Assistants” section of our [privacy policy](https://guthmann.estate/en/privacy/) explains what we log and how long we keep it.

## Questions and feedback

Email us at [feedback@guthmann.estate](mailto:feedback@guthmann.estate) or open an [issue on GitHub](https://github.com/GuthmannEstate/mcp/issues).

This public repository contains the documentation, issue tracker and [ChatGPT plugin package](openai-plugin/). We maintain the server code in a private repository.
