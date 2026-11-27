# Decisions and open choices

## Agreed facts and constraints

| Area | Decision |
|---|---|
| Product | Working name **Route Planner**; explain fuel/energy, traffic, time and comfort separately. |
| Initial vehicle | 2016 Mercedes-Benz GLC 220d, diesel; no other vehicle facts may be invented. |
| Delivery order | Private logger first; public traffic-aware planner later; optional digital twin last. |
| Data | Code may be open source; actual journeys, locations, receipts and accounts stay private. |
| Capture | Preserve and build on `Fuel_Log.numbers` + Apple Shortcut; inspect sources before changing them. |
| Traffic | Required in Phase 3's first useful comparison, not a Phase 1A dependency. |
| Licence | MIT for new original code; dependencies, reused source, datasets and APIs retain their terms. |
| Repository isolation | `/Users/susanthapa/Code/Car` is separate and empty; Educatia is out of scope. |

## Recommended provisional defaults

| Area | Default | What would change it |
|---|---|---|
| Source | Public `susanbthapa/route-planner` GitHub repository, with this local repository tracking `origin/main`. | Revisit visibility only on an explicit owner request; private records remain outside source control. |
| Architecture | One modular Next.js + TypeScript app; Supabase PostgreSQL/Auth; pure portable domain package/module. | A chosen ChatGPT Sites workflow or existing project imposes a concrete compatible alternative. Do not create both. |
| Hosting | Conventional GitHub-based source/deployment remains the planning default. | Ask one focused question before 1B if persistence/auth implementation depends on Sites versus conventional hosting. |
| Units | miles, litres, imperial/UK MPG, GBP, Europe/London. | Explicit imported/source unit metadata; never infer from magnitude. |
| Study capture | Preserve current fuel Shortcut and add selected trips. | Evidence that another tested workflow is materially more sustainable. |
| Branding | Route Planner as the first app. | Owner selects broader car-dashboard branding. |

## Unresolved choices and evidence

- On 1 October 2026, the owner explicitly confirmed that no Route Planner
  repository existed and requested a new one under `susanbthapa`. GitHub device
  authentication completed as `susanbthapa`; the existing `educatiatutors`
  account was not logged out. A new public repository was created at
  `https://github.com/susanbthapa/route-planner` and configured as `origin`.
- Deployment/hosting is deferred until it materially affects Phase 1B. Source
  ownership and deployment are separate; no GitHub/Sites synchronization is
  promised.
- Supported stable Next.js/TypeScript/Supabase dependency versions must be
  checked and pinned in Phase 1A. Phase 0's registry lookup returned no usable
  version evidence, so no versions are guessed.
- Confirm Amount/Cost/Rate/mileage units; Station/Location meanings; formula
  behavior; source rows; odometer completeness; and fill status from the export
  and Shortcut. Historical fill status remains unknown until confirmed.
- Phone OS, OBD adapter and its actual supported signals wait for Phase 2.
  On 27 November 2026 the owner chose the cheap path: no new logger yet. They
  own an Mbito scanner (sold as Mercedes-specialised); its live data sits
  behind the vendor app's paywall. Plan: first test whether a free generic
  ELM327 app can read the car through it. If the dongle accepts standard or raw
  diagnostic requests, write our own client for the hardware; do not bypass
  the vendor app's paywall. If it is locked to its own app, a generic ELM327
  dongle is the fallback. Mercedes-specific values remain unverified until
  read from this car.
- Owner idea (27 November 2026): advice on how to drive inclines matters most
  in older cars without eco-assist features. Candidate for Phase 4 explainable
  modelling, needing an elevation source with checked licence and evidence
  from this car; not a Phase 1A dependency.
- A traffic key/provider and current commercial/legal evaluation wait for Phase 3.

## Reconciliation with the supplied brief

The attached planning brief dated 30 September 2026 and the 1 October owner
request agree on product direction and phases. The later request is more
specific that Phase 0 alone is authorized now, that the Numbers export and
Shortcut must precede capture changes, and that Phase 1D is an explicit slice.
Those later instructions control this repository. The brief's status statement
that no repository exists is superseded only by this local initialization; no
application, remote, integration or deployment now exists.
