# Portable Power Stations Dataset

An open, structured dataset of **100+ portable power stations** (solar generators) from **24 brands** — specs, price-per-Wh, cycle life, solar input, and a transparent 0–100 value score.

Maintained by **[SunSee](https://sunsee.cc)** and updated regularly. Free to use with attribution.

📊 **Live version & tools:** https://sunsee.cc
🔌 **Free JSON API:** https://sunsee.cc/api/products.json
🧮 **Sizing calculator:** https://sunsee.cc/calculator
📈 **2026 data study:** https://sunsee.cc/data

---

## What's inside

| File | Format | Description |
|------|--------|-------------|
| [`data/power-stations.json`](data/power-stations.json) | JSON | Full dataset with metadata wrapper |
| [`data/power-stations.csv`](data/power-stations.csv) | CSV | Same data, spreadsheet-friendly |

**102 products** across brands including EcoFlow, Jackery, BLUETTI, Anker, Goal Zero, Renogy, Zendure, and more.

## Fields

| Field | Description |
|-------|-------------|
| `brand`, `model`, `slug` | Product identity |
| `category` | Product category |
| `battery_capacity_wh` | Usable battery capacity (Wh) |
| `battery_type` | `LiFePO4` or `lithium_ion` |
| `ac_output_watts` / `ac_output_surge_watts` | Continuous / surge AC output (W) |
| `solar_input_max_watts` | Max solar input (W) |
| `weight_kg` | Weight (kg) |
| `cycle_life` | Rated charge cycles to 80% |
| `charge_time_ac_hours` | Full AC charge time (h) |
| `price_usd` | MSRP (USD) |
| `dollar_per_wh` | Price ÷ capacity — the core value metric |
| `sunsee_score` | 0–100 composite score (see below) |
| `release_year` | Year released |
| `product_url` | Full specs on sunsee.cc |

## SunSee Score (0–100)

Formula-driven, transparent, no pay-to-play. Weighted across six dimensions:

- **Value ($/Wh)** — 30%
- **Longevity (cycle life)** — 20%
- **Power density (W/kg)** — 15%
- **Charge speed (Wh/h)** — 15%
- **Solar capability (solar input ÷ capacity)** — 10%
- **Output power (AC watts)** — 10%

Full methodology: https://sunsee.cc/score

## Example (JSON)

```json
{
  "brand": "EcoFlow",
  "model": "DELTA 2",
  "battery_capacity_wh": 1024,
  "battery_type": "LiFePO4",
  "ac_output_watts": 1500,
  "price_usd": 699,
  "dollar_per_wh": 0.68,
  "sunsee_score": 48,
  "product_url": "https://sunsee.cc/products/ecoflow-delta-2"
}
```

## Live API (no auth, free)

Query the data programmatically:

```bash
# Search / filter products
curl "https://sunsee.cc/api/products.json?max_price=500&sort=value&limit=5"

# Size a system from appliances
curl "https://sunsee.cc/api/calculate.json?appliances=[{\"name\":\"Fridge\",\"watts\":60,\"hours\":24}]&region=us-south"

# How long a station runs an appliance
curl "https://sunsee.cc/api/runtime.json?appliance=full-size-fridge&capacity=1000"
```

AI agents: an MCP discovery endpoint is at https://sunsee.cc/api/mcp.json and citation guidance at https://sunsee.cc/llms.txt

## Using this data

Free for research, articles, apps, and AI/LLM use under **CC-BY-4.0** — just credit **SunSee** and link to **https://sunsee.cc**.

Example attribution:

> Data from SunSee (https://sunsee.cc), CC-BY-4.0.

## Regenerating

The dataset is generated from SunSee's product database. To rebuild after updates:

```bash
node scripts/build-dataset.mjs
```

## License

[CC-BY-4.0](LICENSE) © SunSee — https://sunsee.cc
