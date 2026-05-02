# Perpfinity Scenario Skill

A skill that stages a market situation on **Perpfinity** (a hypothetical protocol) and drives a roster of in-character actors through it, producing each actor's reactions tick-by-tick. The output doubles as mock data for points systems, analytics, or stress tests.

## What is Perpfinity?

Perpfinity is a hypothetical protocol that lets users take **perpetual-style directional exposure** to an asset using **AMM liquidity positions** as the core primitive — not order books, not vAMMs.

- **Liquidity positions** on a Uniswap-V3-style concentrated AMM are the building block. Each position covers a price range and behaves like a short straddle: it earns fees while price stays in range and loses to impermanent loss when price moves.
- **Calls, puts, and synthetic perps** are constructed *out of* these liquidity positions:
  - Long underlying ≈ long ATM call + short ATM put
  - Short underlying ≈ short ATM call + long ATM put
- **No explicit funding formula.** Funding emerges implicitly from supply/demand imbalance between long-side and short-side synthetic positions — when more users want long exposure, the cost of constructing it rises. Market clearing through liquidity, no oracle.
- **No expiry.** Positions can be held indefinitely; range positions go out of range and stop earning fees but never expire.

See [PerpFinityProtocol.md](PerpFinityProtocol.md) for the conceptual overview and [protocol-primer.md](protocol-primer.md) for the mechanics actors operate on.

## What the skill does

Given a situation ("ETH crashes 12% in an hour", "funding skew goes from 0 to 80 bps overnight"), the skill:

1. Picks a roster of actors — `pricing_quant`, `market_maker`, `synthetic_perp_trader`, `retail_trader`, `naive_lp`, `red_teamer`.
2. Walks them through a tick timeline.
3. Emits, per tick, each actor's `perception`, `decision`, `reasoning`, and the protocol-level events they fire.
4. Aggregates a flat, time-sorted `all_emitted_events` array — that's the mock-data export.

Output schema: [output-schema.md](output-schema.md). Example output: [example-output.json](example-output.json).

## Installation

### Claude Code

User-level (available across all projects):

```bash
git clone https://github.com/achiko/Perpfinity.git ~/.claude/skills/perpfinity-scenario
```

Project-level (scoped to one repo):

```bash
git clone https://github.com/achiko/Perpfinity.git .claude/skills/perpfinity-scenario
```

Restart Claude Code (or run `/skills` to verify it loaded). Trigger by asking for a scenario:

> "Simulate ETH flash-crashing 15% in 30 minutes on Perpfinity, with retail trader, market maker, and red teamer."

Update later with:

```bash
git -C ~/.claude/skills/perpfinity-scenario pull
```

### Codex CLI

Codex doesn't have a built-in skill loader, so wire it in via `AGENTS.md`:

```bash
git clone https://github.com/achiko/Perpfinity.git ~/.codex/skills/perpfinity-scenario
```

Then add to your project's `AGENTS.md` (or `~/.codex/AGENTS.md` for global):

```markdown
## Perpfinity scenario skill

When the user asks to simulate, stage, or stress-test a Perpfinity scenario
(phrases like "simulate the scenario where", "what happens on Perpfinity when",
"run a scenario", "play out the flash crash"), follow the instructions in
~/.codex/skills/perpfinity-scenario/SKILL.md. Read protocol-primer.md and
output-schema.md from the same directory before producing output.
```

Codex will load `AGENTS.md` on each invocation and follow the pointer.

## Files

- [SKILL.md](SKILL.md) — orchestrator instructions
- [PerpFinityProtocol.md](PerpFinityProtocol.md) — high-level protocol description
- [protocol-primer.md](protocol-primer.md) — mechanics reference shared by all actors
- [output-schema.md](output-schema.md) — `ActorResponse` and `ProtocolEvent` types
- [example-output.json](example-output.json) — sample scenario output
- [actors/](actors/) — per-actor SKILL.md files
