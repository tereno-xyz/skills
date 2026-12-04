# Capability Selection Matrix (DeFi Workflows)

Use this matrix to pick the narrowest capability that actually adds signal beyond free local tools. Verify live prices and supported chains at `GET /api/v1/capabilities`.

| DeFi Workflow | Free Local Alternative | Tereno Capability | Chain Scope Today | Indicative Price (Hit → Miss) | TTL | When Tereno Justifies Its Cost |
|---|---|---|---|---:|---|---|
| **Counterparty / issuer / RWA / stablecoin due diligence** | DefiLlama TVL, manual web search | `entity.evidence` (`POST`) | **Any chain / off-chain** (Arbitrum, Base, Eth) | `$0.01` → `$0.025` partial → `$0.06` | `30m` (units up to `24h–7d`) | Mandatory OFAC/UK/EU/UN sanctions check, GLEIF LEI, SEC EDGAR filings, parent/subsidiary separation, and Polymarket/Kalshi exposure |
| **Prediction market & event-hedge execution** | Gamma API / Kalshi orderbook | `prediction.evidence` (`POST`) | **Any chain / off-chain** (Polymarket, Kalshi, `cross-venue`) | `$0.01` → `$0.02` partial → `$0.05` | `30m` | Auditing UMA Optimistic Oracle dispute risk, Kalshi CFTC early-close clauses, 50-50 emergency fallbacks, and cross-venue rule divergence |
| **New / long-tail token swap entry** | DEX router quote, CoinGecko | `token.launch.guard` (`GET`) | Base (`eip155:8453`) | `$0.02` → `$0.04` partial → `$0.07` | `12s` (profile `7d`) | Live `eth_call` buy+sell exit simulation, LP reserve depth, liquidity lock/burn status, and owner powers |
| **Holder concentration & rug/cabal risk** | Block explorer top holders | `token.holders.guard` (`GET`) | Base (`eip155:8453`) | `$0.01` → `$0.02` partial → `$0.04` | `15m` | Tracing ETH funding-origin graph and deployer-funded Sybil/cabal clusters |
| **Unfamiliar or upgradeable contract interaction** | Static ABI / manual RPC reads | `contract.guard` (`GET`) | Base (`eip155:8453`) | `$0.01` → `$0.02` partial → `$0.03` | `10s` (fingerprint `24h`) | Executable runtime bytecode, EIP-1967 proxy implementation/admin slots, `paused()`, and 0-RPC static trap selector scan |
| **Unknown ERC-20 identity & supply** | 4 sequential RPC calls | `token.metadata` (`GET`) | Base (`eip155:8453`) | `$0.01` → `$0.02` partial → `$0.03` | `10s` (identity `7d`) | Only when the token is not already in your framework's verified token list |
| **Gas / latest block read** | `eth_getBlockByNumber` on local RPC | `chain.snapshot` (`GET`) | Base (`eip155:8453`) | `$0.01` → `$0.02` | `4s` | **Skip** if your agent already has a working RPC provider; use only in RPC-less serverless environments |
