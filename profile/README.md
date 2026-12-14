# CaliperStack

**Backend Systems, Data Pipelines & EU Product Data Tooling**

Async-first software engineering studio focused on Node.js, TypeScript, PostgreSQL, and EU product-data tooling.

## Public Code & Verified Quickstart

| Artifact | Purpose | License / Access |
| :--- | :--- | :--- |
| [`esprpass-dpp-validator`](https://github.com/caliperstack/esprpass-dpp-validator) | Zero-dependency GS1 Digital Link URI, GTIN-14 Mod-10 checksum, and structured EU product-passport payload validator (`Node.js >= 18`, `2/2` `node --test` passing) | MIT (Public) |
| [`ESPRPass`](https://esprpass.com/en/) | Hosted EU Digital Product Passport & Machinery 2027 QR platform with interactive [readiness checker](https://esprpass.com/en/#readiness-checker) and [live demo](https://esprpass.com/en/demo/) | Own SaaS Product |

Verify [`esprpass-dpp-validator`](https://github.com/caliperstack/esprpass-dpp-validator) locally with zero external dependencies:

```bash
git clone https://github.com/caliperstack/esprpass-dpp-validator.git
cd esprpass-dpp-validator
npm test
node bin/cli.mjs --gtin 05601234567892
# {"gtin14":"05601234567892","valid":true}
```

Supported payload checks in `esprpass-dpp-validator`:
- **GS1 Digital Link & Identifiers:** GTIN-14 Mod-10 check-digit validation, AI `01`/`10`/`21` path builder and parser.
- **Structured Field Checks:** Required-field and PII-guard checks mapped to Machinery `(EU) 2023/1230`, Battery `(EU) 2023/1542`, Construction Products `(EU) 2024/3110`, and ESPR `(EU) 2024/1781` readiness templates.

*Disclaimer: Technical implementation and structural data-schema tooling only; not legal advice or an accredited EU conformity assessment.*

## Engineering Services ([caliperstack.com](https://caliperstack.com))

- **Production Hardening for Node.js & TypeScript Systems:** Isolating and fixing auth, PostgreSQL/SQLite query, build, and API regressions.
- **Stripe Billing & Webhook Integration:** Idempotent Checkout, Customer Portal, tax ID collection, and database state synchronization.
- **Public-Data ETL & REST APIs:** Deterministic data extraction, deduplication into PostgreSQL/SQLite, and documented OpenAPI 3.1 endpoints.
- **EU Product Data & DPP Implementation Tooling:** GS1 Digital Link resolvers, ISO/IEC 18004 QR generation, and Zebra ZPL II label pipelines.

## Contact

Send the repository or endpoint, current failure, and desired production outcome to `hello@caliperstack.com` (or submit a brief via [caliperstack.com](https://caliperstack.com)) for a written technical scope.
