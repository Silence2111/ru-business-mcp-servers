# Russian Business, SaaS & Consumer Remote MCP Servers (21 Public Endpoints)

A collection of **21 free, public, read-only remote Model Context Protocol (MCP)** servers (Streamable HTTP, no authentication required) covering Russian finance, 44-FZ/223-FZ procurement, marketplaces (WB/Ozon), AI API pricing, wholesale tax, real estate (214-FZ), recruiting, education, telecom, travel, and SaaS calculators. All 21 servers are active in the [Official MCP Registry](https://registry.modelcontextprotocol.io).

## Flagship & Industry MCP Servers (10)

| Registry ID | Domain | Endpoint | Focus & Tools |
|---|---|---|---|
| `ru.pervyschet/pervyschet` | [pervyschet.ru](https://pervyschet.ru) | `https://pervyschet.ru/mcp` | RKO tariffs (18 banks), deposits, debit cards, CBR exchange rates, sports insurance, 2026 taxes |
| `ru.apispot/apispot` | [apispot.ru](https://apispot.ru) | `https://apispot.ru/mcp` | 460+ AI API models in RUB (Claude, GPT, Gemini, DeepSeek), chatbot cost & SDK setup |
| `ru.lakitender/lakitender` | [lakitender.ru](https://lakitender.ru) | `https://lakitender.ru/mcp` | 44-FZ / 223-FZ law lookup, Art. 37 anti-dumping, bid/contract security, 2026 business grants |
| `ru.pyatitonka/pyatitonka` | [pyatitonka.ru](https://pyatitonka.ru) | `https://pyatitonka.ru/mcp` | 270+ Russian commercial trucks (3.5t–12t) in stock, RUB price stats, leasing calculator |
| `ru.klyuchgrad/klyuchgrad` | [klyuchgrad.ru](https://klyuchgrad.ru) | `https://klyuchgrad.ru/mcp` | 214-FZ developer delay penalty calculator & EISZHS new-build due diligence checklist |
| `ru.fulfek/fulfek` | [fulfek.ru](https://fulfek.ru) | `https://fulfek.ru/mcp` | GOST 7.32-2017 academic formatting checklists & thesis structure planner |
| `ru.naimspot/naimspot` | [naimspot.ru](https://naimspot.ru) | `https://naimspot.ru/mcp` | 2026 Russian progressive NDFL (13%–22%) gross-to-net salary & payroll calculator |
| `ru.podklik/podklik` | [podklik.ru](https://podklik.ru) | `https://podklik.ru/mcp` | Home internet bandwidth recommender & true 12-month tariff cost calculator |
| `ru.vuzli/vuzli` | [vuzli.ru](https://vuzli.ru) | `https://vuzli.ru/mcp` | Russian EGE admission score calculator with bonus achievements & passing score check |
| `ru.letrik/letrik` | [letrik.ru](https://letrik.ru) | `https://letrik.ru/mcp` | Dagestan road trip itinerary & budget calculator (Sulak Canyon, Gunib, Derbent) |

## B2B & SaaS MCP Servers (11)

| Registry ID | Domain | Endpoint | Focus & Tools |
|---|---|---|---|
| `ru.merpi/merpi` | [merpi.ru](https://merpi.ru) | `https://merpi.ru/mcp` | Wildberries & Ozon unit economics, 289-FZ fee dispute checklists, compensation estimator |
| `ru.stokfin/stokfin` | [stokfin.ru](https://stokfin.ru) | `https://stokfin.ru/mcp` | 2026 Russian USN+VAT (5%/7% vs 22%) comparison, wholesale margin, deferred payment cost |
| `ru.ratespot/ratespot` | [ratespot.ru](https://ratespot.ru) | `https://ratespot.ru/mcp` | Yandex Maps & 2GIS rating growth calculator, negative review templates, appeal checklists |
| `ru.traffdex/traffdex` | [traffdex.ru](https://traffdex.ru) | `https://traffdex.ru/mcp` | ROMI, ROAS, CPL, CAC calculator & Telegram Ads reach/subscriber forecast |
| `ru.montimon/montimon` | [montimon.ru](https://montimon.ru) | `https://montimon.ru/mcp` | AI short-form video editing ROI & 9:16 retention checklists (Shorts, Reels, Dzen) |
| `ru.ledesk/ledesk` | [ledesk.ru](https://ledesk.ru) | `https://ledesk.ru/mcp` | Messenger autofunnel scenarios & slow-reply lost-revenue calculator |
| `ru.graphspot/graphspot` | [graphspot.ru](https://graphspot.ru) | `https://graphspot.ru/mcp` | WB/Ozon cover CTR impact on CPC/ad spend & infographic card checklist |
| `ru.eichish/eichish` | [eichish.ru](https://eichish.ru) | `https://eichish.ru/mcp` | Russian IT hiring cost estimator & high-converting developer vacancy checklist |
| `ru.ulovtrends/ulovtrends` | [ulovtrends.ru](https://ulovtrends.ru) | `https://ulovtrends.ru/mcp` | Emerging Russian product & search trend scoring |
| `ru.yeyewe/yeyewe` | [yeyewe.ru](https://yeyewe.ru) | `https://yeyewe.ru/mcp` | UGC micro-influencer CPM, cost-per-order & ROI calculator for WB/Ozon sellers |
| `ru.buysli/buysli` | [buysli.ru](https://buysli.ru) | `https://buysli.ru/mcp` | China sourcing (1688/Poizon/factories) landed unit cost & freight calculator |

## Quick Connect (Claude Desktop / Cursor / Claude Code / Codex)

```json
{
  "mcpServers": {
    "pervyschet": { "type": "http", "url": "https://pervyschet.ru/mcp" },
    "apispot":    { "type": "http", "url": "https://apispot.ru/mcp" },
    "lakitender": { "type": "http", "url": "https://lakitender.ru/mcp" },
    "merpi":      { "type": "http", "url": "https://merpi.ru/mcp" },
    "klyuchgrad": { "type": "http", "url": "https://klyuchgrad.ru/mcp" }
  }
}
```

## License

MIT
