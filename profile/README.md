# ZL Lookup

Zalo registration and profile checks for phone numbers.

[**Website**](https://zllookup.com) · [**API documentation**](https://zllookup.com/api-docs) · [**Pricing**](https://zllookup.com/pricing) · [**Get an API key**](https://zllookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=zllookup_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Repository | Product code | How it runs | Input |
|---|---|---|---|
| **[Zalo registration check](https://github.com/zllookup/zalo-number-checker-api)** | `zalo` | Realtime (single or multi) | phone number (E.164) |
| **[Zalo bulk registration check](https://github.com/zllookup/zalo-number-checker-api)** | `zalo_batch` | Bulk file task | phone number (E.164) |
| **[Zalo Bulk Number Profile](https://github.com/zllookup/zalo-bulk-profile-api)** | `zalo_profile_batch` | Bulk file task | phone number (E.164) |
| [zllookup-resources](https://github.com/zllookup/zllookup-resources) | — | — | Technical notes, guides and announcements |

## Which call to use

All endpoints share one API key (`X-API-Key`), one balance and the base URL `https://api.zllookup.com`.

- **Realtime:** `POST /api/v1/check` for one identifier, or `POST /api/v1/batch-check` for up to 100. The answer comes back in the same response — use it in sign-up forms, CRMs and support tools.
- **Bulk:** `POST /api/v1/bulk-tasks` uploads a `.txt`/`.csv` file and returns a task id; poll `GET /api/v1/bulk-tasks/{id}` and download `result_url` when it succeeds.

Prices are on the [pricing page](https://zllookup.com/pricing); the repositories do not hard-code them.

*Last reviewed: 2026-11-30.*
