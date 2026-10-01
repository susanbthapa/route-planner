# Route Planner

Route Planner is an open-source project for comparing driving routes and
departure times using explicit trade-offs between fuel or energy, traffic,
travel time, and ride comfort. It starts as a private measurement application
for a 2016 Mercedes-Benz GLC 220d diesel and may later become a public route
planner. It does not claim that this concept is unique.

## Current status

Phase 0 is complete: this repository contains the product, evidence, data, and
delivery contracts needed to begin implementation. It is **not a functioning
application**. No remote repository, deployment, database, authentication,
traffic provider, imported journey history, or OBD integration has been
created or verified.

The next bounded slice is **Phase 1A — domain calculations**. See
[`docs/STATUS.md`](docs/STATUS.md) for the exact handoff.

## Intended architecture

The provisional conventional-hosting architecture is one modular Next.js +
TypeScript application, Supabase PostgreSQL/Auth for durable private records,
and pure framework-independent calculation modules. Supported stable package
versions will be checked and pinned when Phase 1A starts; Phase 0 deliberately
installs no starter or dependencies.

## Start here

These commands work now and require no credentials:

```sh
git status --short --branch
node --version
npm --version
```

Before changing code, read `AGENTS.md`, `docs/PROJECT_BRIEF.md`,
`docs/DATA_CONTRACT.md`, `docs/DECISIONS.md`, and `docs/STATUS.md`. There is no
development server or test command yet because no application code exists.
The supplied planning document is preserved verbatim at
`docs/BASELINE_BRIEF_2026-09-30.md`; the shorter project brief and decision log
record how the latest owner request was applied.

## Privacy and licence

Original source code is intended for release under the MIT License. Actual
journeys, locations, receipts, account data, exports, and credentials are
private and must never be committed as fixtures. Reused source, datasets, map
data, and API output retain their own licences and terms.
