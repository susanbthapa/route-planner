# Project status

**Updated:** 1 October 2026

**Current phase:** Phase 0 complete and published

**Next slice:** Phase 1A — pure domain calculations

## Completed

- Confirmed `/Users/susanthapa/Code/Car` was empty, separate from nearby
  Educatia files, and not previously a Git repository.
- Read the supplied 387-line brief at
  `/Users/susanthapa/Downloads/Route_Planner_Project_Brief_and_Phases (1).md`
  preserved it verbatim as `docs/BASELINE_BRIEF_2026-09-30.md`, and reconciled
  it with the later owner request in repository documentation.
- Added project/phase/data/research/decision/benchmark/status contracts, MIT
  notice, privacy-oriented ignore rules, and a secret-free environment example.
- Recorded the conventional modular Next.js + TypeScript + Supabase default
  without installing a starter, dependencies, application screens or services.
- Initialized a local Git repository on branch `main`.
- Authenticated GitHub CLI as `susanbthapa` without logging out the other
  account, created the new public `susanbthapa/route-planner` repository, and
  published this Phase 0 foundation to `origin/main`.
- Rechecked selected official/current source pages for Google eco-routing,
  TomTom routing, OBDLink logging/settings, Supabase RLS, GraphHopper and
  Valhalla. Product statements remain attributed and untested here.

## Verified environment and state

- Node.js `v24.16.0`, npm `11.13.0`, Git `2.24.3 (Apple Git-128)`.
- GitHub CLI exists at `/usr/local/bin/gh`.
- No application, lockfile, dependency tree, test suite, database, application
  auth, deployment, imported private record, API key or hardware integration
  exists.
- The public source remote is verified as
  `https://github.com/susanbthapa/route-planner`; local `main` tracks
  `origin/main`.
- A package-registry version lookup produced no usable evidence; dependency
  versions remain deliberately unselected until Phase 1A.

## Limitations / evidence still required

- A CSV/XLSX export and actual Apple Shortcut are absent. Their fields, units,
  formulas, fill status, source count/totals, event identity and login-wall
  behavior remain unverified. This blocks only Phase 1D completion.
- Hosting choice may affect Phase 1B. Ask then whether to proceed with the
  conventional GitHub/Supabase path (recommended) or a confirmed Sites workflow.
- Phone OS, adapter availability and GLC-supported PIDs belong to Phase 2.
- Traffic-provider keys, pricing, coverage and permissions belong to Phase 3.
- No real measurement, provider accuracy, comfort coverage or product advantage
  has been validated.

## Exact Phase 1A handoff

Use this prompt in the repository:

> Implement Phase 1A only from `AGENTS.md`, `docs/DATA_CONTRACT.md`, and
> `docs/PHASES.md`. First verify supported stable Node, Next.js, TypeScript and
> test-runner versions, then create and pin the smallest compatible TypeScript
> setup and lockfile. Implement pure UI/database-independent units, validation,
> full-to-full refuel intervals, trip fuel estimates, compatible weighted
> aggregation, and exact decimal price/cost behavior. Cover every required
> fixture and unavailable state, including affected-interval behavior after
> edits/deletions/backdated additions. Use synthetic data only. Run targeted
> tests and available type/lint/build checks, update `docs/DECISIONS.md` and
> `docs/STATUS.md`, and do not implement persistence, auth, screens, import,
> traffic or OBD work.

The Phase 0 source is published. Keep future personal measurements, exports and
credentials out of Git history even though the code repository is public.
