# Feature Specification: GARCH‑MIDAS Volatility Forecasting & Delta‑Hedged Options Strategy (BTCUSD, ETHUSD)

**Feature Branch**: `001-specify-title-garch`  
**Created**: 2025-09-16  
**Status**: Draft  
**Input**: User description: "/specify Title: GARCH‑MIDAS Volatility Forecasting & Delta‑Hedged Options Strategy (BTCUSD, ETHUSD); One‑liner: Build a reproducible GARCH‑MIDAS pipeline that forecasts crypto volatility (short‑run GARCH × long‑run MIDAS) and maps it into a systematic, delta‑hedged options strategy on Deribit."

## Execution Flow (main)
```
1. Parse user description from Input
	→ If empty: ERROR "No feature description provided"
2. Extract key concepts from description
	→ Identify: actors, actions, data, constraints
3. For each unclear aspect:
	→ Mark with [NEEDS CLARIFICATION: specific question]
4. Fill User Scenarios & Testing section
	→ If no clear user flow: ERROR "Cannot determine user scenarios"
5. Generate Functional Requirements
	→ Each requirement must be testable
	→ Mark ambiguous requirements
6. Identify Key Entities (if data involved)
7. Run Review Checklist
	→ If any [NEEDS CLARIFICATION]: WARN "Spec has uncertainties"
	→ If implementation details found: ERROR "Remove tech details"
8. Return: SUCCESS (spec ready for planning)
```

---

## User Scenarios & Testing (mandatory)

### Primary User Story
As a quantitative team (Researcher, Systems/Infra Engineer, Portfolio Manager), we need a reproducible pipeline that ingests BTCUSD/ETHUSD prices and options, aligns monthly macro drivers, estimates a GARCH‑MIDAS volatility model, generates horizon‑specific forecasts (1‑day, 7‑day, 30‑day), compares them to market implied volatility to form long/short options signals, delta‑hedges exposures, and evaluates strategy performance under strict “as‑of” timing and risk limits.

### Acceptance Scenarios
1. Given configured assets (BTCUSD, ETHUSD) and data sources, When the pipeline runs end‑to‑end, Then it produces one‑step‑ahead and horizon‑specific volatility forecasts at daily frequency (and 4‑hour in robustness runs).
2. Given a selected monthly driver (e.g., VIX/BDI/GREA) and K in {12, 24, 36}, When MIDAS weights are applied, Then the long‑run component is incorporated into volatility forecasts without look‑ahead.
3. Given option IV snapshots and model forecasts, When the vol‑spread threshold |S| ≥ configured value is met, Then the system emits a long/short straddle signal on the nearest expiry ≥ target horizon.
4. Given an open options position, When delta deviates beyond tolerance or a scheduled time arrives, Then the hedging loop adjusts spot/futures to target ~0 net delta and logs costs.
5. Given walk‑forward out‑of‑sample simulation, When the backtest completes, Then metrics (Sharpe, Sortino, Drawdown, ES, hit‑rate) and attribution (theta carry vs realized‑implied) are reported with risk cap enforcement logs.
6. Given fixed seeds and configuration, When the pipeline is re‑run, Then forecasts and backtest metrics reproduce within tolerance and the integrity audit shows no look‑ahead violations.

### Edge Cases
- Missing monthly driver value at month‑end/weekends → last observation carried forward per UTC rules; audit trail recorded.
- Exchange maintenance or data gaps → positions frozen or conservative fills; documented gap‑handling and impact.
- No suitable ATM/0.5‑delta straddle available near target horizon → select next best within configured window or skip with logged reason.
- Extreme volatility/regime shift → parameter constraints respected (α, β ≥ 0; α+β < 1); risk caps throttle sizing.
- IV feed gaps or stale quotes → skip signals or widen thresholds until reliable data returns.
- Hedging blocked by liquidity or trading halts → fail‑safe unwind or hold with capped exposure and alerts.

## Requirements (mandatory)

