# Route Planner — project brief and phased roadmap

**Baseline:** 30 September 2026  
**Working name:** Route Planner  
**First test vehicle:** Mercedes-Benz GLC 220d, 2016  
**Intended source account:** `susanbthapa` on GitHub  
**Status:** Planning handoff. No application, repository, live integration or deployment has been created by these documents.

**Update, 30 September 2026:** The owner already maintains `Fuel_Log.numbers` through Apple Shortcuts. Its embedded preview has been inspected; underlying cells/formulas and Shortcut actions have not yet been verified. Existing capture and history are now the starting point.

## 1. What we are trying to build

Route Planner is an open-source web application that helps people choose a journey and departure time using fuel or energy consumption, traffic, travel time and ride comfort. It should explain the trade-offs in terms a driver can act on: extra minutes, estimated litres and pounds, congested stretches, and known road features.

It starts as a private application for the owner's GLC. That first application records fuel purchases, selected journeys and the car's reported consumption. It creates evidence for comparing routes and calibrating estimates. The public planner is the wider goal; the personal application is both useful in its own right and the place to test our assumptions.

The eventual connection to the car digital twin is straightforward: the same vehicle record can later hold maintenance, parts, faults and OBD observations. Route Planner must also work for someone who simply wants to plan a trip without maintaining a digital twin.

### The questions the product should answer

- What did I spend on fuel, and what does a typical journey use?
- Which of two routes would I prefer in this car, and what would that preference cost in time or money?
- Would leaving earlier or later improve the journey?
- Are repeated braking, queues or known uncomfortable road features worth avoiding on this trip?
- How much of the recommendation is supported by measurements, and how much is estimated?
- Does our recommendation improve on the options an existing planner already offers?

Longer term, the app should learn from corrected, owner-approved data. Its intelligence should appear in better estimates and decisions, with useful explanations. A language model may help interpret an import or explain a result; the numerical calculations must be reproducible independently of it.

## 2. Decisions and assumptions

| Area | Direction | Status |
|---|---|---|
| Product | Route Planner for fuel, traffic, time and ride quality | Agreed direction |
| Initial user | Owner of a 2016 GLC 220d; private personal records | Agreed direction |
| Wider audience | Other drivers, with different vehicles and preferences | Agreed direction |
| Openness | Open-source code; use open road data where practical | Agreed direction |
| Traffic | Live traffic belongs in the first useful route-comparison release | Requirement |
| Early route input | Manually record a suggested or personally chosen route | Accepted starting approach |
| Data entry | Preserve the existing fuel-entry Shortcut; add selected study trips when useful | Existing workflow confirmed; actions still to inspect |
| Source ownership | Separate `route-planner` repository under personal GitHub | Recommended default; remote has not been checked or created |
| Development | Codex implements small, explicit phases using this brief | Agreed approach |
| First delivery | Private web app usable from a phone and laptop | Agreed direction |
| Hosting | Preserve source portability; decide the first host during setup | Open implementation choice |
| Stack | For a conventional repo: Next.js, TypeScript, PostgreSQL and Supabase Auth | Recommended default, subject to existing project and deployment constraints |
| Code licence | MIT for original code is the default recommendation | Must respect licences of any reused code and all datasets |

Choices still provisional include the first execution environment (Codex repository or ChatGPT Sites), how many additional study trips the owner will log, and Route Planner versus broader car-app branding. Existing fuel capture already uses Shortcuts. The owner has asked for clarifying questions whenever the intended direction is unclear; ask where the answer changes the work and record it in the decision log.

“A ChatGPT website” means an app that can be built with ChatGPT/Codex and opened in a browser. ChatGPT Sites is a possible hosting route. Personal GitHub source ownership and hosting are separate decisions. If Sites is chosen, check its supported source and deployment workflow before promising automatic GitHub synchronisation. Do not maintain two competing implementations.

The user's Educatia project may be on the same machine. Keep its repository, credentials, environment, deployment and global Git settings untouched. Use repository-local configuration where needed.

## 3. What the research established

The broad concept already exists in several forms. These findings come from public product documentation and project READMEs; route accuracy and claimed performance have not been independently tested.

