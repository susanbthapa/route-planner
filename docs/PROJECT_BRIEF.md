# Route Planner project brief

**Baseline:** supplied brief dated 30 September 2026, reconciled with the
owner's initialization request on 1 October 2026. The latest explicit request
is authoritative.

The supplied document is preserved verbatim in
[`BASELINE_BRIEF_2026-09-30.md`](BASELINE_BRIEF_2026-09-30.md). This file is the
concise operative brief; `DECISIONS.md` records reconciliation with the later
request.

## Product direction

Route Planner should help ordinary drivers choose routes and departure times
by showing tangible trade-offs in fuel or energy, live traffic, travel time,
and ride comfort. It must not hide all outcomes in a single score or claim the
idea is unique.

The first useful delivery is a private, authenticated logger for the owner's
2016 Mercedes-Benz GLC 220d diesel. It records refuels and selected trips,
calculates defensible fuel and cost figures, supports edits, comparisons and
export, and creates evidence for a later public planner. The broader vehicle
digital twin—parts, maintenance, documents, and OBD faults—is optional and
later.

Live traffic is required in the first useful route-comparison phase, not the
initial logger. Early candidates may be manual route descriptions containing
via points, an external link, and quoted time/distance. Automated route
generation and navigation come later.

## Initial measurement product

- One vehicle profile with miles, litres, UK/imperial MPG, GBP, and
  `Europe/London` defaults.
- Refuels with time, optional odometer, litres, amount paid or pump price,
  full/partial/unknown status, source event identity, and a missing-record flag.
- Trips with date and distance plus optional matching trip-display MPG,
  duration/start time, route label, congestion, 1–5 ride rating, and notes.
- Editable history, overview, selected-trip comparison, and export.

Only make/model/year/fuel type are known. Do not invent registration, VIN,
odometer, tank capacity, engine details, or consumption. Allow incomplete trips
and preserve unknown values.

The existing `Fuel_Log.numbers` plus Apple Shortcut is the capture starting
point. Only its preview has been seen. It shows Date, Amount, Cost, Station,
Location, Rate, Current Mileage, and Mileage Delta; meanings, units, formulas,
complete rows, and Shortcut actions are unverified. Inspect a CSV/Excel export
and the Shortcut before changing capture. Preserve Numbers during validation,
reconcile imported counts/totals, use stable event IDs and safe retries, and
never place an administrative key in a Shortcut.

## Evidence principles

Label refuel-interval, trip-display, OBD-app, route-model, and driver-rating
evidence separately. Preserve timestamps, units, method, interval/coverage,
price provenance, and later import/model versions. A distance and dashboard MPG
must cover the same interval. Do not infer exact fuel from a gauge, apply a
petrol MAF formula to diesel, manufacture road features, or infer mechanical
condition or repair savings.

## Architecture direction

For a conventional repository, use a single modular Next.js + TypeScript
application with Supabase PostgreSQL/Auth, migrations, RLS, endpoint ownership
checks, and portable pure calculation modules. Keep secrets server-side. A
private ChatGPT Site remains a possible alternative host, but source ownership
and deployment are separate and no synchronization has been verified. Do not
create parallel applications.

## Ownership and boundaries

The working repository name is `route-planner`; intended GitHub owner is
`susanbthapa`, both unverified remotely. Original code defaults to MIT. Actual
journeys, locations, receipts, and account data remain private. Educatia and
all of its files, accounts, credentials, remotes, and deployments are out of
scope.

See `PHASES.md`, `DATA_CONTRACT.md`, and `DECISIONS.md` for executable detail.
