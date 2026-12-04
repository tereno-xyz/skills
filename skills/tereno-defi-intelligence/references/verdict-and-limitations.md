# Interpreting Verdicts, Limitations & Staleness

Every Tereno capability returns a bounded, deterministic decision contract:

```txt
verdict (allow | review | block)
+ reasonCodes[]
+ evidence
+ limitations[]
+ validUntilBlock / expiresAt
+ artifactId (sha256:...) + receipt
```

## 1. Policy Branching Rules

- **`block`**: Treat as a hard stop by default. Do not execute the transaction or bet unless the human operator explicitly overrides after inspecting `reasonCodes` and `evidence`.
- **`review`**: Do not auto-execute blindly. Inspect *why* it triggered:
  - `UPGRADEABLE_PROXY` (`contract.guard`): acceptable for known canonical proxies (e.g., Base `L2StandardBridge`, USDC), high risk for unknown vaults/tokens.
  - `EMERGENCY_CLAUSE_DETECTED` or `CROSS_VENUE_RULE_DIVERGENCE` (`prediction.evidence`): inspect the exact clause (`early_close_clause`, `50_50_fallback`, CFTC vs UMA divergence) before sizing a position or arb leg.
  - `SANCTIONS_INCOMPLETE_MANDATORY_SOURCES` (`entity.evidence`): mandatory OFAC/UK/EU/UN source was missing or >24h stale. **Never treat incomplete sanctions screening as clear.**
- **`allow`**: Signals no blocking condition was detected **within the declared scope and `limitations`**. It is never a full smart-contract audit or financial guarantee.

## 2. Separating Facts from Policy (`entity.evidence`)

`entity.evidence` intentionally separates:
- **`factualAssessment`**: primary-source registry facts (GLEIF LEI status, SEC CIK/filings, corporate relations, RDAP flags, live venue markets).
- **`policyAssessment`**: conservative operational gate (reflecting sanctions completeness, contradictions across units, or resolution ambiguity).

Always check both fields and keep corporate relations (`direct_parent`, `subsidiary`, `affiliated_foundation`) distinct from same-entity aliases.

## 3. Detecting Stale Evidence

- Check `validUntilBlock` (for onchain guards) and `expiresAt` (for off-chain evidence) immediately before signing any execution transaction.
- Typical validity windows:
  - `contract.guard`: ~10s (full state) / 24h (bytecode fingerprint durable half)
  - `token.launch.guard`: ~12s (full exit sim) / 7d (launch profile durable half)
  - `token.holders.guard`: ~15m
  - `prediction.evidence` & `entity.evidence`: ~30m (entity Context Graph units up to 24h–7d)
- If the block or timestamp has passed, treat the prior verdict as expired context and re-verify before committing capital.
