> **Status:** Checkpoint #1 Project Proposal locked (2026 Bittensor Global Hackathon — Track 1). **Sprint 1 implementation starts immediately after Checkpoint #1**, with parallel workspaces prepared under `contracts/` (Foundry + Halmos), `cmd/truthdiode/` + `internal/` + `specs/` (static Go node), `sdk/truthdiode-guard/` (3-line Python Root SDK), and `cockpit/` (React/TS SSE UI). See also [`PROPOSAL.md`](./PROPOSAL.md).

# TruthDiode — The Live AI Reliability Bureau
**2026 Bittensor Global Hackathon — Track 1: Build a Subnet (Checkpoint #1 Project Proposal)**

> **One-Sentence Pitch:** TruthDiode is an independent mystery-shopper bureau for decentralized AI—sending real, unannounced live test requests to Bittensor subnets around the globe every minute, financially slashing any auditor caught lying (`60% burn / 40% bounty`), and publishing rate-capped (`<= 2%/hr`) on-chain tail-SLA risk vectors for Root Reborn (`v464`) validators and enterprise AI buyers.

---

## 1. Executive Summary & Track Fit
- **Track:** Track 1 — Build a Subnet (*Specialized data collection & validation + Consensus & economic model improvements*)
- **Target Network:** Bittensor Substrate (SDK v11, Multi-Mechanism) + Subtensor EVM (Testnet Chain ID `945` / Mainnet Chain ID `964`, `solc 0.8.24` + `cancun`)
- **Multi-Subnet Integrations (5 Distinct Live Subnets — +10 Bonus Eligible):**
  1. **SN64 Chutes** — Decentralized GPU LLM inference (`https://llm.chutes.ai/v1/chat/completions`)
  2. **SN4 Targon** — Confidential AI cloud compute & inference (`https://api.targon.com/v1`)
  3. **SN75 Hippius** — Decentralized S3/IPFS storage & Gamma-enabled services (`https://s3.hippius.com`)
  4. **SN22 Desearch** — Decentralized real-time web search & crawling index (`https://www.desearch.ai/`)
  5. **SN19 Blockmachine** — Decentralized multi-chain & Bittensor EVM RPC (`https://rpc.blockmachine.io/`, also used as a live fallback RPC)

---

## 2. Market Relevance & Commercial Potential (15%)

### The Concrete Dec 2026 Market Need
Following Bittensor's **Root Reborn (`v441`/`v464`)** upgrade, `set_root_weights` has been removed from the runtime and Root validators now compete directly on active `swap_basket` / `swap_basket_many` portfolio management (with ~12% NAV concentration caps per subnet). Yet Root validators and enterprise AI buyers are flying blind:
- **Passive dashboards (TaoStats, bittensor.ai)** mirror chain-level price, volume, and self-reported averages—they cannot detect when a subnet's inference or RPC gateway silently collapses at `p99` for real users.
- **Centralized Web2 monitors (Checkly, Datadog Synthetics)** run from predictable cloud IPs that operators easily whitelist, have zero on-chain composability, and pay zero penalty if their feed is bribed or gamed.

### Differentiation & Buyer Deliverables
TruthDiode closes this gap with two zero-friction consumption artifacts built directly atop our on-chain oracle:
1. **Free 1-Click Signed Live Subnet Audit Receipt (`GET /api/audit/{netuid}`):** Instant, cryptographically signed "Self-Reported Mean vs. Live Conformal `p99` + Root Capital-at-Risk" receipt for any of the 5 live subnets.
2. **3-Line Drop-In `truthdiode-guard` Root Reborn SDK (Python):**
   ```python
   from truthdiode_guard import apply_tail_cliff_cap
   safe_basket = apply_tail_cliff_cap(target_weights, rpc_url=SUBTENSOR_EVM_RPC)
   ```

---

## 3. Incentive Mechanism Design & Adversarial Hardening (30%)

Bittensor's native Substrate runtime has **no on-chain miner slashing** (validators can only set weights to `0`). TruthDiode solves this by pairing Bittensor's native **2-Mechanism Yuma Consensus** with an **immutable Subtensor EVM Bond Vault** (`TruthDiodeBondVault.sol`):

### Participant Roles & Scoring
- **Mechanism 0 (`Mech 0`) — Bonded Mystery-Shopper Probers:**
  - Lock native EVM TAO inside `TruthDiodeBondVault.sol` (bounded discrete-tier `minBond` `[FLOOR, CEILING]`, updated `<= 1×/day` via `>= 30-min` TWAP with `<= 20%` max step to prevent flash-loan/whale reserve manipulation on `0x808`).
  - Fetch on-chain `drand` seeds, execute jittered, nonce-salted real commodity probes across the 5 subnets declared in `specs/subnets.yaml`, and submit commit-reveal receipts (`ProbeReceipt`) proving real payload/SHA-256 execution (never trusting HTTP `200 OK`).
  - **Validator Scoring (Anti-Copying & Cross-Region Fairness):** Validators independently probe a hidden random subset of `(netuid, drand_round)` targets. Functional faults (schema validity, digest mismatch, `5xx`) are scored globally; continuous latency is centered and scaled by each `(prober, validator)` pair's rolling `(median offset, IQR)` to avoid penalizing honest EU/Asia fiber offsets, producing soft conformal p-value weight damping (`Mech 0` emissions) without false-positive hard slashing.
- **Mechanism 1 (`Mech 1`) — Adversarial Whistleblowers:**
  - Independently re-probe suspect `Mech 0` reveals and submit fraud proofs via multi-committer `commits[commitHash]` (`COMMIT_BOND >= 5% MIN_BOND`, burned on expiry).
  - **Strict Anti-Self-Sniping Economics:** Quiet `Mech 1` Substrate emissions are routed to **`UID 0` burn** (`btcli weights set --netuid N --mechid 1 --uids 0 --weights 1` / SDK v11 `bt.SetWeights(..., mechid=1)`), audited off-chain via public RPC. Valid slashes permanently **burn 60%** (`Solady mulDivUp`) and pay **40%** via pull-only `claimPayout()`, guaranteeing strictly negative-sum self-sniping (`EV <= -0.60 * B < 0`) across the EVM custody layer.
- **Bifurcated Slashing Truth Model (Zero Hand-Waving):**
  - **Class A (Objective Cryptographic Slash):** On-chain `sr25519` double-sign verification via Subtensor precompile **`0x0000000000000000000000000000000000000403`** (`btauth/1` signed receipts).
  - **Class B (Checkpointed Stake-Weighted Quorum Slash):** For non-signing HTTP gateways, `k >= 3` independent validators run a `5s` spot re-probe and sign an EIP-712 slash (`<= 15` sorted OZ v5 `ECDSA.recover` signers verified against immutable `epochStakeSnapshot[epoch][val]` + secondary Guardian blessing above `LARGE_SLASH_THRESHOLD`).
- **Anti-Short-and-DDoS Oracle Protection (`TailCliffOracle.sol`):**
  - Requires `>= 6` consecutive epochs of sustained tail-cliff breach before emitting a non-zero rebalance signal and hard-caps `getSafeRebalanceDelta()` at **`<= 2.0%/hr` (`200 bps/hr`)**, ensuring transient L7 DDoS spikes emit `0%` rebalance and attack profit stays below cost of corruption (`PfC < CoC`).
- **Gamma-Authenticated Advisory Buyer Receipts (`POST /api/buyer-receipt`):**
  - Paid `GammaPassRegistry` subscribers can submit real-traffic failure receipts (strict `netuid` allowlist, zero SSRF, **`weight == 0`** in oracle/slashing) that act strictly as a rate-limited advisory trigger for an independent `5s` validator spot re-probe.

---

## 4. Suitability for Bittensor (10%)
A centralized monitor cannot replace TruthDiode because:
1. **Unbribeable, Globally Distributed Mystery-Shopping:** Open miner competition recruits independent, multi-ASN probers backed by slashable TAO collateral.
2. **Native On-Chain Composable Risk Oracle:** Subtensor EVM (`945`/`964`) allows Root Reborn bots, `truthdiode-guard`, and future SLA-insured escrow vaults to consume verified tail-SLA vectors in a single `SLOAD`.
3. **Bittensor-Native Protocol Leverage:** Uses `drand` commit-reveal randomness, Multi-Mechanism Yuma consensus, Subtensor EVM precompiles (`0x403` `Sr25519`, `0x802` `Metagraph`, `0x804` `Neuron`, `0x808` `Alpha`), `btauth/1` signed requests, and Gamma burn-for-access monetization.

---

## 5. Technical Architecture & Execution Plan (25% — 1:1 Code-to-Proposal Lock)

Total planned footprint: **~2,800 LOC** (zero bloat, zero slideware, 100% verifiable via a `Claims -> File:Line` README table at Checkpoint #2).

### Layer 1: Smart Contracts (Subtensor EVM, `solc 0.8.24` + `cancun`, Foundry + Halmos)
1. **`TruthDiodeBondVault.sol` (~8–9 KB, Immutable Custody Core):** Isolated 1:1 native TAO `BondAccount` structs, `60% burn / 40% pull bounty`, bounded discrete-tier `minBond`, `T_unbond = 6h > T_challenge = 2h` (`+24h` hard dispute cap), persistent OZ v5 `ReentrancyGuard`, monotonic `lastVotedEpoch[validator]` fencing, EIP-712 replay burn (`block.chainid`).
2. **`GammaPassRegistry.sol` (~3–4 KB, Immutable Commercial & HHI Registry):** Single-slot `PackedGammaPass` (30-day+ irreversible burn-to-access) + permanent `O(1)` Herfindahl-Hirschman Index (`totalBurnedAlpha`, `uniqueBuyerCount`, `sumSquaredBuyerBurns`) surviving all future oracle upgrades.
3. **`TailCliffOracle.sol` (~7–8 KB, Replaceable SLA Consumer):** 1-SLOAD `TailCliffVector[64]` ring buffer, `>= 6`-epoch persistence counter, `<= 2%/hr` `getSafeRebalanceDelta()`, granular `Pausable` circuit breaker, `immutable` reference to `GammaPassRegistry`.
4. **`SubtensorPrecompileLib.sol` (Internal Library):** Exact `1e9` `rao <-> wei` bijection, strict `ok && ret.length == EXPECTED` precompile guards, bounded `returndatacopy` (`<= 64` bytes).
5. **Formal Verification & Fuzzing:** 5 Halmos SMT `check_*` proofs (vault conservation + `1e9` round-trip, strict negative-sum self-snipe, unbond cooldown + dispute cap liveness, multi-committer anti-front-run/replay, oracle staleness + 6-epoch hysteresis + `<= 2%/hr` cap), 10,000-run multi-actor Foundry fuzzing, and live Testnet (`945`) / localnet fork tests.

### Layer 2: Single Static Go Node (`cmd/truthdiode`, `CGO_ENABLED=0`, ~1,300 LOC)
- **7 `internal/` packages:** `spec/` (YAML loader for SN1..SN160), `probe/` (hardened TLS 1.3 + `ForceAttemptHTTP2: true`, `net/http/httptrace` microsecond timing, bounded `io.LimitReader`, `btauth/1` `sr25519`, per-subnet full-seal bulkheads + 25-line CoDel min-sojourn LIFO), `conformal/` (~62-line zero-dependency pure-Go Weighted Split Conformal + ACI estimator with `n_eff >= 40`, `alpha = 0.05` warmup -> `DEGRADED_NEFF` flag until `n >= 100`), `engine/` (pure deterministic core behind injected `Clock/Net/Store/RNG` interfaces, post-handshake TLS Peer-IP/ASN + direct non-anycast Validator-to-Prober 1-RTT anti-spoof, symmetric majority `floor(N/2)+1`), `store/` (pure-Go SQLite WAL `synchronous=FULL` + unconditional boot-epoch `OBSERVER_ONLY` fence against hypervisor `fsync` rollback), `chain/` (`go-ethereum` `abigen` bindings + `btcli` `mechid=1` UID-0 burn), `server/` (stdlib `net/http` SSE `/api/stream` with `Last-Event-ID` + `GET /api/audit/{netuid}` + `POST /api/buyer-receipt`).
- **Verification:** 1,000-seed Safety-then-Liveness VOPR deterministic simulator under `go test -race ./...` + 3 native `go test -fuzz` targets.

### Layer 3: Judge Cockpit & Root SDK (~690 LOC)
- **Cockpit (`cockpit/`, 7 React/TS/SVG components over native SSE):** 5 primary measures—live 5-subnet SLA matrix, Conformal `p99` vs. self-reported mean histogram, vertical event-marker timeline (`[DRAND]` -> `[BRIBE]` -> `[COMMIT]` -> `[5S_REPROBE]` -> `[60%_BURN_TX]`), 1-click "Simulate Bribed Mech 0" button, and compact `1-Epoch DDoS (0% blocked)` vs. `6-Epoch Cliff (-2%/hr capped)` Root Reborn card + 1-click Signed Audit Receipt export.
- **`truthdiode-guard` (Python, ~60 LOC):** 3-line installable wrapper over `TailCliffOracle.sol` for Root Reborn validator bots.

---

## 6. Scalability & Economic Sustainability Beyond Emissions (10%)

| Tier | Target Buyer | Price Anchor (Gamma Burn / Retainer) | Value Fence |
|---|---|---|---|
| **Tier 0: Free Viral Diagnostic** | Delegators, analysts, founders | `$0` | 15-min delayed 5-subnet leaderboard + 1-Click Signed Audit Receipt (5-min cache) |
| **Tier 1: Self-Serve Gamma Pass** | Active Root Reborn (`v464`) validators, dTAO quant funds | `$499–$1,500/mo` eq. via `GammaPassRegistry.sol` | Real-time SSE/API stream, live `readLatestLive()` + `getSafeRebalanceDelta()`, `truthdiode-guard` alerts |
| **Tier 2: Enterprise Private SLA Audits** | Enterprise AI buyers, flagship commercial subnets | `$2,995–$7,500+/mo` eq. | Private mystery-shopper audits on buyer's own endpoints/prompts + signed breach dossiers |

- **Unit Economics:** Launch network operating COGS (10 bonded `Mech 0` probers + 5 regional validators, hard `max_tokens: 16` FinOps caps) is **~$500–$1,050/mo**. Just 10 Tier-1 Gamma passes + 3 Tier-2 audits generate **~$16,500/mo (~$198k ARR)**—a **15×–30× gross margin** over raw probe COGS that sustains miner profitability even if TAO emissions fall 80%, backed by public on-chain `O(1)` HHI (`< 0.25`) proving non-wash multi-buyer demand.

---

## 7. Go-to-Market Strategy & Risk-Staged Mainnet Roadmap (10%)
- **Day-1 Beachhead Wedge:** Top 20–40 active Root Reborn (`v464`) validators competing on `swap_basket` returns + flagship commercial subnets (`SN64`, `SN4`, `SN75`, `SN22`, `SN19`).
- **Non-Spammy Viral PLG Loop:** Weekly "Live 5-Subnet Tail-Cliff State" digest on X and Bittensor Discord—healthy subnets organically amplify their signed `TruthDiode` receipt, while degrading subnets receive a **24-hour private responsible-disclosure DM** ahead of publication, converting critics into Tier-2 private-audit buyers.
- **3-Phase Testnet -> Mainnet Roadmap (Hard Go/No-Go Gates):**
  1. **Phase 1 — Hackathon Testnet & Shadow Mode (Dec 2026–Jan 2027):** Deploy all 3 contracts on Testnet (`945`), probe 5 live subnets (`n >= 100` calibrated samples), pass 5/5 Halmos + 1,000-seed VOPR + `go test -race`, onboard 5 Root validators in read-only shadow mode. *Gate before locking non-refundable `1,000 TAO` mainnet liquidity:* 14+ days live with 0 false slashes, security audit, `>= 5` shadow validators, `>= 2` committed paid buyers.
  2. **Phase 2 — Mainnet Bootstrap (Months 2–4):** Lock `1,000 TAO` pool, scale declarative YAML adapters from `5 -> 20` top revenue subnets, graduate 10 Root validators to live rate-capped oracle reads, hit `>= $10k/mo` Gamma revenue with on-chain `HHI < 0.25`.
  3. **Phase 3 — Ecosystem & Cross-Chain Scale (Months 5–12):** Expand to `50+` Bittensor subnets + external decentralized AI/RPC networks; add optional V2 `ERC-7540` yield bonds and CQR variable-prompt enterprise audits.

---

## 8. Verified Protocol References
- Bittensor EVM & Compiler Guide (`solc <= 0.8.24`, `cancun`, Chain IDs `964`/`945`): https://www.bittensor.com/docs/guides/evm/deploy-a-contract
- Bittensor EVM Precompiles (`0x802` Metagraph, `0x804` Neuron, `0x808` Alpha, `0x403` Sr25519): https://www.bittensor.com/docs/guides/evm/read-chain-state
- Bittensor Validating & Multi-Mechanism `SetWeights`: https://www.bittensor.com/docs/guides/validating
- Bittensor `btauth/1` Signed Requests: https://www.bittensor.com/docs/guides/signed-requests
- Root Reborn `swap_basket` & `set_root_weights` Removal: https://docs.stakingrewards.com/staking-data/methodologies/bittensor-srb
- 2026 Bittensor Global Hackathon (HackQuest): https://www.hackquest.io/hackathons/2026-Bittensor-Global-Hackathon
