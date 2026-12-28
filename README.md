# Incremental P2P Marketplace

An open concept for peer-to-peer BTC/XMR/fiat trades settled in small, agreed increments, with optional Lightning support and reputation signals.

This project is inspired by ideas explored in Bisq and Xmrbazaar; it is independent and is not affiliated with either project. It is currently a concept, not a working exchange or a recommendation to trade.

## The idea

A buyer and seller agree on the asset, fiat currency, total amount, exchange rate, payment method, increment size, and timing before a trade starts. The trade advances one increment at a time: each side makes its required payment, verifies receipt, and acknowledges the step before the next one is unlocked. Either party can pause, and either can request cancellation; already completed increments remain settled while the remaining amount is handled according to the agreed cancellation and dispute rules.

For example, at a rate of **1 BTC for 1,000 EUR**, an increment of **10 EUR** corresponds to **0.01 BTC** (100 increments complete the trade). The application should calculate and display amounts from the agreed rate to avoid inconsistent examples, rounding surprises, and disputes.

Possible payment methods include Bitcoin Lightning for BTC transfers and supported fiat rails such as Revolut. Monero support would require separate wallet and payment-flow design; Lightning is not a Monero payment rail.

## Goals

- Limit exposure by keeping each step small and independently confirmed.
- Let either party pause when a payment is late, disputed, or no longer desirable.
- Automate transaction detection where a wallet or payment provider exposes reliable, authorized interfaces.
- Make reputation useful without treating ratings or social connections as proof that a trade is safe.
- Explore optional, privacy-preserving trust signals from social graphs such as Nostr or Vexl.

## Important limitations

Incremental settlement can reduce the amount at risk at a time, but it does **not** make an unescrowed trade atomic or fraud-proof. A counterparty may stop after receiving an irreversible payment, and fiat payments may be delayed, reversed, or disputed. A wallet can verify an on-chain or Lightning payment, but it generally cannot independently prove that an external fiat transfer is final. Revolut automation must use permitted, documented interfaces; screenshots, notifications, or user attestations are not equivalent to settlement finality.

The product must be explicit about these limits. Before real funds are involved, the design needs a threat model, dispute and cancellation rules, rate/rounding behavior, account and privacy safeguards, and jurisdiction-specific legal review. Reputation is vulnerable to Sybil accounts, retaliation, collusion, and privacy leakage. Social-graph data should be optional, minimized, and never exposed without consent. No deposit-free design can guarantee recovery when a party defaults.

## Initial design questions

- Which party sends which asset first in each increment, and what happens if only one leg completes?
- How are deadlines, late payments, cancellation, refunds, and disputes decided?
- Which wallets and payment methods provide trustworthy, authorized payment-status signals?
- What is the smallest supported increment, and how are fees and fiat/crypto rounding handled?
- How can reputation resist fake accounts while preserving user privacy and allowing appeals?
- Should social trust be an opt-in signal, and can it be computed locally without publishing a user's graph?

## Possible milestones

1. Write a protocol and threat model, including state transitions and failure cases.
2. Build a no-funds simulation of offer creation, incremental state tracking, pause/cancel, and dispute flows.
3. Prototype wallet-detected BTC Lightning payments and testnet-only flows; keep fiat confirmation manual until a compliant reliable integration exists.
4. Evaluate Monero and fiat integrations independently, then conduct security, privacy, and legal reviews before any production use.

## Status

Concept and design exploration. No production software, custody, payment automation, or security guarantees are provided yet.
