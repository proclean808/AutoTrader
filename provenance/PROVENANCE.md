# TradePilot provenance

Do not conflate archives. Two hashes means two artifacts.

| Label | SHA-256 | In this tree |
|---|---|---|
| G0 recorded | `236cef120093df64494a517b9f9a7317b396565e48d71782be206a4732bb80a6` | Claimed only; not re-hashed here |
| G2 claimed | `23b621827feffe539260d65a2e7234c727655b6f64fc4348e3d9c9009811d9f9` | Claimed only; SimulationBroker behavior, not governance |
| Consolidated v0.4.0 | `d229d03f2490f086d453bf7c42930241bea61bd535798eb919204add4f074a3f` | Zip was not in the bootstrap sandbox; refuse unpack on mismatch |
| G2-close kernel | Command Center TypeScript tree | Lattice receipts journaled; 23-code enum; cash_band in policy |

```
rotation_lab: not vendored (quarantine is a later commit)
cost_model: linear-spread-v1 (hash computed at runtime)
policy: lattice/policy/paper-long-only.yaml
alpaca_sdk: not present
nautilus: not vendored
lean: not vendored
```

Place verified tarballs under `provenance/releases/` only after sha256 matches.
Never overlay G0 with G2.

**BLOCK:** autonomous paper rotation; voice mutations; parameter promotion.
**PROHIBIT:** live capital; model-to-broker; second writer; Nautilus/LEAN as live executors.
