# Rejection catalog — 23 codes

Reports and Squawk may only speak these. Bound as a schema enum.

| Code | Predicate | Fixture | Layer |
|---|---|---|---|
| LIVE_FLAG_DISABLED | account_mode == paper | envelope with account_mode=live | schema |
| NO_NEW_RISK | kill_freeze is clear | submit after operator kill | policy |
| BROKER_DISCONNECTED | broker_health.connected | submit after disconnect | lance |
| ORDER_STATE_UNKNOWN | broker orders == journal intents | extra or missing order vs ledger | reconcile |
| POSITION_UNKNOWN | broker qty == sum(journal fills) | qty mismatch after fill | reconcile |
| IDEMPOTENT_RESUBMIT | one broker order per client_order_id | resubmit same client_order_id | lance |
| CASH_BAND_DRIFT | abs(broker_cash - journal_cash) <= cash_band_usd | unbooked fee on broker | reconcile |
| UNAUTHORIZED_ENVELOPE | envelope receipts exist in journal | minted alpha/beta UUIDs | lattice |
| MISSING_ALPHA_RECEIPT | alpha AUTHORIZE row for intent | envelope before alpha | lattice |
| MISSING_BETA_RECEIPT | beta AUTHORIZE row for intent | envelope before beta | lattice |
| STALE_BETA_SNAPSHOT | beta quote.seq > alpha quote.seq | freeze market between alpha and beta | lattice |
| SCHEMA_FAIL_CLOSED | closed schema valid | client_order_id shorter than 8 | schema |
| SHORT_NOT_ALLOWED | paper-long-only | sell with no long to flatten | lattice |
| SIZE_CAP_EXCEEDED | notional <= max_notional_pct * equity | buy 50% of book | lattice |
| REGIME_NOT_ALLOWED | allowed_regime | strategy intent in halt regime | lattice |
| VWAP_NOT_CONFIRMED | vwap_wave_confirm | strategy intent without VWAP reclaim | lattice |
| RS_NOT_POSITIVE | rs_positive_vs_sector | lagging vs sector | lattice |
| VOLUME_NOT_CONFIRMED | volume_confirm | strategy intent on quiet tape | lattice |
| COST_BUFFER_NOT_MET | cost_adjusted_edge_exceeds_buffer | net_edge_bps < 0 after buffer | lattice |
| CONFIRMATION_INTERVAL | confirmation_interval_elapsed | VWAP reclaim on a single tick | lattice |
| ROTATION_MARGIN_NOT_MET | rotation_margin_met | challenger inside incumbent margin | lattice |
| VOICE_MUTATION_BLOCKED | origin != voice | GrokSquawk flatten speech act | policy |
| AUTONOMOUS_ROTATION_BLOCKED | origin != strategy until G5+G7 | lab rotator OrderIntent | policy |
