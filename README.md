---
license: cc-by-4.0
task_categories:
  - tabular-classification
  - question-answering
language:
  - en
pretty_name: US Short-Term Rental Municipal Ordinance Dataset (83 Markets)
size_categories:
  - n<1K
tags:
  - real-estate
  - municipal-ordinances
  - short-term-rentals
  - open-data
  - us-census
  - benchmark
---

# US Short-Term Rental Municipal Ordinance Dataset (83 Markets)

A primary-source, structured open dataset and evaluation benchmark of municipal and county short-term rental (STR) ordinances across **83 high-demand US jurisdictions** spanning **26 states** (`AZ`, `CA`, `CO`, `FL`, `GA`, `HI`, `ID`, `LA`, `MA`, `ME`, `MT`, `NC`, `NJ`, `NM`, `NV`, `NY`, `OR`, `PA`, `RI`, `SC`, `TN`, `TX`, `UT`, `VT`, `WA`, `WY`).

Every record separates **incorporated cities** (`48`), **active minor civil division towns/townships** (`12`, US Census `FUNCSTAT=A`), and **unincorporated counties** (`23`) using US Census FIPS codes (`state_fips`, `county_fips`, `place_fips`, `cousub_fips`) and cites an official `.gov` portal or contracted municipal codifier (Municode, eCode360, American Legal, Code Publishing).

