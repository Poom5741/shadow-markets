# REQUIREMENTS — Shadow Markets V0.1 (Agent ID Hackathon entry)

Version: 0.1 · Date: 2026-12-06 · Status: draft → operator review
Deadline: 2026-12-09 08:00 UTC · Contract scope: testnet deployment

## Context
Shadow Markets' first public release: a minimal bilateral OTC settlement where
offers can be restricted to holders of a verifiable, soulbound **Binance Agent ID**
(name.ai). Agent ID is the anti-sybil counterparty-trust primitive — the offer
maker can pin "only this named agent may fill" and the contract verifies it
against the Agent ID registry on-chain.

## Requirements (behavior-level)

- **R1 — Create offer:** Maker can create an offer specifying: `sellToken`,
  `buyToken`, `sellAmount`, `buyAmount`, `expiry` (timestamp), and
  `allowedTaker` (either `address(0)` = any wallet, or the address of an
  Agentic Wallet holding an Agent ID).
- **R2 — Agent ID eligibility check:** When `allowedTaker != address(0)`, the
  contract MUST verify against the Agent ID registry that the filling wallet
  currently owns that Agent ID. If the registry says otherwise, the fill reverts.
- **R3 — Signed offer:** Maker authorizes the offer via EIP-712 typed-data
  signature. Contract verifies: signature, chain id, contract address, token pair,
  exact amounts, expiry, nonce; each offer fills exactly once.
- **R4 — Atomic settlement:** On a valid fill, both legs transfer — or the whole
  transaction reverts (no partial settlement, no pooled custody at any moment).
- **R5 — Cancel:** Maker can cancel an open offer on-chain. Cancelled or expired
  offers can never fill afterwards.
- **R6 — Delivery:** MIT open-source repo · deployed on BSC **testnet** · contract
  verified on BscScan · minimal web UI (create offer / fill / list with states:
  pending, filled, cancelled, expired).
- **R7 — Honest labeling:** V0.1 baseline is public settlement — off-chain invite
  visibility is NOT on-chain confidentiality. UI/docs must say so.

## Acceptance criteria (each becomes a test)

- [ ] AC1 — Maker creates offer; offer appears with state `pending`
- [ ] AC2 — Taker holding the required Agent ID fills the offer; both asset legs transfer atomically
- [ ] AC3 — Taker WITHOUT the required Agent ID → transaction reverts
- [ ] AC4 — Replaying the same signed offer → reverts
- [ ] AC5 — Expired offer → reverts; Cancelled offer → reverts even before expiry
- [ ] AC6 — Failing second leg (e.g., non-compliant token behavior) → full revert, first leg not lost
- [ ] AC7 — Maker cancellation removes the offer from fillable state
- [ ] AC8 — Contract source verified on BscScan; deployment address documented in README
- [ ] AC9 — UI shows all four offer states correctly
- [ ] AC10 — Repo MIT-licensed, public, contains reproducible test/deploy scripts

## Out of scope (V0.1)
Partial fills · liquidity pools · leverage · custom/unknown tokens (fee-on-transfer,
rebasing) · upgradeable proxies · on-chain privacy (public baseline only) ·
mainnet deployment · matching engine · EIP-1271 (smart-wallet makers).

## Open questions
- OQ1 — Exact Agent ID registry address on BSC + interface for wallet→Agent ID
  ownership check. (Integration detail delegated to the implementing agent; it
  must write back the registry address, interface, and evidence of resolution —
  reverse-teaching rule.)
- OQ2 — Test token pair: use two standard mock ERC-20s, or existing test tokens?
  Default: own mocks unless real test tokens verified compatible.

## Verification plan
Foundry tests for AC1-AC7 · BscScan verification for AC8 · browser walkthrough
for AC9 (manual — may be delegated to an external computer-use tester) · repo
inspection for AC10.
