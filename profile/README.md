# ZL Lookup

ZL Lookup offers Zalo registration checks and asynchronous profile reports for phone numbers.

[**Website**](https://zllookup.com) · [**API documentation**](https://zllookup.com/api-docs) · [**Pricing**](https://zllookup.com/pricing) · [**Get an API key**](https://zllookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=zllookup_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Guide | Service code | How results arrive |
|---|---|---|
| [Registration](https://github.com/zllookup/zalo-number-checker-api) | `zalo` | `POST /api/v1/check` or `POST /api/v1/batch-check` returns results directly. |
| [Bulk registration](https://github.com/zllookup/zalo-number-checker-api) | `zalo_batch` | A task ID followed by a registration CSV. |
| [Profile report](https://github.com/zllookup/zalo-bulk-profile-api) | `zalo_profile_batch` | A task ID followed by a CSV with optional profile fields. |

## Website and API limits

The [registration page](https://zllookup.com/products/zalo) accepts up to 500 pasted numbers. The synchronous API returns one result or an ordered list of 1–100 results. In a list, `exists: false` means the item is unresolved. Read `registered` only when `exists` is true.

Use `POST /api/v1/bulk-tasks` for asynchronous work. Each task accepts 1–500,000 numbers from one country. The minimum charge covers 500 entries when there are billable results. Include the country calling code in each number. For multipart uploads, put `country` before `file`. For JSON, include `service_type`, `country` and an `identifiers` array. The bundled clients demonstrate file uploads.

Save `data.id`. While `data.preparing` is true, the total may change. Wait 30 seconds between checks of `GET /api/v1/bulk-tasks/{id}`. Download `data.result_url` when `data.status` is `success`.

API base URL: `https://api.zllookup.com`. Authenticate with `X-API-Key`. See the [MCP reference](https://zllookup.com/mcp-docs) for synchronous registration checks.

Registration does not establish identity, consent or message delivery.

[Technical articles and discussions](https://github.com/zllookup/zllookup-resources)

*Last reviewed: 2026-12-14.*
