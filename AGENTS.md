# Repository instructions

Read the current files in this order before acting:

1. `docs/PROJECT_BRIEF.md`
2. `docs/STATUS.md`
3. `docs/PHASES.md`
4. `docs/DATA_CONTRACT.md`
5. `docs/DECISIONS.md` and `docs/RESEARCH.md`

The latest explicit owner instruction wins over older documentation. Record a
meaningful change in `docs/DECISIONS.md` and keep `docs/STATUS.md` current.

## Scope and delivery

- Work on one named phase or slice and complete it before widening scope.
- Phase boundaries are completion checks, not requests for repeated approval.
- Ask early only when different interpretations materially change the product,
  architecture, data contract, privacy, cost, or irreversible work. Bundle no
  more than three questions. Mark unanswered optional defaults provisional.
- Use a small modular application, not microservices. Add abstractions only for
  the current slice.
- Do not modify neighbouring projects, global Git identity, account sessions,
  deployments, or credentials.

## Non-negotiable contracts

- Keep calculations pure, deterministic, testable, and independent of UI and
  persistence. Implement `docs/DATA_CONTRACT.md` exactly and target its edge
  cases rather than mirroring UI behavior in tests.
- Preserve raw observations, timestamps, units, coverage, and source/method.
  Derived values and calibrated values must remain distinguishable.
- Never average MPG directly, infer unknown fuel, assume a fill was full,
  invent vehicle specifications, or imply all driving was logged.
- Use exact decimal money handling; retain pump prices to tenths of a penny and
  round only for display.
- Personal records require durable server-side storage, authentication, owner
  checks at the data layer and endpoints, and tested isolation. Never ship a
  demo auth bypass or client/admin secret.
- Keep real trips, locations, receipts, vehicle identifiers, exports, and
  account data out of the repository. Synthetic fixtures must be explicit.
- Verify licences before reuse. GPL source such as Pumperly cannot be
  relabelled MIT; API and dataset terms are separate.
- Traffic claims require provider, retrieval time, departure context, and an
  honest unavailable/stale state. A manually entered link is not exact route
  geometry. Do not claim global route optimality.

## Phase checklist

- 0: foundation and contracts — complete; see `docs/STATUS.md`.
- 1A: calculation domain and numerical/edge-case tests — next.
- 1B: persistence, auth, ownership, RLS, and export.
- 1C: private responsive forms, history, overview, and trip comparison.
- 1D: reviewed Numbers import and authenticated duplicate-safe Shortcut flow.
- 2: sustainable capture and evidence/calibration.
- 3: manual route candidates plus one verified live-traffic integration.
- 4: candidate generation and explainable modelling with held-out evaluation.
- 5: public open-source beta and reproducible evaluation.
- 6: optional wider vehicle digital twin.

Do not implement later phases speculatively. Phone/OBD facts affect Phase 2 and
traffic credentials affect Phase 3; neither blocks Phase 1A.
