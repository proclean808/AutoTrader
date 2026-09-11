# AutoTrader / TradePilot

Paper-only command center for the governed execution chain.

```
Intent → Alpha → AuthorizationReceipt → Beta → ExecutionEnvelope
  → LANCE (SimulationBroker) → Ack → verify-local → Evidence Journal
```

## Disposition

SimulationBroker behavior is real. This tree closes G2 **governance**:
every forced mutation journals Alpha + Beta receipts before LANCE submits.
The 50-cycle harness restarts at cycle 25, reconstructs the hash chain,
and reconciles broker vs **journal** cash/qty — not `as_ledger_view()`.

**BLOCK:** autonomous paper rotation; voice mutations; parameter promotion.  
**PROHIBIT:** live capital; model-to-broker; second writer; Nautilus/LEAN as live executors.

Do not merge into SpockTrade. That repo stays prior research.

## Archives — do not conflate

| Artifact | SHA-256 | In this tree |
|---|---|---|
| G0 governance | `236cef120093df64494a517b9f9a7317b396565e48d71782be206a4732bb80a6` | Claimed; not re-hashed |
| G2 simulator | `23b621827feffe539260d65a2e7234c727655b6f64fc4348e3d9c9009811d9f9` | Claimed; behavior only |
| Consolidated v0.4.0 | `d229d03f2490f086d453bf7c42930241bea61bd535798eb919204add4f074a3f` | **Not present in the sandbox that bootstrapped this repo** |

The v0.4.0 zip was not available to verify. Fail closed: it was **not** unpacked here. Drop it under `provenance/releases/` only after `sha256sum` matches. Two hashes means two artifacts. Never overlay G0 with G2.

## G2-close kernel (this product)

TypeScript engine in the Command Center:

- 23 reason codes as a **closed enum** (not a pattern)
- `paper-long-only` policy, including `cash_band_usd`
- `executionEnvelopeFromJournal` — refuses minted Alpha/Beta UUIDs
- Beta requires a newer quote + capability snapshot than Alpha
- 50 buy/flatten cycles, residual 0, journal reconstruct after mid-loop restart

LIVE, voice, and strategy origins reject with catalog codes.

## Seats

| Agent | Color | Job |
|---|---|---|
| Conductor | amber | `erect()` only legal start |
| Alpha | cyan | AuthorizationReceipt |
| Beta | magenta | Fresh snapshot |
| LANCE | lime | SimulationBroker |
| Ledger | cobalt | Hash chain |

AI seats terminate at PlanCandidate / UniverseSnapshot / CatalystCard. They have no edge into LANCE.
