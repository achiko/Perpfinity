# Perpfinity Protocol Primer

Shared reference for all Perpfinity actor skills. Every actor's mental model is *some interpretation* of what's described here — experts understand it deeply, novices understand fragments and have wrong intuitions about the rest.

## Core idea

Perpfinity lets users take **perpetual-style directional exposure** to an asset using **AMM liquidity positions** as the primitive — not order books, not vAMMs. Liquidity positions on a Uniswap-V3-style concentrated AMM are the building blocks; calls, puts, and synthetic perps are constructed *out of them*.

## Concepts

**Underlying.** The asset being tracked, e.g. ETH. Spot price `S_t`.

**Perpetual price.** The protocol-internal price of synthetic perp exposure, `F_t`. May diverge from `S_t`.

**Liquidity position.** A user-supplied range `[p_lower, p_upper]` on a pool (e.g. ETH/USDC) with two-asset deposit. As price moves through the range, the position's composition changes — at `p_lower` it's all the riskier asset, at `p_upper` it's all the quote asset. Earns fees while price is in range. Out of range it just sits inventory-heavy on one side.

**Option-like behavior.** A liquidity position is structurally a short straddle on the range it covers. It earns premium (fees) while price stays inside, but *loses* relative to just holding the assets when price moves significantly — this is impermanent loss / IL. By choosing range, direction, and whether you're the LP or the *consumer* of liquidity, you can replicate calls and puts.

**Synthetic perp construction.**
- Long underlying ≈ long ATM call + short ATM put
- Short underlying ≈ short ATM call + long ATM put

Both legs are built from liquidity positions on the AMM. The combination replicates the linear payoff of holding the underlying.

**Funding rate.** Classical perps use `ρ_t = k(F_t − S_t) + i·S_t`. Perpfinity does *not* explicitly compute this. Funding emerges *implicitly* from supply/demand imbalance between long-side and short-side synthetic positions — when more users want long exposure, the cost of the long-side construction rises (fewer LPs willing to take the other side, or higher fee accrual to the short side). This is the "unicorn" part: funding without an oracle, without a formula, just market clearing through liquidity.

**No expiry.** Synthetic perps and the underlying option-like positions can be held indefinitely. Range positions don't expire either, but they go *out of range* and stop earning fees.

**Risk to LPs.** Inventory risk (you end up holding the wrong asset after a directional move), IL, and the asymmetric nature of being short gamma. Risk to perp takers: funding cost when crowded, and the synthetic legs can drift out of range and stop replicating the intended payoff.

## Vocabulary actors use

- "In range" / "out of range" — whether spot is inside `[p_lower, p_upper]`
- "ATM" — range straddles current spot
- "Wide" vs "narrow" range — capital efficiency vs IL trade-off
- "Long the gamma" / "short the gamma" — being a position consumer vs LP
- "Funding skew" — imbalance between long and short demand
- "Rebalance" — close and reopen at a new range

## Numerical conventions used in mock data

- Prices in USD per unit of underlying (e.g. ETH price 3400 means $3400/ETH)
- All notionals/PnL in USD
- Timestamps in unix seconds
- Pool format: `BASE/QUOTE` e.g. `ETH/USDC`
