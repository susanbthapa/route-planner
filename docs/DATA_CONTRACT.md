# Data and calculation contract

## Defaults and observations

- Display defaults: miles, litres, UK/imperial MPG, GBP, `Europe/London`.
- Constants: `1 imperial gallon = 4.54609 L`; `1 mile = 1.609344 km`.
- Store original values, explicit units, timestamps/timezone context, source,
  method, coverage interval, and later model/import version. Unknown stays null/
  unknown; it is never converted to zero.
- Evidence labels: `refuel interval`, `trip-display estimate`, `OBD-app
  estimate`, `route-model estimate`, and `driver rating`.
- Raw, derived, and calibrated values are distinct records or fields. A later
  import referring to the same journey must not create a second journey.

## Minimum conceptual records

`Vehicle` belongs to one authenticated owner and holds label, known vehicle
facts, and unit/timezone preferences. `Refuel` and `Trip` belong to that owner
and must reference a vehicle owned by the same owner. Persistence design must
enforce both parent ownership and child references.

A refuel contains date/time; optional valid odometer and its unit; positive
litres; exact money or pump unit price; `full | partial | unknown`; source event
identity; and whether records are known missing since the previous fill. A trip
contains date and positive distance plus optional matching trip-display MPG,
duration/start time, route label, congestion, ride rating 1–5, and notes.
Incomplete trips may be stored; unavailable calculations remain unavailable.

## Full-to-full interval

For known full fills A and B:

1. `distance = odometer(B) - odometer(A)`.
2. `litres = sum(all refuels after A through B inclusive)`; exclude litres at A.
3. Include partial refuels between A and B.
4. Calculate only when endpoints have compatible valid odometers, distance is
   positive, all relevant fill records are complete, and no missing-record flag
   invalidates coverage. Unknown fill status is not a full endpoint.
5. A first full fill establishes a baseline and yields no interval result.
6. Edits, deletion, or backdated insertion require chronological recomputation
   of affected neighbouring intervals.

The result is an interval estimate with filling/recording error, not a per-trip
measurement or laboratory truth.

## Formulae and validation

```text
UK MPG = miles * 4.54609 / litres
kilometres = miles * 1.609344
L/100 km = litres * 100 / kilometres
trip litres = trip miles * 4.54609 / matching UK MPG
estimated trip cost = estimated litres * documented GBP/L
```

US MPG must use an explicitly different gallon conversion; never infer MPG kind
from its magnitude. Reject zero/negative MPG, distance where a calculation
requires positive distance, nonpositive litres, decreasing/invalid odometers,
and incompatible units. A missing input produces an unavailable result with a
reason, not a fabricated number.

Aggregate compatible, nonoverlapping observations by summing distance and
litres first, then compute MPG. Never average MPG values. Never combine two
evidence records for the same journey as if they were distinct travel.

## Cost and precision

Represent money and pump prices exactly (for example integer minor/sub-minor
units or a decimal library), not binary floating point. Retain pump prices to
tenths of a penny. Store which price, source, and effective date valued a trip;
never silently revalue history. Missing price means unknown cost. Round only at
the display boundary using an explicitly tested rule.

Fuel purchased/spending, refuel-interval consumption, and selected-trip
estimates are different dashboard measures. Fuel purchased in a month is not
necessarily fuel consumed that month. Selected trips do not establish complete
driving coverage.

## Required fixtures

| Input | Expected result |
|---|---|
| Full at 10,000 mi; partial 20 L at 10,100; full 30 L at 10,400 | 400 mi / 50 L = **36.36872 UK MPG**; exclude fuel at first full |
| 20 mi at 40 UK MPG | **2.273045 L** estimated |
| Above at documented £1.50/L | **£3.41** displayed; retain unrounded internals and price provenance |
| 20 mi at 40 UK MPG + 20 mi at 20 UK MPG | **26.6667 UK MPG** aggregate, not 30 |
| First full fill | Purchase stored; consumption unavailable: no baseline interval |
| Missing refuel/records | Affected interval unavailable: incomplete coverage |
| Missing price | Litres may be shown; cost unavailable |
| Unit mismatch | Calculation unavailable until explicitly converted/resolved |
| Invalid odometer | Interval unavailable with validation reason |
| Incomplete trip/no MPG | Trip stored; fuel and dependent cost unavailable |

## Matching and calibration

A distance and dashboard MPG must describe the same trip-computer interval.
Never attribute a cumulative “from reset” reading to an unrelated trip. A
coarse tank gauge cannot establish exact remaining or per-trip fuel. Compare
refuel totals against trip/OBD estimates only when coverage matches complete
driving; retain raw readings and correction version if calibration is later
introduced.
