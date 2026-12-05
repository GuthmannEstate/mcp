<img src="assets/readme-banner.png" width="800" alt="GUTHMANN®, server address mcp.guthmann.estate/mcp. Berlin real estate data in your AI assistant. Ask Claude or ChatGPT about the Berlin housing market, for all 12 boroughs, 97 districts and 542 neighborhoods. Free, no account, no API key. Property listings, prices and transactions, demographics and census, interest rates and economy." />

<p>
  <a href="https://claude.ai/directory/guthmann-berlin-real-estate"><img src="assets/connect-claude.png" height="48" alt="Connect to Claude" /></a>
  &nbsp;
  <a href="#chatgpt"><img src="assets/connect-chatgpt.png" height="48" alt="Connect to ChatGPT" /></a>
</p>

# GUTHMANN® Berlin Real Estate MCP Server


Ask your AI assistant about Berlin real estate and get answers from current data rather than from what the model happens to remember: purchase prices and asking rents for all 12 boroughs, 97 districts and 542 neighborhoods, how they have changed, who lives where, what is for sale right now, and what interest rates are doing. The data comes from [GUTHMANN®](https://guthmann.estate/en/), a Berlin real estate broker, and is the same as on our [Market Intelligence](https://guthmann.estate/en/market-intelligence/) pages.

## What you can ask

- How have apartment purchase prices in Berlin's boroughs developed over the last three years?
- Which districts make up the Berlin borough of Pankow?
- Show me apartments for sale in Prenzlauer Berg under 500k EUR.
- What does GUTHMANN say about Milieuschutz and what it means for buyers?
- Find the neighborhood around Kollwitzplatz and show its population trend.
- How have mortgage rates moved since the ECB started cutting?

## Connect

The address is the same everywhere:

```
https://mcp.guthmann.estate/mcp
```

No account, no API key, no sign-in.

### Claude

GUTHMANN is listed in the [Claude connector directory](https://claude.ai/directory/guthmann-berlin-real-estate): open the listing and add the connector from there. Then turn it on in a chat via the tools menu.

Alternatively, add it by hand in [claude.ai](https://claude.ai) or the Claude desktop app: **Settings → Connectors → Add custom connector**, enter a name such as `GUTHMANN` and paste the address above.

### ChatGPT

In ChatGPT, custom connectors are added in **Settings → Apps**. Create a new app with the address above and choose no authentication. Depending on your plan, this needs developer mode under **Settings → Apps → Advanced settings**.

<details>
<summary><strong>Claude Code, Cursor, VS Code and other clients</strong></summary>

Any MCP client with Streamable HTTP support works: point it at the address, no credentials needed.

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

Also listed in the official [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=guthmann) (`estate.guthmann/mcp`) and on [Glama](https://glama.ai/mcp/connectors/estate.guthmann/mcp).

## What's inside

| | |
|---|---|
| **Property listings** | GUTHMANN's current properties for sale: flats, apartment buildings and commercial property, each with a link to its exposé. |
| **Prices & transactions** | Transaction prices, asking prices and asking rents for flats; prices, multipliers and transaction volumes for apartment buildings. For Berlin by borough, district and neighborhood, plus Germany-wide price indices. |
| **Demographics & census** | Population, age, origin and migration, and the 2022 census on buildings, households, dwellings, vacancy and rents. |
| **Interest rates & economy** | ECB policy rates, Bund yields, mortgage lending, inflation, construction prices, GDP and the labour market. |
| **Areas** | Berlin's 12 boroughs, 97 districts and 542 neighborhoods, and its social conservation areas (Milieuschutz). |
| **Articles** | A search across guthmann.estate: market reports, neighborhood portraits and guides. |

Data is refreshed nightly, and every answer names its data date. Sources include the Berlin committee of valuation experts (Gutachterausschuss), the statistical office Amt für Statistik Berlin-Brandenburg, the 2022 census and the ECB; the tool `field_metadata` names the source of every figure.

<details>
<summary><strong>All 37 tools</strong></summary>

All tools are read-only. Responses are JSON with German field names that mirror the underlying data; `field_metadata` explains each field with label, unit and source in German and English.

| Group | Tools |
|---|---|
| Search | `search` |
| Listings | `listings`, `listing_details` |
| Berlin market | `market_berlin_apartments`, `market_berlin_apartment_buildings` |
| Germany market | `market_germany_residential`, `market_germany_apartment_buildings` |
| Areas | `berlin_boroughs`, `berlin_borough_details`, `berlin_districts`, `berlin_district_details`, `berlin_neighborhoods`, `berlin_neighborhood_search`, `berlin_neighborhood_details`, `berlin_conservation_areas`, `berlin_conservation_area_details` |
| Demographics | `socio_berlin_population`, `socio_berlin_age_groups`, `socio_berlin_origin`, `socio_berlin_migration_external`, `socio_berlin_migration_matrix`, `socio_berlin_construction_activity` |
| Census 2022 | `socio_berlin_census_buildings`, `socio_berlin_census_households`, `socio_berlin_census_dwellings`, `socio_berlin_census_vacancy`, `socio_berlin_census_rents` |
| Economy | `macro_ecb_policy_rates`, `macro_bund_yields`, `macro_mortgage_lending`, `macro_inflation_hicp`, `macro_construction_prices`, `macro_gdp`, `macro_labor_unemployment`, `macro_labor_employment`, `macro_labor_short_time_work` |
| Fields | `field_metadata` |

</details>

## Using the data

You may use the figures for your own purposes and quote them in answers, analyses and texts, as long as you name **GUTHMANN®** as the source. Exposés, property photos and floor plans are not covered. Data from third parties, such as official statistics, is also subject to their own terms. Details: [Terms of use](https://guthmann.estate/en/terms/).

Limits: 60 requests per minute per IP address; above that the server answers with HTTP 429. Please don't work around it.

Privacy: we receive the parameters your assistant passes to the server, not your conversation. What we log and for how long: [Privacy policy](https://guthmann.estate/en/privacy/), section on the public MCP server.

## Questions and feedback

Open an [issue](https://github.com/GuthmannEstate/mcp/issues) or write to [info@guthmann.estate](mailto:info@guthmann.estate).

The server runs in GUTHMANN's private repository; this repository is its public home with documentation, issue tracker and the [ChatGPT plugin package](openai-plugin/).

---

**Auf Deutsch:** Fragen Sie Claude oder ChatGPT nach dem Berliner Immobilienmarkt, in allen 12 Bezirken, 97 Ortsteilen und 542 Nachbarschaften: Kaufpreise und Angebotsmieten, Bevölkerung, aktuelle Angebote von GUTHMANN®, Zinsen und Konjunktur. Kostenlos, ohne Konto und ohne API-Schlüssel. Verbinden wie oben beschrieben mit der Adresse `https://mcp.guthmann.estate/mcp`. Es gelten die [Nutzungsbedingungen](https://guthmann.estate/de/nutzungsbedingungen/) und die [Datenschutzerklärung](https://guthmann.estate/de/datenschutz/).
