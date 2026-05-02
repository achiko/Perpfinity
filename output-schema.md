# Actor Response Schema

Every Perpfinity actor skill, when invoked with a situation, emits responses in this format. Output is **JSON**, not prose, unless the user explicitly asks for narrative.

## TypeScript types

```typescript
export type ActorType =
  | "pricing_quant"
  | "market_maker"
  | "synthetic_perp_trader"
  | "retail_trader"
  | "naive_lp"
  | "red_teamer";

export interface ActorResponse {
  actor_id: string;          // e.g. "usr_3f8e9a1b"
  actor_type: ActorType;
  timestamp: number;          // unix seconds — when this reaction occurs
  perception: string;         // 1–3 sentences. What the actor sees / how they read the situation. In their voice.
  decision: Decision;
  reasoning: string;          // 1–4 sentences. Why they're doing it, in their voice. Reveals knowledge level.
  emitted_events: ProtocolEvent[];  // protocol-level side effects of this decision (mock data export). Empty if action is "wait".
  internal_state?: InternalState;   // optional — actor's running mental state, useful for multi-tick scenarios
}

export interface Decision {
  action:
    | "open_long_synthetic"
    | "open_short_synthetic"
    | "close_position"
    | "rebalance_range"
    | "open_lp_position"
    | "close_lp_position"
    | "hedge"
    | "wait"
    | "panic_close"
    | "research"
    | "exploit_attempt";
  details: Record<string, unknown>;  // action-specific (notional, range, target position id, etc.)
}

export interface InternalState {
  capital_remaining_usd?: number;
  open_position_ids?: string[];
  emotional_state?: string;          // for retail/naive actors
  conviction_level?: number;         // 0..1
  notes?: string;
}

// Protocol events — same shape across all actors, used for mock data export
export type ProtocolEvent =
  | LiquidityPositionOpened
  | LiquidityPositionClosed
  | LiquidityPositionRebalanced
  | SyntheticExposureConstructed
  | FundingPayment
  | FeeAccrued
  | Liquidation;

interface BaseProtocolEvent {
  event_id: string;
  timestamp: number;
  actor_id: string;
}

export interface LiquidityPositionOpened extends BaseProtocolEvent {
  type: "liquidity_position_opened";
  position_id: string;
  pool: string;
  price_range_lower: number;
  price_range_upper: number;
  asset_a_amount: number;
  asset_b_amount: number;
  notional_usd: number;
}

export interface LiquidityPositionClosed extends BaseProtocolEvent {
  type: "liquidity_position_closed";
  position_id: string;
  realized_pnl_usd: number;
  fees_collected_usd: number;
  reason: "manual" | "out_of_range" | "rebalance" | "liquidation" | "exploit";
}

export interface LiquidityPositionRebalanced extends BaseProtocolEvent {
  type: "liquidity_position_rebalanced";
  position_id: string;
  old_range_lower: number;
  old_range_upper: number;
  new_range_lower: number;
  new_range_upper: number;
}

export interface SyntheticExposureConstructed extends BaseProtocolEvent {
  type: "synthetic_exposure_constructed";
  exposure_id: string;
  direction: "long" | "short";
  underlying: string;
  notional_usd: number;
  leg_position_ids: string[];
}

export interface FundingPayment extends BaseProtocolEvent {
  type: "funding";
  exposure_id: string;
  direction: "paid" | "received";
  amount_usd: number;
}

export interface FeeAccrued extends BaseProtocolEvent {
  type: "fee_accrued";
  position_id: string;
  amount_usd: number;
}

export interface Liquidation extends BaseProtocolEvent {
  type: "liquidation";
  position_id: string;
  loss_usd: number;
}
```

## Conventions

- **One response per actor per "tick"** of a scenario. A scenario can run many ticks.
- **IDs**: `usr_<8 hex>`, `pos_<8 hex>`, `exp_<8 hex>`, `evt_<8 hex>`.
- **`perception` and `reasoning` are first-person, in the actor's voice**, and short. They reveal knowledge level — a quant uses Greek letters, a retail trader uses words like "vibes" and "send it".
- **`emitted_events` is the mock-data byproduct.** A points system or analytics layer can ignore the prose and just consume these.
- **Internal consistency**: notionals in `emitted_events` must match what's described in `decision.details`.
- **Action `wait`** means the actor consciously chooses inaction this tick. `emitted_events` is `[]`.