### Functional Requirements
- FR‑001: The system MUST ingest BTCUSD and ETHUSD OHLCV at daily frequency and support 4‑hour bars for robustness.
- FR‑002: The system MUST align high‑frequency returns with a monthly driver (e.g., VIX, BDI, GREA) using configurable rules: strict vintage or causal within‑month accumulation.
- FR‑003: The system MUST compute unit‑mean short‑run volatility via GARCH(1,1) with Student‑t innovations, enforcing α, β ≥ 0 and α+β < 1.
- FR‑004: The system MUST model the long‑run component via a log‑linear MIDAS filter with Beta‑polynomial weights ϕ_k(w1, w2) over K ∈ {12, 24, 36} monthly lags.
- FR‑005: The system MUST estimate the joint model by maximum likelihood with multiple random initializations and perform rolling re‑estimation on a monthly schedule for out‑of‑sample simulation.
- FR‑006: The system MUST produce 1‑step‑ahead variance forecasts and aggregate them into horizon‑specific forecasts for 1‑day, 7‑day, and 30‑day, with documented annualization rules.
- FR‑007: The system MUST compare model‑implied volatility forecasts with market‑implied volatility to compute a vol‑spread S_{t,T} and generate long/short signals when |S| exceeds a configurable threshold.
- FR‑008: The system MUST select ATM or near‑delta‑neutral straddles with the nearest expiry ≥ the target horizon, per asset and UTC calendar.
- FR‑009: The system MUST implement a delta‑hedging loop that targets approximately zero net delta using spot or perpetual futures, with re‑hedging on a schedule and/or delta threshold.
- FR‑010: The system MUST enforce risk controls: position sizing by volatility targeting or capped Kelly, notional and turnover caps, per‑expiry exposure caps, and explicit modeling of fees, spreads, and funding costs.
- FR‑011: The system MUST evaluate forecasts (QLIKE, MSE on variance/log‑vol) and strategies (P&L, Sharpe, Sortino, Max Drawdown, Expected Shortfall, hit‑rate) and provide attribution between theta carry and realized‑implied variance.
- FR‑012: The system MUST implement integrity controls: strict as‑of information sets, walk‑forward only, freeze the historical contract universe, and UTC‑standardized calendars.
- FR‑013: The system MUST produce reproducible results given fixed random seeds and configuration, including logs sufficient for audit and leakage checks.
- FR‑014: The system MUST support parameter sensitivity studies, including thresholds, re‑hedge frequency, and driver choice, and summarize robustness findings.
- FR‑015: The system MUST provide acceptance‑criteria checks: (a) DM test p‑values for model vs baseline; (b) Model Confidence Set inclusion; (c) enforcement of risk caps with logged breaches/mitigations.

Decisions on Previously Unclear Specifications:
- FR‑016 — Standardize the primary long‑run (MIDAS) driver per asset.
	- Decision (baseline): Use BDI (Baltic Dry Index) as the sole long‑run driver for both BTCUSD and ETHUSD in the production “v1” model.
- FR‑017 — Define vol‑spread entry threshold units.
	- Decision (baseline): Express the signal in volatility points (IV points) in annualized volatility (% p.a., Black‑Scholes convention matching venue day‑count, e.g., ACT/365). Primary entry thresholds are absolute vol points; maintain z‑score gating to adapt to regime changes.
- FR‑018 — Set hedging cadence and tolerance bands.
	- Decision (baseline, hybrid):
		- Time‑based hedge at every bar close (daily or 4‑hour, matching the short‑run clock).
		- Delta‑triggered hedge intrabar if |net delta| ≥ 0.10 or underlying moves ≥ 1.5% from last hedge.
		- Tighten to |Δ| ≥ 0.05 for ≤7D expiries; keep 0.10 for longer expiries.
		- Hedge instrument: spot or perpetual futures (venue‑specific); round to lot size; include fees and funding.
- FR‑019 — Standardize the realized‑volatility estimator by regime.
	- Decision (baseline): Use jump‑robust realized variance (RV) for both daily and 4‑hour regimes.

### Key Entities (data‑involved)
- Asset Price Series: UTC‑indexed OHLCV time series for BTCUSD and ETHUSD at daily and 4‑hour frequencies.
- Options Snapshot: Per‑asset options quotes with implied volatility, greeks, expiries, and moneyness filters (ATM or ~0.5‑delta).
- Macro Driver Series: Monthly VIX/BDI/GREA (optionally BitVol/EthVol) aligned to high‑frequency bars under configured rules.
- Volatility Forecast: Short‑run g_{t,i}, long‑run τ_t, and combined σ^2 forecasts for specified horizons.
- Vol‑Spread Signal: Difference between model forecast and market implied volatility powering entries/exits.
- Trade & Hedge State: Positions in straddles, hedge instruments (spot/perps), and delta exposure over time.
- Risk & Cost Model: Configuration and logs for fees, spreads, funding, size caps, turnover, and constraint breaches.
- Evaluation Artifacts: Forecast metrics, DM/MCS outputs, backtest results, equity curves, drawdowns, and attribution.

---

## Review & Acceptance Checklist

### Content Quality
- [ ] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non‑technical stakeholders
- [x] All mandatory sections completed

### Requirement Completeness
- [x] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous where specified
- [x] Success criteria are measurable
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

---

## Execution Status

- [x] User description parsed
- [x] Key concepts extracted
- [x] Ambiguities marked
- [x] User scenarios defined
- [x] Requirements generated
- [x] Entities identified
- [ ] Review checklist passed (pending resolution of clarifications)

---
