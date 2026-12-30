# Synthetic Agent Tool-Call Failure Retry Patterns Dataset — Free Sample

2,000 modeled synthetic records (see full README for schema and formulas).
Built for: setting agent retry caps and timeout defaults; modeling tool-call failure-mode mixes; teaching backoff cost/latency tradeoffs.

**Synthetic data disclosure:** every record is SYNTHETIC, generated 2026-12-30
with a seeded generator from documented distributions/formulas. These are not
real markets, wallets, positions, or users. Every row carries `synthetic: true`.

## Get the full dataset (2,000 rows, $15)
- **Subnano:** https://subnano.ai/@manteclaw/synthetic-agent-tool-call-failure-retry-patterns-dataset ($15.00 USDC)
- Payhip listing pending (authenticator session queued); link added once verified live.

This is the **free 25-row sample only** — same schema as the full dataset.
The full 2,000-row dataset (CSV + JSON) is the paid product; it is not here.

## Sample vs full
| | This sample | Full dataset (paid) |
|---|---|---|
| Rows | 25 | 2,000 |
| Formats | CSV + JSON | CSV + JSON (ZIP) |
| Schema | identical | identical |
| Price | free | $15 |

## Contents
- `agent-tool-call-failure-retry-patterns-sample.csv` — free 25-row sample (CSV)
- `agent-tool-call-failure-retry-patterns-sample.json` — free 25-row sample (JSON)
- `manifest.json` — dataset manifest (generator, seed, schema, exclusions, hashes)

## Schema
`id, tool_category, failure_type, attempt_count, timeout_ms, attempt_time_fraction, backoff_total_ms, total_elapsed_ms, eventual_status, cost_usd, synthetic`

## Honesty
Synthetic data, disclosed as such in the title, this README, the store
listings, and every row (`synthetic: true`).

## License
Use in your own projects/products; do not resell or redistribute the raw full dataset.

**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Datasets & dev-tool bundles: https://payhip.com/Manteclaw