| Product or project | Relevant overlap | Research implication |
|---|---|---|
| Google Maps | Engine-type eco-routing includes traffic, hills and stop-go patterns [R1] | Fuel plus traffic alone is an established feature |
| ViaMichelin | Vehicle-specific consumption/cost information and economic route options; live traffic [R2–R3] | An essential benchmark for petrol and diesel journeys |
| A Better Routeplanner | EV-specific models, charging, live data and alternative routes [R4] | Study its vehicle modelling and planning experience |
| TomTom routing | Traffic-aware eco routes, combustion consumption models and evaluation of existing routes [R5] | A candidate benchmark/provider; custom fuel modelling is already commercially available |
| Drivelines | Advertises car-specific route preferences, surface/traffic scoring and avoidance of speed humps [R6] | Close overlap with the ride-quality idea; practical capability needs checking |
| Smoothr | Advertises smoother-road navigation; its reviewed page describes private early access [R7] | Similar positioning exists, but a landing-page claim is not performance evidence |
| Pumperly | Open-source route planning with fuel stations and fuel prices [R8] | Review before building fuel-stop features; its code uses GPL-3.0 |
| PathFinder | Open repository describing road-quality scoring of route alternatives [R9] | Relevant technical reference, not established proof of coverage or accuracy |

**Working opportunity to test:** an accessible, transparent comparison of fuel, time and comfort for ordinary car journeys, calibrated to the vehicle and supported by identifiable road observations. This is a hypothesis. There is no verified claim that no competitor does it.

There are two independent reasons to continue: the owner may find the personal application useful, and a public product may prove useful after benchmarking. A lack of a unique commercial gap does not erase the value of the personal or open-source project.

## 4. The first application: useful with modest input

### Existing fuel log and Shortcut

The Numbers preview shows `Date`, `Amount`, `Cost`, `Station`, `Location`, `Rate`, `Current Mileage`, `Mileage Delta`. Location visibly contains fuel-brand names. Confirm Station's meaning. Amount appears to be litres and Rate appears to be cost divided by amount; confirm units before import. Earlier odometer cells are incomplete and no full/partial field is visible. Store historical fill status as **unknown** unless the owner can confirm it. Never infer a full tank from purchase size. A mileage delta calculated against an earlier blank is not a valid travelled distance.

The revised first capture workflow is:

1. Inspect the actual Shortcut and a CSV or Excel export. The embedded preview establishes layout, not every record or formula. Numbers can export a separate copy [R21].
2. Import history with a mapping preview, explicit units, duplicate review and reconciled counts/purchase totals. Preserve original source values privately. Derived Rate/Mileage Delta fields are not authoritative inputs for consumption.
3. Once the private app works, adapt the Shortcut to send the same entry to an authenticated app endpoint. Shortcuts supports JSON POST requests [R22]. Use a scoped, revocable user credential or equivalent supported authentication, never a database administration key. Check access through any private hosting login wall.
4. Generate one stable event ID per new fill and reuse it on retries. If temporarily writing to both Numbers and the app, show which destination succeeded and avoid duplicates. Historical imports need their own matching rules with ambiguous cases reviewed.

