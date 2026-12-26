# EU & Italy Business APIs — examples

Eight small, focused APIs for European business data validation, available on RapidAPI.
Free tier: 500 requests/month on every API. Get your key by subscribing on RapidAPI,
then send it as the `x-rapidapi-key` header together with the API host
(`x-rapidapi-host`). One key works for all eight APIs.

**Showcase page:** https://blank1989.github.io/ — all APIs, MCP servers and links in one place.

| API | What it does | RapidAPI |
|---|---|---|
| EU Compliance API | VAT (VIES) + IBAN validation in one API | https://rapidapi.com/bianchiniluka/api/eu-compliance-api |
| IBAN Validator | SEPA IBAN format, checksum and parsing | https://rapidapi.com/bianchiniluka/api/iban-validator8 |
| EU VAT Validator VIES | Real-time EU VAT check via VIES, 27 countries | https://rapidapi.com/bianchiniluka/api/eu-vat-validator-vies |
| Italian Fiscal Code Decoder | Decode/validate codice fiscale | https://rapidapi.com/bianchiniluka/api/italian-fiscal-code-decoder |
| EU Working Days & Holidays | Working days and holidays for IT, DE, FR, ES | https://rapidapi.com/bianchiniluka/api/eu-working-days-holidays |
| Italy PA E-Invoicing Directory API | Codice Univoco Ufficio + PEC of 56,000+ Italian PA offices (official IPA data) | https://rapidapi.com/bianchiniluka/api/italy-pa-e-invoicing-directory-api |
| Italy Fuel Prices API | Daily fuel prices per gas station in Italy (official MIMIT open data) | https://rapidapi.com/bianchiniluka/api/italy-fuel-prices-api |
| Italy/EU Late Payment Interest API | Statutory late-payment interest on commercial invoices (D.Lgs. 231/2002, ECB + 8) | https://rapidapi.com/bianchiniluka/api/italy-eu-late-payment-interest-api |

> **Parameter shapes differ by API** — this is the most common integration mistake:
> the EU Compliance bundle takes `country=IT&vat=00743110157` (VAT number *without*
> prefix, parameter name `vat`), the standalone VIES API takes `vat=IT00743110157`
> (prefix *included*), and the fiscal-code API takes `cf=`.

## Try them in Postman

Public collection with ready-to-run examples for all eight APIs:
https://www.postman.com/eu-italy-business-apis/eu-italy-business-apis/collection/2lz25ci/eu-italy-business-apis-by-luca-bianchini

Fork the collection, set the `rapidapiKey` variable to your free RapidAPI key
(never commit a real key), and run an example.

## Use them from AI agents (MCP)

All eight APIs are also available as nine read-only tools for AI agents:

- **Remote MCP server (free, no login, no API key)** — add this Streamable HTTP
  endpoint as a remote MCP server / connector in ChatGPT, Claude, Cursor or
  Claude Code (fair-use limits: 50 tool calls/day per IP):

  ```
  https://eu-italy-business-mcp-remote.bianchini-luka.workers.dev/mcp
  ```

