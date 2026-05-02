---
name: PerpfinityProtocol-scenario
description: Run a Perpfinity protocol scenario — a market situation or sequence of events — through a roster of actor characters, producing each actor's in-character reactions over time. Use this skill whenever the user wants to simulate, stage, role-play, or stress-test a Perpfinity protocol situation involving multiple actors. Triggers on phrases like "simulate the scenario where", "what happens on Perpfinity when", "run a scenario", "stage a situation", "show me how different users react to", "play out the flash crash on Perpfinity", "simulation with retail and quant on Perpfinity". Also triggers when the user wants mock data for a points system, analytics layer, or testing — because mock data is the byproduct of running scenarios. Use this skill whenever multi-actor protocol simulation is needed.
---

# Perpfinity Scenario Orchestrator

This skill stages a situation on Perpfinity and drives a chosen roster of actors through it, producing each actor's reactions in order.

Read `./protocol-primer.md` (mechanics) and `./output-schema.md` (response format).

## Inputs

The user supplies, or you ask for:

1. **Situation description.** Free-form: what's happening to the market, the protocol, or specific positions. Examples:
   - "ETH crashes 12% over an hour, on-chain liquidity halves"
   - "Funding skew on long-side synthetics goes from 0 to 80 bps/8h overnight"
   - "Protocol launches a new vault with bonus rewards"
2. **Actor roster.** Names from: `pricing_quant`, `market_maker`, `synthetic_perp_trader`, `retail_trader`, `naive_lp`, `red_teamer`. Default if user doesn't specify: all six.
3. **Tick structure.** How many discrete reaction-points, and what spacing. Default: 4 ticks evenly spaced over the situation's timespan.
4. **Initial state.** Capital, existing positions per actor. Default: each actor starts fresh with their typical capital range.

If the user gives just a situation, choose sensible defaults and proceed — note the assumptions in the output preamble.

## How to run a scenario

For each actor in the roster, **invoke that actor's skill** (read its `SKILL.md` from `./actors/<actor>/SKILL.md`). For each tick:

1. Tell the actor: the current market state, the time, and any new information since their last tick.
2. Generate their `ActorResponse` per the output schema, fully in their voice and consistent with their decision logic.
3. Carry forward their `internal_state` to the next tick (capital, open positions, emotional state).

Order matters within a tick: typically have **pricing_quant and market_maker react first** (they're fast), then **synthetic_perp_trader and red_teamer** (they're observing for opportunities), then **retail_trader and naive_lp** (they react slowest, often after price has already moved).

## Output

A JSON object:

```json
{
  "scenario_id": "scn_<8 hex>",
  "title": "string",
  "description": "string",
  "underlying": "ETH",
  "timeline": [
    {
      "tick": 1,
      "timestamp": <unix>,
      "market_state": {
        "spot_price": <number>,
        "perp_price_F": <number>,
        "realized_vol_24h": <number>,
        "funding_skew_bps": <number>,
        "liquidity_depth_usd": <number>,
        "notes": "string"
      },
      "responses": [
        // one ActorResponse per active actor
      ]
    },
    ...
  ],
  "all_emitted_events": [
    // flat, time-sorted concatenation of every emitted_events across all actors and ticks.
    // This is the mock-data export — feed it directly to a points system or analytics.
  ]
}
```

Pure JSON. No markdown fences unless user explicitly asks for narrative format.

## Optional output modes

If the user asks for:
- **Narrative format** → render the same scenario as a chronological story, weaving in each actor's perception and decision in their voice. Useful for design review.
- **Mock data only** → just emit `all_emitted_events` flat, no responses, no market_state. Useful for points-system testing.
- **One actor only** → degenerate case: run a scenario for a single actor, output their session.

## Example invocation flow

User: *"Simulate ETH flash-crashing 15% in 30 minutes, with retail trader, market maker, and red teamer."*

You:
1. Set situation: ETH $3400 → $2890 over 30 min, liquidity thins
2. Roster: `[retail_trader, market_maker, red_teamer]`
3. Ticks: t=0 (pre-crash, $3400), t=10min ($3150), t=20min ($2950), t=30min ($2890)
4. For each tick, read each actor's SKILL.md and produce their ActorResponse in voice
5. Aggregate and emit the JSON above

## Quality bar

- Each actor must sound *recognizably different* at every tick. If the retail_trader and the market_maker say similar things, you're not in character.
- Decisions must be *consistent with the actor's decision logic* in their SKILL.md, even when wrong (the retail trader stays wrong on purpose).
- `emitted_events` must be internally consistent (notionals match decisions, timestamps within tick window, IDs unique).
- The market_state column must evolve plausibly tick-to-tick, including reactive effects (e.g. crowd panic-closing affects liquidity).

## Failure modes to avoid

- **Don't have actors agree.** They have different models. They should disagree.
- **Don't moderate the retail trader's voice.** If the SKILL says "lowercase, slangy, emotional", do that. Sanitizing breaks the simulation.
- **Don't have the quant suddenly use vibes** or the retail trader suddenly cite Greeks. Voice consistency is the whole point.
- **Don't skip the perception step** — even if action is `wait`, the actor's read on the situation is the data you're producing.