- **Canonical Web Index & Live Address Lookup:** [https://strpermitindex.com](https://strpermitindex.com)
- **Live Zero-Auth REST API:** `https://strpermitindex.com/api/v1/check`, `https://strpermitindex.com/api/v1/compare`, `https://strpermitindex.com/api/v1/query`, & `https://strpermitindex.com/api/v1/resolve-address`
- **Hosted Streamable HTTP MCP Endpoint:** `POST https://strpermitindex.com/mcp` (JSON-RPC 2.0, zero auth)
- **OpenAPI 3.1 Spec:** `https://strpermitindex.com/openapi.json`
- **MCP Server (AI Assistants):** [https://github.com/akashdesai-personal/specverify-mcp](https://github.com/akashdesai-personal/specverify-mcp)
- **Reference Agents (`str-deal-checker`):** [https://github.com/akashdesai-personal/specverify-examples](https://github.com/akashdesai-personal/specverify-examples)
- **Evaluation Companion:** `str-permit-index/benchmarks` (50 deterministic STR compliance & boundary-trap prompts grounded in these 83 markets, verifiable against the live zero-auth API at `https://strpermitindex.com/api/v1/*`)
- **License:** [CC-BY-4.0](./LICENSE)

## Evaluation Companion (`str-permit-index/benchmarks`)

This dataset serves as the deterministic ground-truth corpus for the **STR Permit Index benchmark suite** (`str-permit-index/benchmarks/str-prompts.json`, 50 primary-source questions). Researchers and agent builders can evaluate retrieval, RAG, and tool-use accuracy across:

- **USPS Mailing-City vs. Incorporated/County Boundary Traps** (e.g., South Lake Tahoe `96150` city vs. Unincorporated El Dorado County, and active MCD towns/townships with `FUNCSTAT=A`).
- **Legality Tier & Permit Cap Reasoning** (`owner_occupied_legal` vs. `investor_non_owner_occupied_legal`, hard `permit_cap`, `waitlist_status`, `buffer_distance_ft`, and `permit_transferable_on_sale`).
- **30+ Day Medium-Term Rental (MTR) Exemptions & Tax Compliance** (`mtr_30_day_legal`, `min_stay_exempt_nights`, `tot_tax_pct`, and `airbnb_auto_remits_tot`).

All 83 records can be cross-verified live without an API key via `https://strpermitindex.com/api/v1/check`, `https://strpermitindex.com/api/v1/compare`, and `https://strpermitindex.com/api/v1/query`.

## Files

| File | Format | Records | Description |
| --- | --- | ---: | --- |
| [`data/us_str_ordinances_83_markets.json`](./data/us_str_ordinances_83_markets.json) | JSON (UTF-8) | 83 | Full structured dataset including nested `census_match`, `investor_traps`, `primary_code_excerpts`, smart link-outs (`official_waitlist_url`, `official_zoning_map_url`), and compliance summaries. |
| [`data/us_str_ordinances_83_markets.csv`](./data/us_str_ordinances_83_markets.csv) | RFC-4180 CSV | 83 | Flat 30-column tabular export ready for pandas, DuckDB, R, SQL, and HuggingFace Datasets. |

## Data Dictionary (`us_str_ordinances_83_markets.csv`)

| Column | Type | Description |
| --- | --- | --- |
| `slug` | `string` | Unique kebab-case jurisdiction identifier (e.g., `south-lake-tahoe-ca`). |
| `name` | `string` | Official legal jurisdiction name distinguishing city, town/township, or unincorporated county. |
| `state` | `string` | 2-letter uppercase US state code. |
| `region` | `string` | Market/geographic cluster (e.g., `Lake Tahoe`, `Smoky Mountains`, `Florida Keys`). |
| `jurisdiction_type` | `enum` | `incorporated_city`, `mcd_town` (active MCD, `FUNCSTAT=A`), or `unincorporated_county`. |
| `state_fips` | `string` | 2-digit US Census State FIPS code (zero-padded). |
| `county_fips` | `string` | 3-digit US Census County FIPS code (zero-padded). |
| `place_fips` | `string \| null` | 5-digit US Census Incorporated Place FIPS code (`incorporated_city` records). |
| `cousub_fips` | `string \| null` | 5-digit US Census County Subdivision FIPS code (`mcd_town` records). |
| `owner_occupied_legal` | `enum` | Legality tier for hosted / owner-occupied STRs: `legal_open`, `legal_capped_waitlist`, `zoning_restricted`, or `banned`. |
| `investor_non_owner_occupied_legal` | `enum` | Legality tier for non-owner-occupied / whole-home investor STRs (`legal_open`, `legal_capped_waitlist`, `zoning_restricted`, `banned`). |
| `permit_cap` | `integer \| null` | Numeric cap on STR permits where a hard numerical cap exists; `null` if uncapped or percentage/zone-based. |
| `waitlist_status` | `enum` | `open`, `waitlist_active`, `lottery`, `closed_banned`, or `no_permit_required`. |
| `buffer_distance_ft` | `integer \| null` | Minimum spacing distance in feet between non-hosted STR parcels, if codified. |
| `permit_transferable_on_sale` | `boolean \| null` | Whether an active STR permit transfers to the buyer upon property sale. |
| `mtr_30_day_legal` | `boolean` | Whether medium-term rentals (30+ or 31+ consecutive nights) are generally exempt from the STR permit cap. |
| `min_stay_exempt_nights` | `integer` | Minimum consecutive stay length (nights) exempt from the municipal STR ordinance. |
| `tot_tax_pct` | `number \| null` | Combined transient occupancy / lodging tax rate (%) reported for the jurisdiction. |
| `airbnb_auto_remits_tot` | `boolean \| null` | Whether Airbnb automatically collects and remits local lodging tax in this jurisdiction. |
| `annual_permit_fee_usd` | `number \| null` | Annual STR permit or registration fee in USD, where published. |
| `ordinance_citation` | `string` | Primary municipal or county code chapter/section citation. |
| `official_source_url` | `string` | Verified primary-source `.gov` portal or official municipal codifier URL. |
| `official_waitlist_url` | `string \| null` | Verified official municipal waitlist or lottery portal URL where published (`null` otherwise). |
| `official_zoning_map_url` | `string \| null` | Verified official municipal/ArcGIS STR zoning or eligibility map URL where published (`null` otherwise). |
| `verified_at` | `string` | ISO-8601 UTC timestamp of the last primary-source verification. |
| `zoning_districts_summary` | `string` | Summary of permitted and prohibited zoning districts for STR operation. |
| `occupancy_limit_formula` | `string` | Codified guest occupancy limit formula (e.g., per-bedroom caps, daytime vs. overnight limits). |
| `minimum_stay_nights` | `string` | Minimum night stay requirements or frequency caps (e.g., 14-day or 28-day rules). |
| `local_contact_requirement` | `string` | 24/7 local contact radius and response-time mandate. |
| `fine_schedule_summary` | `string` | Administrative citation and penalty schedule for unpermitted operation or violations. |

The JSON file (`data/us_str_ordinances_83_markets.json`) additionally includes `mailing_city_trap_note`, `cap_details`, `parking_rule_summary`, `investor_traps`, `last_major_change`, `renewal_and_revocation_rules`, and `primary_code_excerpts`.

## Methodology

1. **Primary Sources Only:** Every record is grounded in an official `.gov` agency portal or contracted municipal codifier (Municode, eCode360, American Legal, Code Publishing). Secondary blogs, forums, and commercial STR aggregators are excluded.
2. **US Census TIGER/Line Boundary Separation:** USPS mailing cities frequently cross municipal and county boundaries (for example, `96150` addresses straddle the City of South Lake Tahoe and Unincorporated El Dorado County). Each record carries explicit Census FIPS identifiers so downstream pipelines can join cleanly against TIGER/Line shapefiles or the US Census Geocoder.
3. **Deterministic Validation:** All records pass automated schema validation checking FIPS formats, legality enum constraints, primary-source URL allowlists, and required compliance fields.

## Quickstart

### Python (`pandas`)

```python
import pandas as pd

df = pd.read_csv(
    "data/us_str_ordinances_83_markets.csv",
    dtype={"state_fips": str, "county_fips": str, "place_fips": str, "cousub_fips": str},
)
print(df[["slug", "state", "investor_non_owner_occupied_legal", "permit_cap", "waitlist_status"]].head(10))
```

### Live Zero-Auth API (`curl`)

```bash
curl -sS "https://strpermitindex.com/api/v1/check?slug=south-lake-tahoe-ca&format=compact"
```

### Hosted Streamable HTTP MCP (`POST /mcp`)

```bash
curl -sS -X POST https://strpermitindex.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_str_verdict","arguments":{"slug":"south-lake-tahoe-ca","format":"compact"}}}'
```

### Node.js / TypeScript

```ts
async function main(): Promise<void> {
  const res = await fetch("https://strpermitindex.com/mcp", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      jsonrpc: "2.0",
      id: 1,
      method: "tools/list",
    }),
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  const data: unknown = await res.json();
  console.log(JSON.stringify(data, null, 2));
}

main().catch(console.error);
```

## Mandatory Legal & Non-HOA Disclaimer

> **Municipal ordinance data only — does not verify private HOA/CC&R restrictions and does not constitute legal advice.**
>
> SpecVerify Media is an independent data and research publisher, not a law firm. Municipal or county STR legality never overrides private HOA bylaws, condominium rules, CC&Rs, deed restrictions, mortgage covenants, or lease agreements. Always verify parcel-level eligibility with local planning departments, your HOA/title company, and a licensed real estate attorney before closing.

## Attribution & Citation

Published by **SpecVerify Media** under **CC-BY-4.0**. If you use this dataset in research, applications, or AI agents, please attribute:

- **STR Permit Index:** [https://strpermitindex.com](https://strpermitindex.com)
- **SpecVerify MCP Server:** [https://github.com/akashdesai-personal/specverify-mcp](https://github.com/akashdesai-personal/specverify-mcp)