- **Local MCP server (npm)** — [eu-italy-business-mcp](https://www.npmjs.com/package/eu-italy-business-mcp)
  ([source](https://github.com/Blank1989/eu-italy-business-mcp)), backed by the
  RapidAPI listings above:

  ```bash
  RAPIDAPI_KEY=your-rapidapi-key npx -y eu-italy-business-mcp
  ```

Articles: https://dev.to/luca_bianchini_515fc277c5

## EU Compliance API

Host: `eu-compliance-api.p.rapidapi.com`

### Check a VAT number on VIES (live, with company name and address)

The `vat` parameter is the number **without** the country prefix; the country
goes in its own `country` parameter.

```bash
curl "https://eu-compliance-api.p.rapidapi.com/v1/vat/lookup?country=IT&vat=00743110157" \
  -H "x-rapidapi-host: eu-compliance-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

```javascript
const res = await fetch(
  "https://eu-compliance-api.p.rapidapi.com/v1/vat/lookup?country=IT&vat=00743110157",
  { headers: {
      "x-rapidapi-host": "eu-compliance-api.p.rapidapi.com",
      "x-rapidapi-key": process.env.RAPIDAPI_KEY,
  }});
const data = await res.json();
// { valid, country, number, name, address, viesAvailable, cached }
```

```python
import os, requests
r = requests.get(
    "https://eu-compliance-api.p.rapidapi.com/v1/vat/lookup",
    params={"country": "IT", "vat": "00743110157"},
    headers={"x-rapidapi-host": "eu-compliance-api.p.rapidapi.com",
             "x-rapidapi-key": os.environ["RAPIDAPI_KEY"]},
)
print(r.json())
```

### Validate VAT format offline (instant, all 27 EU countries)

```bash
curl "https://eu-compliance-api.p.rapidapi.com/v1/vat/validate?country=IT&vat=00743110157" \
  -H "x-rapidapi-host: eu-compliance-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
# { valid, country, number, formatValid, checksumValid, errors[] }
```

### List supported VAT countries

```bash
curl "https://eu-compliance-api.p.rapidapi.com/v1/vat/countries" \
  -H "x-rapidapi-host: eu-compliance-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

### Validate an IBAN (SEPA, mod-97 checksum)

```bash
curl -X POST "https://eu-compliance-api.p.rapidapi.com/v1/iban/validate" \
  -H "Content-Type: application/json" \
  -H "x-rapidapi-host: eu-compliance-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY" \
  -d '{"iban":"IT60X0542811101000000123456"}'
# { valid, iban, formatted, country, countryName, checkDigits,
#   bankCode, branchCode, accountNumber, errors[] }
```

## IBAN Validator

Host: `iban-validator8.p.rapidapi.com`

```bash
# Quick validity check
curl "https://iban-validator8.p.rapidapi.com/check?iban=IT60X0542811101000000123456" \
  -H "x-rapidapi-host: iban-validator8.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"

# Parse IBAN components (country, check digits, bank/branch/account)
curl "https://iban-validator8.p.rapidapi.com/parse?iban=IT60X0542811101000000123456" \
  -H "x-rapidapi-host: iban-validator8.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"

# Supported SEPA countries and IBAN lengths
curl "https://iban-validator8.p.rapidapi.com/countries" \
  -H "x-rapidapi-host: iban-validator8.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

## EU VAT Validator VIES

Host: `eu-vat-validator-vies.p.rapidapi.com`

Here `vat` is the **full** VAT number **including** the country prefix
(unlike the EU Compliance bundle above).

```bash
curl "https://eu-vat-validator-vies.p.rapidapi.com/check?vat=IT00743110157" \
  -H "x-rapidapi-host: eu-vat-validator-vies.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

## Italian Fiscal Code Decoder

Host: `italian-fiscal-code-decoder.p.rapidapi.com`

The parameter is `cf`, not `code`.

```bash
curl "https://italian-fiscal-code-decoder.p.rapidapi.com/decode?cf=RSSMRA80A01H501U" \
  -H "x-rapidapi-host: italian-fiscal-code-decoder.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
# Returns date/place of birth, gender and checksum validity
```

## EU Working Days & Holidays

Host: `eu-working-days-holidays.p.rapidapi.com` — coverage: Italy, Germany, France, Spain.

```bash
# National holidays for a year
curl "https://eu-working-days-holidays.p.rapidapi.com/holidays?country=IT&year=2026" \
  -H "x-rapidapi-host: eu-working-days-holidays.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"

# Working days in a period
curl "https://eu-working-days-holidays.p.rapidapi.com/workdays?from=2026-01-01&to=2026-01-31&country=IT" \
  -H "x-rapidapi-host: eu-working-days-holidays.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

## Italy PA E-Invoicing Directory API

Host: `italy-pa-e-invoicing-directory-api.p.rapidapi.com`

Find the Codice Univoco Ufficio / Codice IPA and PEC of Italian public
administrations before issuing a FatturaPA, from official IPA open data
(AgID, CC BY 4.0).

```bash
# Search by name
curl "https://italy-pa-e-invoicing-directory-api.p.rapidapi.com/search?q=comune%20di%20legnago&limit=5" \
  -H "x-rapidapi-host: italy-pa-e-invoicing-directory-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"

# Search by tax code, Codice IPA or Codice Univoco Ufficio
curl "https://italy-pa-e-invoicing-directory-api.p.rapidapi.com/search?taxCode=00597030238" \
  -H "x-rapidapi-host: italy-pa-e-invoicing-directory-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
curl "https://italy-pa-e-invoicing-directory-api.p.rapidapi.com/search?ipaCode=c_e512" \
  -H "x-rapidapi-host: italy-pa-e-invoicing-directory-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
curl "https://italy-pa-e-invoicing-directory-api.p.rapidapi.com/search?officeCode=UF8XF6" \
  -H "x-rapidapi-host: italy-pa-e-invoicing-directory-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"

# Office detail, all offices of an entity, validate a recipient code
curl "https://italy-pa-e-invoicing-directory-api.p.rapidapi.com/office/UF8XF6" \
  -H "x-rapidapi-host: italy-pa-e-invoicing-directory-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
curl "https://italy-pa-e-invoicing-directory-api.p.rapidapi.com/entity/c_e512" \
  -H "x-rapidapi-host: italy-pa-e-invoicing-directory-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
curl "https://italy-pa-e-invoicing-directory-api.p.rapidapi.com/validate/UF8XF6" \
  -H "x-rapidapi-host: italy-pa-e-invoicing-directory-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

## Italy Fuel Prices API

Host: `italy-fuel-prices-api.p.rapidapi.com`

Cheapest petrol/diesel/LPG/methane/HVO per station in Italy from official
MIMIT open data (IODL 2.0), updated daily. Prices are those in force at 08:00
the day before publication, communicated by station operators — not real-time.

```bash
# Cheapest self-service diesel within 15 km of a point
curl "https://italy-fuel-prices-api.p.rapidapi.com/nearby?lat=45.19&lon=11.31&radius=15&fuel=diesel&self=1&sort=price&limit=5" \
  -H "x-rapidapi-host: italy-fuel-prices-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"

# Stations in a city
curl "https://italy-fuel-prices-api.p.rapidapi.com/search?city=Legnago&fuel=diesel&self=1" \
  -H "x-rapidapi-host: italy-fuel-prices-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"

# Average prices (province or national)
curl "https://italy-fuel-prices-api.p.rapidapi.com/averages?province=VR" \
  -H "x-rapidapi-host: italy-fuel-prices-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

## Italy/EU Late Payment Interest API

Host: `italy-eu-late-payment-interest-api.p.rapidapi.com`

Statutory late-payment interest on commercial invoices (D.Lgs. 231/2002 /
EU Directive 2011/7/EU): ECB reference rate + 8 points, split by half-year,
plus the €40 fixed recovery sum. Add `agriFood=true` for the +12 rate
(agri-food supply chain).

```bash
# Interest for a late-paid invoice
# Example: €10,000 due 2026-09-15, paid 2026-10-30
#          -> €128.22 interest + €40 recovery = €10,168.22 total due
curl "https://italy-eu-late-payment-interest-api.p.rapidapi.com/calculate?amount=10000&dueDate=2026-09-15&paidDate=2026-10-30" \
  -H "x-rapidapi-host: italy-eu-late-payment-interest-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"

# Statutory payment due date from invoice date and terms
curl "https://italy-eu-late-payment-interest-api.p.rapidapi.com/due-date?invoiceDate=2026-12-01&termsDays=30&endOfMonth=true" \
  -H "x-rapidapi-host: italy-eu-late-payment-interest-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"

# Half-yearly ECB reference rates and late-payment rates
curl "https://italy-eu-late-payment-interest-api.p.rapidapi.com/rates" \
  -H "x-rapidapi-host: italy-eu-late-payment-interest-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

## n8n template

`n8n-template-vat-iban-check.json` in this repo is an importable n8n workflow
that validates an EU VAT number and an IBAN before invoicing, using the
EU Compliance API.

## Pricing

Every API has a free tier with 500 requests/month. Paid plans start at
$9/month on most single APIs; see each RapidAPI page for exact plans and quotas.

## Data sources

- VAT checks go to the official EU **VIES** service; availability depends on
  each member state's registry.
- PA directory data: official **IPA** open data (Agenzia per l'Italia
  Digitale), CC BY 4.0.
- Fuel prices: official **MIMIT** open data (IODL 2.0), updated daily;
  prices in force at 08:00 the day before publication, not real-time.
