# Journey benchmark template

Use one record per planned candidate and link candidates that belong to the
same comparison. Do not store real personal journey data in this repository.
This template defines fields; operational records belong in the private store.

## Comparison context

| Field | Value |
|---|---|
| Comparison ID / version | |
| Origin/destination labels or private references | |
| Requested departure/arrival and timezone | |
| Capture/retrieval timestamp | |
| Vehicle/profile version | |
| Weather, load, engine-start context if known | |
| User priorities and maximum detour | |
| Notes / known uncontrolled differences | |

## Candidate/provider result

| Field | Value |
|---|---|
| Candidate ID and route label | |
| Source/provider + API/model version | |
| Live / forecast / manual / stale / unavailable | |
| Provider retrieval time and traffic basis | |
| External link; permitted route identity/geometry reference | |
| Via points / notable roads / direction | |
| Distance + unit | |
| Predicted duration and arrival | |
| Predicted delay / congestion evidence | |
| Fuel/energy estimate + unit | |
| Fuel estimate method/source/coverage | |
| Documented price, effective date/source, estimated cost | |
| Mapped comfort features by type and coverage/unknowns | |
| Explanation of time/fuel/comfort trade-offs | |
| Provider terms/retention constraints relevant to saved fields | |

## Driven outcome

| Field | Value |
|---|---|
| Linked candidate and whether navigation recalculated | |
| Actual start/end and duration | |
| Driven route identity/trace source and permitted storage | |
| Distance + unit | |
| Matching dashboard MPG mode/unit or OBD-app evidence | |
| Estimated litres + evidence label/model version | |
| Driver ride rating (1–5) and notes | |
| Observed congestion/stops (do not infer from average speed) | |
| Coverage gaps / unlogged driving | |
| Prediction errors: time, distance, fuel where comparable | |

## Comparison summary

Report time, fuel/cost and comfort separately. Include sample counts, unknown
coverage and individual results for small samples. Record whether the candidate
was selected and why. Never claim causal improvement from uncontrolled pairs or
global optimality from a finite candidate set. Hold out evaluation journeys
from any later model tuning.
