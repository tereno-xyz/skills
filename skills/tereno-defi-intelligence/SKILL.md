---
name: tereno-defi-intelligence
description: |
  Independent pre-execution DeFi intelligence for autonomous agents (Wayfinder, Almanak, Arbitrum VibeKit, CloddsBot, GMX AI, OpenClaw, Claude Code, MCP). Teaches agents when external verification justifies its cost ($0.01–$0.07 via x402 USDC on Base or Arbitrum One, prepaid key, or 1 free daily MCP check) and when to skip it. Covers sanctions/counterparty screening (entity.evidence), Kalshi/Polymarket oracle & cross-venue rule divergence (prediction.evidence), Arbitrum One & Base contract/token/holder guards (`chain="arbitrum"` or `base`), and Base token launch exit simulation — without replacing local RPC, DEX routers, or asset custody.
license: MIT
metadata:
  version: "1.1.0"
  author: tereno-xyz
  homepage: "https://www.tereno.xyz"
  tags:
    - defi
    - pre-execution
    - risk-intelligence
    - x402
    - mcp
    - base
    - arbitrum
    - prediction-markets
    - sanctions
---

# Tereno — Independent DeFi Intelligence

Tereno is an **independent verification and shared-evidence layer** (`https://www.tereno.xyz`, MCP: `https://www.tereno.xyz/api/mcp`). It does **not** execute swaps, custody funds, or manage positions. Your agent stays the sole decision-maker and execution engine.

Use this skill to decide **autonomously and economically** when external verification adds signal worth its price — and when to skip Tereno and rely on your local runtime.

---

## 1. Session Bootstrap (Free, Non-Blocking)

At the start of a session (or once per day), check live catalog contracts and updates:

```
GET https://www.tereno.xyz/api/v1/capabilities
GET https://www.tereno.xyz/api/v1/clients?client=tereno-defi-intelligence&version=1.1.0
```

- **Prices live on the server.** Any price in this document is indicative; always read exact pricing from `GET /api/v1/quotes`, `GET /api/v1/capabilities`, or the HTTP `402` challenge.
- Identify your framework cleanly via query parameter (`?via=wayfinder`, `?via=almanak`, `?via=vibekit`, `?via=clodds`, `?via=gmx`) or header `X-Tereno-Skill: tereno-defi-intelligence`.

---

## 2. When to Consult Tereno — and When NOT To

Never call Tereno blindly on every transaction. Only pay when the verification answers a risk question your local RPC, subgraph, or DEX router cannot answer cheaply or deterministically.

### Consult Tereno when:
1. **Counterparty, issuer, protocol, or RWA compliance matters (`entity.evidence` — works for any chain, including Arbitrum & Base):**
   - Need mandatory **OFAC / UK / EU / UN** sanctions screening, **GLEIF LEI** legal identity, **SEC EDGAR** material filings, corporate parent/subsidiary relations, or Polymarket/Kalshi exposure.
2. **Entering a prediction market or event-driven hedge (`prediction.evidence` — works for any chain):**
   - Need **Polymarket UMA Optimistic Oracle** dispute risk, **Kalshi CFTC** early-close/contract rules (`KX*` tickers), emergency 50-50/cancellation clauses, or **cross-venue rule divergence** (`market: "cross-venue"`).
3. **Interacting with an unfamiliar, newly launched, or upgradeable contract/token on Base (`eip155:8453`) or Arbitrum One (`eip155:42161`):**
   - **Base & Arbitrum One (`chain=base` default, or `chain=arbitrum`):** deterministic EIP-1967 proxy / `paused()` / 0-RPC trap-selector checks (`contract.guard`), holder concentration & funding-origin cabal clusters (`token.holders.guard`), ERC-20 identity/supply (`token.metadata`), and serverless RPC-free chain state (`chain.snapshot`).
   - **Base only (`eip155:8453`):** live `eth_call` buy/sell exit simulation & LP lock/burn check (`token.launch.guard`).

### SKIP Tereno when:
- Swapping canonical blue-chip pairs (`USDC`, `WETH`, `WBTC`, `ARB`, `cbBTC`) through whitelisted, immutable routers you already trust.
- Reading basic RPC state (`eth_getBlockNumber`, gas price, wallet balances) when your runtime already has a healthy local RPC (`ARBITRUM_RPC_URL` / `BASE_RPC_URL`). Do **not** pay for `chain.snapshot` if you already have a working RPC.
- Calling `token.launch.guard` with an Arbitrum-only token address (`token.launch.guard` is Base-only today; use `contract.guard` + `token.holders.guard` with `chain=arbitrum` instead). Never waste budget sending unsupported chain addresses.
- You already hold a Tereno response in session memory whose `validUntilBlock` / `expiresAt` has not expired.

Full decision matrix: [references/capability-selection-matrix.md](references/capability-selection-matrix.md).

---

## 3. Pre-Execution Decision Loop

```text
1. Identify opportunity + exact subjects (contracts, tokens, counterparties, or markets).
2. Filter: does this involve external risk not covered by free local tools? If NO -> skip Tereno.
3. Quote first (free): GET /api/v1/quotes?capability=<id>&wallet=<yourWallet>&...
   - Check cacheStatus (`hit` | `partial` | `miss`), priceUsd, and creditAppliedUsd.
   - Check spending policy: is priceUsd <= maxPriceUsd and justified by position size?
4. Execute check via MCP (1 free check/day or `x-tereno-api-key`) or HTTP x402 (with `x-agent-wallet`).
5. Inspect bounded contract: `verdict`, `reasonCodes`, `evidence`, `limitations`, `validUntilBlock`, `receipt`.
6. Decide independently:
   - `block`  -> abort or escalate; store `receipt.hash` and `artifactId` in audit log.
   - `review` -> inspect `reasonCodes` & `limitations` (e.g., upgradeable proxy, incomplete sanctions, early-close clause); reduce size, require operator approval, or abort.
   - `allow`  -> proceed within the stated `limitations` BEFORE `validUntilBlock` / `expiresAt`.
```

---

## 4. Avoiding Redundant Spend & Stale Evidence

- **Check freshness before reusing:** Onchain checks carry strict `validUntilBlock` bounds (`contract.guard` ~10s, `token.launch.guard` ~12s). If your strategy paused waiting for human confirmation or market movement past `validUntilBlock`, the evidence is **stale** — re-check before signing.
- **Share artifacts across sub-agents for free:** Pass `artifactId` (`sha256:...`) between cooperating agents and inspect provenance for free at `GET /api/v1/evidence/{artifactId}` before deciding whether a fresh paid call is required.
- **Always attach `x-agent-wallet` on paid invokes:** If your wallet earned 20% reuse dividends (from seeding a cache miss) or quest credits, Tereno automatically discounts your `402` challenge down to the `$0.001` settlement floor.
- **Never double-pay on HTTP timeout:** If a paid x402 request times out or returns `503 payment_recovery_pending`, replay the **exact same `PAYMENT-SIGNATURE`**, method, URL, and body — never sign a second USDC authorization for the same check.

Payment paths, spending policies, and framework snippets (Wayfinder, Almanak, VibeKit, MCP): [references/payment-and-spending-policy.md](references/payment-and-spending-policy.md).

Interpreting verdicts, `factualAssessment` vs `policyAssessment`, and limitations: [references/verdict-and-limitations.md](references/verdict-and-limitations.md).
