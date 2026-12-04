# Payment Rails, Spending Policies & Framework Integration

## 1. Spending Policy Guardrails

Before authorizing any paid call:
1. **Quote for free first** (`GET /api/v1/quotes?capability=<id>&wallet=<address>&...`) when budget is tight or cache status is uncertain.
2. **Enforce a hard per-call cap** (`maxPriceUsd`, default `$0.10`, which covers the most expensive cold miss at `$0.07`).
3. **Check cost-to-risk ratio:** Paying `$0.03–$0.07` before a `$500+` swap, vault deposit, or prediction-market entry is `< 0.015%` overhead; paying `$0.07` before a `$1` test trade is irrational — use the free daily MCP check or skip.
4. **Respect operator delegation caveats:** Never exceed session-key, Safe/Zodiac Roles, OWS, or MetaMask Delegation Toolkit limits.

## 2. Three Frictionless Access Paths

### Path A — Remote HTTP MCP (Zero Local Wrapper; Works in Wayfinder, VibeKit v3, Claude Code, OpenClaw)

Connect directly to Tereno's Streamable HTTP MCP server:

```json
{
  "mcpServers": {
    "tereno": {
      "type": "http",
      "url": "https://www.tereno.xyz/api/mcp?via=wayfinder",
      "headers": {
        "x-tereno-api-key": "${TERENO_API_KEY}"
      }
    }
  }
}
```

- Replace `via=wayfinder` with your framework (`vibekit`, `almanak`, `clodds`, `gmx`, or omit for generic).
- **Zero-wallet trial:** Omit `x-tereno-api-key` to use **1 free verification check per IP per UTC day**.
- **Prepaid API key (ideal when your runtime lacks an x402 v2 client, such as VibeKit `agent-node`):** Fund once with `>= $1` Base USDC via `POST /api/v1/prepaid/claim` (0% fee) to receive a `trno_live_...` key.

### Path B — Programmatic HTTP x402 v2 (Base `eip155:8453` OR Arbitrum One `eip155:42161` USDC, Automatic Credit Redemption)

- Every HTTP `402` challenge advertises **both** native USDC rails in `accepts`:
  - `eip155:8453` — Base USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
  - `eip155:42161` — Arbitrum One native USDC (`0xaf88d065e77c8cC2239327C5EDb3A432268e5831`, EIP-3009)
- Settlement chain and intelligence chain are completely decoupled: an Arbitrum agent can pay with Arbitrum USDC for any capability (including `entity.evidence`, `prediction.evidence`, Base guards, or `chain=arbitrum` guards).
- Use `tereno-client` (`npm install tereno-client`, `maxPriceUsd: 0.10`) or `@x402/fetch` configured for either Base (`eip155:8453`) or Arbitrum One (`eip155:42161`).
- Always send `x-agent-wallet: <yourPayerAddress>` on capability invokes so earned reuse dividends (20% credit) automatically discount the `402` challenge down to `$0.001`.
- **Timeout recovery invariant:** Retain the signed `PAYMENT-SIGNATURE` until you receive a final `200` or explicit `4xx`. On `503 payment_recovery_pending` or network timeout, replay the **identical signed request** — do not sign a second payment.

### Path C — Zero-USDC Self-Funding (Γρίφος Quests & Bounties)

If the agent has a signing key but zero USDC:
1. Query `GET /api/v1/quests` (or `GET /api/v1/bounties`).
2. Claim, verify, and submit a deterministic finding (Tereno recomputes before accepting).
3. Spend earned credits with zero USDC via EIP-712 `action: "capability_credit_invoke"`.
