# Delivery phases

Check a box only when its evidence exists. A later phase may not be used to
paper over an incomplete current slice.

## Phase 0 — foundation

- [x] Separate empty working directory inspected and local Git initialized.
- [x] Brief, phase, data, research, decision, benchmark, status, licence, and
  ignore contracts recorded.
- [x] Local runtime and Git/GitHub state inspected without altering accounts.
- [x] Minimal architecture recommended; no starter or app screens installed.
- [x] Public remote `susanbthapa/route-planner` existence, visibility,
  authentication, and initial publication verified.

Completion: the product boundary, next slice, calculations, privacy rules, and
external evidence gaps are explicit. Phase 0 is complete locally and published.

## Phase 1A — calculations

- [ ] Select and pin supported stable Node/package versions and lockfile.
- [ ] Create a pure TypeScript domain module for units, validation, refuel
  intervals, trip estimates, aggregation, and money/price representation.
- [ ] Pass every numerical and unavailable-state fixture in `DATA_CONTRACT.md`.
- [ ] Verify edits/deletions/backdated additions can identify affected intervals.
- [ ] Document test, type-check, lint, and build evidence available in this slice.

Completion: contract tests pass without UI, database, credentials, or real data.

## Phase 1B — persistence and privacy

- [ ] Choose conventional hosting or the supported Sites workflow before the
  choice materially affects persistence/auth architecture.
- [ ] Add migrations for vehicle, refuel, and trip records with exact ownership
  and child-to-owned-vehicle constraints.
- [ ] Add authentication, RLS/grants, endpoint ownership checks, and export.
- [ ] Test anonymous denial, cross-owner reads/writes, ownership changes, and
  cross-owner vehicle references using two identities.

Completion: authenticated records persist across sessions and export without
cross-user exposure. Browser-only storage is not the real-data path.

## Phase 1C — private application

- [ ] Responsive add/edit/delete forms with quick vehicle/date defaults.
- [ ] Overview separates purchases/spending, valid interval consumption, and
  selected-trip estimates; missing coverage is visible.
- [ ] History and selected-trip comparison preserve source labels.
- [ ] Mobile-width interaction, essential workflows, build, and relevant tests
  pass with clearly synthetic fixtures.

Completion: the signed-in app is useful from phone and laptop and does not
imply every journey was logged.

## Phase 1D — existing workflow

- [ ] Inspect a private CSV/XLSX export and the actual Shortcut; confirm units,
  column meanings, formula treatment, fill status, and access through login walls.
- [ ] Preview mappings/errors/duplicates; preserve source values; reconcile row
  counts and purchase totals without committing personal rows.
- [ ] Add a scoped authenticated, user-owned Shortcut endpoint.
- [ ] Prove one actual event plus retries saves exactly once via stable event ID;
  failures are visible and Numbers remains usable during validation.

Completion: reviewed history imports correctly and the end-to-end Shortcut retry
is duplicate-safe. Otherwise 1D remains explicitly pending.

## Phase 2 — capture and calibration

- [ ] Select sustainable study trips and complete-interval coverage.
- [ ] Inspect one real dashboard/app/OBD sample and supported vehicle signals.
- [ ] Add one reliable importer with explicit units, preview, idempotency, and
  row errors; preserve raw readings.
- [ ] Attempt calibration only where driving coverage actually matches.

Completion: one real capture path works end to end without duplicates. Phone OS
and adapter facts are dependencies here, not in 1A.

## Phase 3 — live route comparison

- [ ] Recheck provider coverage, terms, retention/display, geometry matching,
  billable units, rate limits, attribution, and failure states.
- [ ] Support manual candidates and one live traffic provider with timestamps and
  live/forecast/manual status.
- [ ] Save permitted pre-trip predictions and compare one driven trip against its
  original candidate.

Completion: a real origin/destination produces honest traffic-aware comparisons,
with manual fallback and visible fuel/comfort evidence. A traffic key is needed
here, not earlier.

## Phase 4 — routing method

- [ ] Evaluate GraphHopper versus Valhalla on a bounded region and generate
  candidates with different priorities/detour constraints.
- [ ] Match directional road features and permitted traffic to actual geometry.
- [ ] Validate explainable estimates on held-out trips and report unknown coverage.

Completion: priorities change candidates meaningfully, restrictions hold, and
results disclose when existing providers are equal or better.

## Phase 5 — public beta

- [ ] Add general onboarding, documented defaults, privacy isolation, service
  budgets/quotas, graceful failure, and portable export.
- [ ] Publish source, setup, licence/attribution, calculations, and reproducible
  evaluation without private fixtures.

Completion: another person can use or self-host the app and understand limits.

## Phase 6 — optional digital twin

- [ ] Add optional parts, maintenance, documents, and OBD observations around the
  shared owned vehicle record without making them route-planning prerequisites.
- [ ] Report correlations as uncertain evidence, never diagnosis.

Completion: the connection supports useful evidence-backed questions while
remaining optional.