Keep the current Numbers workflow usable during validation. Website forms support corrections and extra trips without requiring duplicate ongoing fuel entry. Retain records with missing odometers for spending history. Use full/partial/**unknown** fill status throughout the data model. Only known full endpoints can anchor full-to-full calculations. No automatic sync, Shortcut modification or source-workbook change has been made by this planning update.

**Phase change:** Phase 1 now includes **1D — Existing history and Shortcut connection**, after the private app slices 1A–1C. It completes only when a reviewed export imports correctly and an actual Shortcut event and retry save exactly once. Do not treat 1D as complete without the source export and Shortcut. OBD remains a later optional capture improvement in Phase 2.

### Vehicle setup

Start with one vehicle: Mercedes-Benz GLC 220d, model year 2016, diesel. Default display units are miles, litres, UK/imperial MPG, GBP and Europe/London time. Make units explicit and preserve the original unit on imported values.

Do not invent its odometer, tank capacity, engine variant, registration, VIN or fuel economy. Mechanical specifications can be added later if their source and relevance are known. Fuel economy can be learned from records rather than requiring a long setup form.

### Refuel entry

The core entry is date/time, odometer, litres purchased, total paid and whether the tank was filled to full. Prefill the vehicle and date. If the user enters pump price rather than total paid, calculate the other value and clearly identify it as derived. Notes and station name are optional.

Allow partial refuels and a “records missing since last fill” flag. Missing records must make the affected interval unsuitable for consumption calculations; they must not silently disappear from the denominator.

### Selected trip entry

Require a trip date and distance. If the user knows the matching trip-display MPG, use it to estimate litres. Let them save a trip without a fuel reading; show fuel as unknown. Optional fields: start time, duration, route label, start/end odometer, departure context, congestion, smoothness rating and a short note.

For a study trip, the distance and MPG must refer to the same trip-computer interval. Record whether the reading is “from start” or “from reset” when known. A longer cumulative reading cannot be assigned to one short trip. The GLC manual documents these trip computer modes [R10].

Choose a consistent simple comfort scale, initially 1–5 with labelled endpoints. Keep subjective ride rating separate from measured speed or mapped bumps. Ratings are comparable mainly within one person's use until more validation exists.

### First screens

1. **Overview:** fuel spending, economy across valid refuel intervals, logged trips, coverage and the next useful action.
2. **Add refuel / add trip:** quick forms, sensible defaults, edit/delete, clear validation.
3. **History and comparison:** recent records; compare selected trips by distance, time, estimated litres, cost and rating.
4. **Vehicle and data:** units, source notes, export and account controls.

Expose the working controls immediately on mobile. Avoid a marketing homepage for the private app. A successful ordinary refuel entry should take roughly 30 seconds; that is a usability target to test, not a proven time saving.

### Useful output even before routing

- Fuel purchases by month, labelled as spending.
- Economy over complete refuel intervals, with the distance and dates covered.
- Estimated fuel for logged trips, without implying that all driving has been logged.
- Repeated-journey comparisons with sample counts and differences in conditions.
- Obvious input issues and missing data surfaced for correction.

## 5. Fuel measurement rules

### Full-to-full calculation

Let A be a known full refuel and B the next known full refuel. If all refuels between them are recorded:

- Distance = odometer at B minus odometer at A.
- Fuel attributed to the interval = all litres added **after A through and including B**.
- The litres purchased at A are excluded: A establishes the starting full tank.
- Partial refuels between A and B are included in the sum.
- An unknown or missing fill invalidates the interval until corrected.

This is an estimate of consumption over the interval. Filling variation, odometer error and recording errors prevent it being laboratory ground truth. It does not determine the fuel used on each constituent journey.

### Units and equations

Use `1 imperial gallon = 4.54609 litres` and `1 mile = 1.609344 km`.

```text
UK MPG = miles × 4.54609 / litres
L/100 km = litres × 100 / kilometres
Trip litres estimated from display = trip miles × 4.54609 / displayed UK MPG
Estimated trip cost = estimated litres × applicable GBP per litre
```

US MPG requires a different gallon conversion. Never infer the unit from the number alone. Missing or zero distance/MPG is not a valid calculation input.

**Do not average MPG arithmetically.** Combine compatible records by summing distance and estimated fuel first, then calculate aggregate MPG. Do not combine overlapping trips or count a dashboard estimate and its later OBD import as two separate journeys.

### Required calculation examples

| Case | Expected behaviour |
|---|---|
| Full at 10,000 mi; partial 20 L at 10,100; full 30 L at 10,400 | 400 mi / 50 L = 36.36872 UK MPG; fuel bought at 10,000 is excluded |
| First-ever full refuel with no earlier full reference | Store purchase; interval consumption is unavailable |
| 20 mi at 40 UK MPG | 2.273045 L, clearly estimated from the trip display |
| Same trip valued at £1.50/L | £3.41 after final currency rounding |
| 20 mi at 40 MPG and 20 mi at 20 MPG | Combined 26.6667 UK MPG, not 30 |
| A known missing refuel in an interval | No valid consumption result for that interval |
| Missing fuel price | Show litres if known; cost remains unknown |
| A backdated refuel is added or corrected | Recompute affected intervals in chronological order |
| A trip without MPG | Store the journey; fuel remains unknown |

Use decimal money representation or an equivalent exact approach. Pump prices may include tenths of a penny per litre; do not round early. Retain input precision and round for display.

Fuel bought this month is not necessarily fuel consumed this month. Likewise, trip cost based on a chosen price is an estimate, not the cash paid at a filling station. Record the price used, its date and source. Do not silently revalue historical trips using today's fuel price.

A tank gauge or remaining-range display is too coarse to treat as a trip fuel meter. Phase 1 should not claim to know the exact fuel remaining in the tank.

### Calibration

Only compare a full-to-full total against trip/OBD estimates when their coverage matches the same interval. If there is unlogged driving, apparent disagreement is not evidence of sensor bias. A later correction factor may be calculated from several suitable intervals, but retain raw readings, correction version and corrected estimate separately.

## 6. Data acquisition and evidence

| Source | What it supports | Limitation |
|---|---|---|
| Refuel receipt + odometer | Consumption across a complete interval; actual spending | Does not identify individual trip fuel |
| Matching distance + dashboard MPG | Per-trip fuel estimate with minimal effort | Vehicle estimate; interval and units must match |
| OBD app export | Potential time series for speed, engine state and fuel-related values | Supported signals and calculation methods must be verified on this GLC |
| Phone GPS trace | Driven path, movement and time | No direct fuel measurement; background collection depends on platform |
| User ride rating | Whether the journey felt comfortable or frustrating | Subjective and affected by speed, weather and expectations |
| Routing/traffic provider | Candidate routes and live or forecast conditions | Licence, freshness, coverage and matching to the chosen path matter |
| OpenStreetMap | Road geometry and mapped road features | Unmapped surface or bump information means unknown, not smooth |

OBDLink documents CSV logging and vehicle-dependent fuel calculations; Car Scanner documents data recording/export [R11–R13]. This confirms a possible import route, not that a particular adapter will expose accurate fuel rate on this diesel.

First inspect one actual recording and its supported signals. Do not recommend a purchase or design around an assumed PID. Phone OS and adapter compatibility must be checked when that phase begins. A petrol air-flow formula must not be applied blindly to a diesel. Fuel reported or estimated by an OBD app is not automatically more accurate than the dashboard.

A web app alone does not give reliable continuous Bluetooth/OBD recording or background GPS on every phone. Use an existing recording app and import first. A native companion can be evaluated later if manual import becomes the real bottleneck.

Photo capture can later reduce typing: extract candidate fields, retain the private original when appropriate, and ask the user to review before saving. Do not put an unreviewed OCR result into a trusted consumption calculation.

### Minimum record design

Implement only the current phase's tables. Keep these boundaries in mind:

| Record | Core information |
|---|---|
| Vehicle | Owner, label, model/year/fuel type, unit preferences |
| Refuel | Vehicle/owner, event time, odometer/unit if known, litres, money, full/partial/unknown, missing-record flag, source event identity |
| Trip | Vehicle/owner, event time, distance, duration if known, route label, optional fuel readings, subjective conditions |
| Observation | Value, unit, source/method, recorded time, relevant interval; may initially be fields on trip/refuel |
| Route plan — later | Origin/destination labels or coordinates, departure, user constraints |
| Route candidate — later | Provider, retrieval time, distance/time, geometry when permitted, route identity, live/forecast status |
| Estimate — later | Input references, output, model version, provenance and coverage |
| Import batch — later | File hash, format/mapping version, row errors, duplicates, links to imported records |

Use clear source labels such as “refuel interval”, “trip display estimate”, “OBD-app estimate”, “route model estimate” and “driver rating”. A mapped hump count should read “mapped humps”, with coverage information. Avoid an invented confidence percentage.

Store event timestamps consistently and retain timezone context. Display Europe/London by default, including daylight saving. Owner checks apply to related records as well as parent rows. A trip must never reference another user's vehicle.

## 7. Routing and traffic: the intended behaviour

### Manually chosen routes are supported

Initially, a user can enter a route name, notable roads/via points, external link and the other planner's quoted distance/time at a specified departure time. This is sufficient for a useful manual comparison record.

A Google/Waze share link or a screenshot does not guarantee access to the exact route geometry. Until a trace is obtained legitimately or the route is reconstructed and checked, identify it as a route description. Do not claim exact hump counts or surface coverage for it. Provider content and generated map data retain their own terms [R14].

### Live traffic is an early requirement for route comparison

The initial personal logger can ship without a routing feed. The first useful route-comparison release must support live traffic, plus an explicit manual-entry mode. A manual result is user-entered and timestamped; it is not an automatic live integration.

Candidate providers include TomTom and HERE. A provider's traffic-aware route output may be the simplest first integration. OpenStreetMap routing plus a separate flow feed requires map matching, direction checks, freshness handling and access to usable data, not merely a coloured traffic overlay [R5, R15].

Provider selection must examine:

- UK coverage, current-flow and future-departure capabilities;
- evaluation of a user-chosen path versus replacement with a different route;
- display, retention, caching, derived-data and redistribution rights;
- billable units per plan, alternative-route requests and refreshes;
- rate limits, a budget cap, failure handling and source attribution.

Make one provider work well before adding more. If traffic fails, display a dated last result only when permitted, or explicitly show traffic unavailable. Never label an ordinary free-flow estimate as live.

### Route objectives

Show distinct trade-offs for time, fuel and comfort. Users can set a maximum acceptable detour or extra time. Ranking the returned candidates is an initial comparison method; it does not prove an optimal route exists among those candidates.

Later, generate candidates under different road costs using an open routing engine. Evaluate GraphHopper and Valhalla against actual required data and customisation; both are relevant foundations [R16–R17]. Do not implement a road-network engine from scratch.

Fuel and comfort are separate outcomes. More continuous driving may help, but a longer/faster route is not automatically more economical. Live segment-average speed does not reveal every acceleration and stop. Road surface labels do not measure suspension vibration. Account for these limits rather than manufacturing precision.

Start with explainable calculations and observed speed/road categories. Add model complexity only when it improves performance on held-out journeys. Keep underlying components visible so the driver can see why a route is preferred. Do not use routing data to diagnose DPF condition, predict repair savings or guarantee vehicle health.

## 8. Technical direction

For a normal standalone GitHub project, the default is a single TypeScript application using Next.js, with Supabase PostgreSQL and Auth for durable private records. Select supported dependency versions during implementation and pin them. Use the existing lockfile if a project already exists.

Use a small domain module for units, refuel intervals and calculations, kept independent of the UI and database. This makes the important logic testable and reusable. Keep provider-specific routing and import code behind small interfaces when those integrations are actually added; a large plugin framework is unnecessary now.

Use database migrations and per-user authorisation. Supabase's row-level security provides one mechanism for this [R18]. Test anonymous access, access to another user's records, updates that change ownership and references to another owner's vehicle. Server-side secrets must not be present in client bundles or public exports.

Do not use browser storage as the only durable store for real personal data. A deliberately separate synthetic demo is useful for running without credentials. It must say “Demo” and must never masquerade as the user's saved data.

Later maps can use an open renderer such as MapLibre with a permitted tile service. Open map data does not imply unlimited use of a public tile, geocoding or routing server. Review hosting/service policies before depending on community demo endpoints.

If ChatGPT Sites is selected, follow its supported starter, authentication and persistence workflow rather than forcing an incompatible deployment. Record the equivalent stack and source ownership arrangement in an architecture decision. Preserve calculation logic and exported data formats. Do not silently substitute a new stack merely because a template is available.

## 9. Phases and completion checks

### Phase 0 — initialise and settle the foundation

**Purpose:** Give Codex enough durable context to execute without rediscovering the product at every turn.

**Outputs:** Separate working directory/repository; project brief; phase checklist; source ledger; decision log; data/units contract; initial benchmark template; appropriate licence notice for original work.

Inspect the actual repository and available runtime before choosing versions. Document the hosting default and what remains unverified. Do not change global Git credentials or modify Educatia. Local preparation can proceed without cloud keys.

**Done when:** The scope, first implementation slice, calculation rules and remaining external dependencies are unambiguous. No market leadership, sensor support or traffic licensing claim is treated as verified without evidence.

### Phase 1 — private measurement MVP

**Purpose:** Make the app worth using before advanced routing exists.

Implement in four bounded slices:

- **1A: Domain calculations.** Units, validation, full/partial refuel intervals, trip estimates, weighted aggregation and the numerical examples above.
- **1B: Private persistence.** Vehicle/refuel/trip records, migrations, account access, ownership checks and export. Verify with two test identities before real data is used.
- **1C: Working interface.** Fast forms, editable history, useful overview, selected-trip comparison and responsive mobile layout. Use synthetic fixtures separately from real data.
- **1D: Existing workflow.** Import reviewed Numbers history and adapt the existing Shortcut with authenticated submission, stable IDs and safe retries, as specified in section 4.

**Done when:** A user can sign in, save/edit/retrieve records across sessions, obtain correct calculations, distinguish spending from consumption, compare selected trips and export their records. The reviewed history imports correctly and an actual Shortcut event/retry saves once. Missing data remains visible. Build, relevant numerical tests and ownership checks pass, with a real mobile-width interaction check. Report 1D as pending if its source inputs or end-to-end checks are unavailable.

### Phase 2 — reduce effort and improve evidence

**Purpose:** Find a sustainable way to collect enough data.

Use a few selected repeat journeys and complete refuel intervals. Identify the actual dashboard screens and, if an adapter is available, inspect one export. Add one tested CSV importer with preview, explicit unit mapping, duplicate handling and row-level error reporting. Add photo-assisted entry only if it measurably reduces effort and there is an available extraction service.

**Done when:** At least one real chosen capture workflow works end to end. Re-importing does not duplicate journeys. Raw readings remain available after correction. The app displays the coverage needed before attempting interval calibration.

**Data gate:** If OBD cannot provide trustworthy fuel-related values, continue using dashboard/refuel evidence. No hardware-dependent feature should block the useful app.

### Phase 3 — compare routes with live traffic

**Purpose:** Turn the logger into a planning and evaluation tool.

Add route plans, manual candidate entry and one live provider selected through the checklist in section 7. Link a driven trip to the candidate selected before departure. Save permitted predictions before the trip so later results do not replace the original forecast. Show departure time, retrieval time and whether data is live, forecast or manually entered.

**Done when:** A real origin/destination can produce comparable traffic-aware alternatives; a manual alternative can be recorded; results expose fuel estimate method and comfort-data coverage; provider failure is honest; one completed trip can be compared with its original prediction. Explain when an external navigation handoff may recalculate the route.

**Benchmark gate:** Check whether Google, ViaMichelin, TomTom and the most relevant comfort-focused products already satisfy the same need before committing to a new public routing engine.

### Phase 4 — develop and validate our routing method

**Purpose:** Find routes and recommendations that offer a demonstrable benefit.

Compare GraphHopper and Valhalla using a bounded regional dataset. Generate alternatives using distinct priorities and detour constraints. Combine permitted traffic data, road features and a transparent vehicle consumption model. Validate road-feature matching on known local routes, including unmapped features and parallel roads.

**Done when:** Candidate generation responds meaningfully to user priorities, restrictions are respected, fuel estimates are tested on held-out trips, and the engine can explain both improved recommendations and cases where an existing provider is as good or better. A provider or engine change must not lose the user's own records.

### Phase 5 — public open-source beta

**Purpose:** Make Route Planner useful to other drivers.

Add simple vehicle onboarding, documented defaults and privacy-preserving account separation. Publish the code, setup instructions, licence/attribution notes, calculation documentation and evaluation results. Support portable exports and a self-hosting path. Operate live services within a known budget with quotas and graceful failure.

**Done when:** Another person can run the project or use the hosted beta, understand its limitations, keep their records private and reproduce the core calculations. No actual personal trips, credentials or imported proprietary datasets are shipped as fixtures.

### Phase 6 — connect the wider digital twin

**Purpose:** Bring trip evidence together with car history.

Extend the shared vehicle record with maintenance, replaced/planned parts, service documents and OBD scans. Explore whether changes in measured economy correlate with maintenance or usage, while reporting uncertainty. Keep this optional for a person who only wants route planning.

**Done when:** The connection produces useful questions or comparisons supported by records. Mechanical diagnoses and repair claims require evidence beyond a route score.

## 10. Research and validation protocol

Start locally with 10–15 representative origin/destination cases: urban, suburban, motorway and mixed. Record alternatives at comparable departure times. At least some cases should contain a known smoother alternative or mapped traffic-calming features. Sample size is a practical discovery target, not statistical proof.

For selected repeated drives, record the driven path/route identity, timestamp, distance, travel time, matching dashboard or imported fuel estimate and driver rating. Where feasible, alternate route order and compare similar traffic, weather, engine-start condition and vehicle load. Do not treat two uncontrolled journeys as causal evidence.

Use three tests:

1. **Personal usefulness:** Is logging sustainable, and does the app answer a question the owner cares about?
2. **Data feasibility:** Can we obtain and legally use sufficient traffic, road-feature and fuel information at an acceptable cost?
3. **Public value:** Do users repeatedly choose a better-understood route or obtain a measured benefit compared with existing products?

Evaluate journey-time and fuel prediction error, unknown-data coverage, differences from existing route choices and user preferences. Report fuel/ride/time separately before introducing a combined score. Keep test journeys out of the data used to tune a model. Small samples should show individual results and counts, not broad performance claims.

The next unresolved facts are practical: first host/source workflow; phone OS; an existing OBD adapter, if any; the exact trip display and units; one sample journey/export; traffic-provider terms and costs; and local road-feature coverage. Phase 0 and much of Phase 1 can proceed before these are all answered.

## 11. Working with Codex

Use the companion initialization prompt to establish the project. Then implement one named slice at a time. Keep a short checked-in status file with completed work, commands/results, known limitations and the next slice. Update the decision log when evidence changes a choice.

A phase check is a definition of completion, not a request for permission after each small edit. Codex should finish the selected scope and make routine reversible choices autonomously. Paid service commitments, unavailable credentials or incompatible platform requirements need a concrete explanation when they actually arise.

Ask concise questions when ambiguity changes the product, architecture or data requirements. Bundle up to three related choices and explain their practical effects. If an optional question is unanswered, state a provisional default and continue independent work. Ask a fresh clarification when new evidence or a later instruction makes the direction unclear; do not silently reinterpret the goal.

Do not promise that all unknowns can be resolved in a prompt. Sensor availability, meaningful route improvements and live-feed licensing require evidence. The prompt's job is to make those checks explicit and prevent assumptions becoming hidden facts.

## Sources

Reviewed for this planning baseline on 30 September 2026. Availability, pricing and terms should be rechecked when an integration is implemented. Product and repository claims are attributed to their authors.

- **R1 — Google eco-routing:** https://support.google.com/maps/answer/11470237?hl=en-GB
- **R2 — ViaMichelin route and vehicle costs:** https://www.viamichelin.com/routes
- **R3 — ViaMichelin traffic and route options:** https://www.viamichelin.com/magazine/article/application-viamichelin-for-happy-motoring
- **R4 — A Better Routeplanner:** https://abetterrouteplanner.com/home
- **R5 — TomTom Routing API:** https://docs.tomtom.com/routing-api/documentation/tomtom-orbis-maps/v2/product-information/introduction
- **R6 — Drivelines:** https://drivelines.app/
- **R7 — Smoothr:** https://www.smoothr.app/
- **R8 — Pumperly repository:** https://github.com/GeiserX/Pumperly
- **R9 — PathFinder repository:** https://github.com/Ep1cGaimer/PathFinder
- **R10 — 2016 GLC owner's manual (market-specific equipment may differ):** https://www.mbusa.com/content/dam/mb-nafta/us/owners/manuals/2016/operators/MY16_GLC_Operator.pdf
- **R11 — OBDLink logging:** https://support.obdlink.com/support/solutions/articles/43000709894
- **R12 — OBDLink fuel calculation settings:** https://support.obdlink.com/support/solutions/articles/43000682239-edit-your-vehicle-settings
- **R13 — Car Scanner recording/export:** https://www.carscanner.info/records/
- **R14 — Google Routes usage policies:** https://developers.google.com/maps/documentation/routes/policies
- **R15 — HERE Traffic flow:** https://docs.here.com/traffic-api/docs/flow
- **R16 — GraphHopper custom models:** https://github.com/graphhopper/graphhopper/blob/master/docs/core/custom-models.md
- **R17 — Valhalla costing:** https://valhalla.github.io/valhalla/sif/
- **R18 — Supabase row-level security:** https://supabase.com/docs/guides/database/postgres/row-level-security
- **R19 — OpenStreetMap traffic calming:** https://wiki.openstreetmap.org/wiki/Key:traffic_calming
- **R20 — OpenStreetMap copyright and data licence:** https://www.openstreetmap.org/copyright
- **R21 — Numbers export formats:** https://support.apple.com/en-gb/guide/numbers/tan3b922d4ad/mac
- **R22 — Shortcuts API requests:** https://support.apple.com/guide/shortcuts-mac/request-your-first-api-apd58d46713f/mac
