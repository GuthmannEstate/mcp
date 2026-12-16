**Deutsch** · [English](README.en.md)

<img src="assets/readme-banner-de.png" width="800" alt="GUTHMANN® – Berliner Immobiliendaten für Claude und ChatGPT. Immobilienangebote, Preise und Mieten, Bevölkerung und Zensus, Zinsen und Konjunktur." />

<p>
  <a href="https://claude.ai/directory/guthmann-berlin-real-estate"><img src="assets/connect-claude-de.png" height="48" alt="Mit Claude verbinden" /></a>
  &nbsp;
  <a href="#chatgpt"><img src="assets/connect-chatgpt-de.png" height="48" alt="Mit ChatGPT verbinden" /></a>
</p>

# GUTHMANN® – Berliner Immobilienmarkt für Claude und ChatGPT

Fragen Sie Claude oder ChatGPT, wie viel ein Quadratmeter Wohnfläche in Ihrem Kiez im Schnitt kostet, wie sich die Angebotsmieten entwickelt haben oder welche Immobilien gerade zum Verkauf stehen.

Über den öffentlichen MCP-Server von [GUTHMANN®](https://guthmann.estate/de/) kann Ihr KI-Assistent die Daten unserer [Market Intelligence](https://guthmann.estate/de/market-intelligence/) direkt im Chat abrufen. Die Daten decken alle 12 Berliner Bezirke, 97 Ortsteile und 542 Nachbarschaften ab.

**Der Zugang ist kostenlos. Sie brauchen weder ein Konto bei GUTHMANN® noch einen API-Schlüssel.**

## Was Sie fragen können

- In welchen Berliner Bezirken sind die Kaufpreise für Eigentumswohnungen in den letzten drei Jahren am stärksten gestiegen?
- Welche Ortsteile gehören zum Bezirk Pankow?
- Zeig mir Eigentumswohnungen in Prenzlauer Berg für unter 500.000 Euro.
- Was sollte ich beim Wohnungskauf in einem Milieuschutzgebiet beachten? Zeig mir die Beiträge von GUTHMANN® dazu.
- Wie hat sich die Einwohnerzahl rund um den Kollwitzplatz entwickelt?
- Wie haben sich die Bauzinsen in Deutschland und die Leitzinsen der EZB seit 2024 entwickelt?

## So verbinden Sie Ihren KI-Assistenten

Für alle Anwendungen gilt dieselbe Serveradresse.

```
https://mcp.guthmann.estate/mcp
```

### Claude

Öffnen Sie [GUTHMANN® im Claude-Verzeichnis](https://claude.ai/directory/guthmann-berlin-real-estate) und wählen Sie **Verbinden**. Anschließend können Sie den Connector im Chat über das Werkzeugmenü aktivieren.

Sie können den Connector auch [manuell einrichten](https://support.claude.com/de/articles/11175166-erste-schritte-mit-benutzerdefinierten-connectoren-mit-remote-mcp). Öffnen Sie in [Claude](https://claude.ai) oder der Desktop-App **Connectors → Hinzufügen**. Wählen Sie einen benutzerdefinierten Web-Connector, geben Sie die Serveradresse ein und wählen Sie **Keine Anmeldung**.

### ChatGPT

1. Öffnen Sie in ChatGPT im Browser **Plugins → + → Benutzerdefinierten MCP-Server hinzufügen**.
2. Geben Sie `GUTHMANN` als Namen und die Serveradresse von oben ein. Wählen Sie **Keine Authentifizierung**.
3. Lesen Sie den Sicherheitshinweis. Wenn Sie einverstanden sind, bestätigen Sie ihn und wählen Sie **Als Plugin erstellen**.
4. Prüfen Sie die erkannten Werkzeuge und installieren Sie das Plugin. Geben Sie in einem neuen Chat `@` ein und wählen Sie `GUTHMANN`.

In der älteren Oberfläche können Sie die Verbindung unter **Einstellungen → Apps → Erstellen** einrichten. Die Verfügbarkeit hängt von Ihrem Tarif und Ihren [Berechtigungen in ChatGPT](https://help.openai.com/de-de/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) ab.

<details>
<summary><strong>Claude Code, Cursor, VS Code und weitere Anwendungen</strong></summary>

Sie können die Adresse in jedem MCP-Client verwenden, der Streamable HTTP unterstützt. Die Verbindung erfordert keine Anmeldung.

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

Sie finden den Server auch in der offiziellen [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=guthmann) unter `estate.guthmann/mcp` und bei [Glama](https://glama.ai/mcp/connectors/estate.guthmann/mcp).

## Welche Daten Sie abrufen können

| Thema | Verfügbare Daten |
|---|---|
| **Immobilienangebote** | Aktuelle Angebote von GUTHMANN® für Eigentumswohnungen, Mehrfamilienhäuser und Gewerbeimmobilien mit Link zum jeweiligen Exposé. |
| **Preise und Mieten** | Erzielte Verkaufspreise für Wohnungen nach Nachbarschaft, Angebotspreise und Angebotsmieten nach Ortsteil. Kaufpreise, Mietfaktoren und Transaktionsvolumen für Mehrfamilienhäuser sowie bundesweite Preisindizes. |
| **Bevölkerung und Zensus** | Einwohnerzahl, Alter, Herkunft, Zu- und Fortzüge sowie Ergebnisse des Zensus 2022 zu Gebäuden, Haushalten, Wohnungen, Leerstand und Mieten. |
| **Zinsen und Konjunktur** | EZB-Leitzinsen, Renditen von Bundesanleihen, Bauzinsen, Kreditvolumen, Inflation, Baupreise, Bruttoinlandsprodukt und Arbeitsmarkt. |
| **Gebiete** | Berlins 12 Bezirke, 97 Ortsteile und 542 Nachbarschaften (Planungsräume) sowie die sozialen Erhaltungsgebiete (Milieuschutz). |
| **Artikel** | Suche in Marktberichten, Kiezporträts und Ratgebern auf guthmann.estate. |

Bei weniger als zehn Wohnungsverkäufen in einer Nachbarschaft weist der Server für das jeweilige Jahr nur die Anzahl der Verkäufe aus.

Wir aktualisieren die Daten jede Nacht. Der Server gibt den jeweiligen Datenstand an. Zu den Quellen zählen der Gutachterausschuss für Grundstückswerte in Berlin, das Amt für Statistik Berlin-Brandenburg, der Zensus 2022 und die Europäische Zentralbank.

<details>
<summary><strong>Alle 37 Werkzeuge</strong></summary>

Alle Werkzeuge haben ausschließlich Lesezugriff. Der Server liefert JSON mit deutschen Feldnamen. Das Werkzeug `field_metadata` erklärt die Felder auf Deutsch und Englisch und nennt jeweils Bezeichnung, Einheit und Quelle.

| Gruppe | Werkzeuge |
|---|---|
| Suche | `search` |
| Immobilienangebote | `listings`, `listing_details` |
| Immobilienmarkt Berlin | `market_berlin_apartments`, `market_berlin_apartment_buildings` |
| Immobilienmarkt Deutschland | `market_germany_residential`, `market_germany_apartment_buildings` |
| Gebiete | `berlin_boroughs`, `berlin_borough_details`, `berlin_districts`, `berlin_district_details`, `berlin_neighborhoods`, `berlin_neighborhood_search`, `berlin_neighborhood_details`, `berlin_conservation_areas`, `berlin_conservation_area_details` |
| Bevölkerung und Bautätigkeit | `socio_berlin_population`, `socio_berlin_age_groups`, `socio_berlin_origin`, `socio_berlin_migration_external`, `socio_berlin_migration_matrix`, `socio_berlin_construction_activity` |
| Zensus 2022 | `socio_berlin_census_buildings`, `socio_berlin_census_households`, `socio_berlin_census_dwellings`, `socio_berlin_census_vacancy`, `socio_berlin_census_rents` |
| Zinsen und Konjunktur | `macro_ecb_policy_rates`, `macro_bund_yields`, `macro_mortgage_lending`, `macro_inflation_hicp`, `macro_construction_prices`, `macro_gdp`, `macro_labor_unemployment`, `macro_labor_employment`, `macro_labor_short_time_work` |
| Feldbeschreibungen | `field_metadata` |

</details>

## Datennutzung und Datenschutz

Sie dürfen die Marktdaten für eigene Zwecke nutzen und in Antworten, Analysen und Texten zitieren, wenn Sie **GUTHMANN® als Quelle** nennen. Exposés, Objektfotos, Grundrisse und sonstige Objektunterlagen sind davon ausgenommen. Für Daten Dritter wie amtliche Statistiken gelten zusätzlich die Bedingungen der jeweiligen Anbieter. Einzelheiten finden Sie in unseren [Nutzungsbedingungen](https://guthmann.estate/de/nutzungsbedingungen/).

Der Server erlaubt **60 Anfragen pro Minute und IP-Adresse**. Bei Überschreitung antwortet er mit HTTP 429. Bitte umgehen Sie diese Begrenzung nicht.

Unser Server erhält die Abfrageparameter, die Ihr KI-Assistent übermittelt, etwa einen Ortsteil oder einen Suchbegriff. Er hat keinen Zugriff auf Ihren Chatverlauf. Welche Daten wir wie lange speichern, erfahren Sie in der [Datenschutzerklärung](https://guthmann.estate/de/datenschutz/) im Abschnitt „Öffentlicher MCP-Server für KI-Assistenten“.

## Fragen und Feedback

Schreiben Sie uns an [feedback@guthmann.estate](mailto:feedback@guthmann.estate) oder eröffnen Sie ein [Issue auf GitHub](https://github.com/GuthmannEstate/mcp/issues).

Dieses öffentliche Repository enthält die Dokumentation, den Issue-Tracker und das [Plugin-Paket für ChatGPT](openai-plugin/). Den Quellcode des Servers pflegen wir in einem privaten Repository.
