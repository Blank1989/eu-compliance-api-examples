# EU Compliance APIs — examples

Seven small, focused APIs for European business data validation, available on RapidAPI.
Free tier: 500 requests/month on every API. Get your key by subscribing on RapidAPI,
then send it as the `x-rapidapi-key` header together with the API host.

| API | What it does | RapidAPI |
|---|---|---|
| EU Compliance API | VAT (VIES) + IBAN validation in one API | https://rapidapi.com/bianchiniluka/api/eu-compliance-api |
| IBAN Validator | SEPA IBAN format, checksum and parsing | https://rapidapi.com/bianchiniluka/api/iban-validator8 |
| EU VAT Validator VIES | Real-time EU VAT check via VIES, 27 countries | https://rapidapi.com/bianchiniluka/api/eu-vat-validator-vies |
| Italian Fiscal Code Decoder | Decode/validate codice fiscale | https://rapidapi.com/bianchiniluka/api/italian-fiscal-code-decoder |
| EU Working Days & Holidays | Working days and holidays for IT, DE, FR, ES | https://rapidapi.com/bianchiniluka/api/eu-working-days-holidays |
| Italy PA E-Invoicing Directory API | Codice Univoco Ufficio + PEC of 56,000+ Italian PA offices (official IPA data) | https://rapidapi.com/bianchiniluka/api/italy-pa-e-invoicing-directory-api |
| Italy Fuel Prices API | Daily fuel prices per gas station in Italy (official MIMIT open data) | https://rapidapi.com/bianchiniluka/api/italy-fuel-prices-api |

## Try them in Postman

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/60978632-7993791f-7735-4195-8356-6d8f91ab994d?action=collection%2Ffork&collection-url=entityId%3D60978632-7993791f-7735-4195-8356-6d8f91ab994d%26entityType%3Dcollection%26workspaceId%3D3360d10e-cc4a-4f10-9c0a-2e5c838d5239)

Public workspace with a ready-to-run collection for all seven APIs (25 example requests):
https://www.postman.com/eu-italy-business-apis/eu-italy-business-apis/overview
Fork the collection, set the `rapidapiKey` variable to your free RapidAPI key, and run an example.

## Use them from AI agents (MCP)

All seven APIs are also available as tools for AI agents via the
[eu-italy-business-mcp](https://github.com/Blank1989/eu-italy-business-mcp) MCP server:
`npx -y eu-italy-business-mcp` with your `RAPIDAPI_KEY`.

## EU Compliance API

Host: `eu-compliance-api.p.rapidapi.com`

### Check a VAT number on VIES (live, with company name and address)

```bash
curl "https://eu-compliance-api.p.rapidapi.com/v1/vat/lookup?country=IT&number=01234567890" \
  -H "x-rapidapi-host: eu-compliance-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

```javascript
const res = await fetch(
  "https://eu-compliance-api.p.rapidapi.com/v1/vat/lookup?country=IT&number=01234567890",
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
    params={"country": "IT", "number": "01234567890"},
    headers={"x-rapidapi-host": "eu-compliance-api.p.rapidapi.com",
             "x-rapidapi-key": os.environ["RAPIDAPI_KEY"]},
)
print(r.json())
```

### Validate VAT format offline (instant, all 27 EU countries)

```bash
curl "https://eu-compliance-api.p.rapidapi.com/v1/vat/validate?country=IT&number=01234567890" \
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

```bash
curl "https://eu-vat-validator-vies.p.rapidapi.com/check?country=IT&vat=01234567890" \
  -H "x-rapidapi-host: eu-vat-validator-vies.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

## Italian Fiscal Code Decoder

Host: `italian-fiscal-code-decoder.p.rapidapi.com`

```bash
curl "https://italian-fiscal-code-decoder.p.rapidapi.com/decode?code=RSSMRA80A01H501U" \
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

## Pricing

Every API has a free tier with 500 requests/month. Paid plans start at $9/month
(single APIs) and $19/month (EU Compliance bundle). See each RapidAPI page for details.


## New APIs

### Italy PA E-Invoicing Directory API

Find the Codice Univoco Ufficio / Codice IPA and PEC of Italian public administrations before issuing a FatturaPA.

RapidAPI: https://rapidapi.com/bianchiniluka/api/italy-pa-e-invoicing-directory-api — Free tier: 500 requests/month.

```bash
curl "https://italy-pa-e-invoicing-directory-api.p.rapidapi.com/search?q=comune%20di%20legnago" \
  -H "x-rapidapi-host: italy-pa-e-invoicing-directory-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

### Italy Fuel Prices API

Cheapest petrol/diesel/LPG/methane/HVO per station in Italy from official MIMIT open data.

RapidAPI: https://rapidapi.com/bianchiniluka/api/italy-fuel-prices-api — Free tier: 500 requests/month.

```bash
curl "https://italy-fuel-prices-api.p.rapidapi.com/nearby?lat=45.19&lon=11.31&radius=15&fuel=diesel&self=1" \
  -H "x-rapidapi-host: italy-fuel-prices-api.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```
