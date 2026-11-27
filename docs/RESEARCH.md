# Research and evidence ledger

**Status vocabulary:** `Documented` means the linked author/provider currently
states the claim; it is not independent performance validation. `Untested`
means relevant published capability has not been exercised for this project.
`Unresolved` means required evidence or terms have not been inspected.

Links were supplied in the baseline brief and selected official pages were
rechecked on 1 October 2026. Pricing, licences, limits, and product behavior must
be rechecked when an integration is selected.

| Subject | Claim/evidence | Status and implication | Source |
|---|---|---|---|
| Google Maps | Describes engine-type eco-routing using factors including real-time traffic, hills, stop/start patterns and road types. | Documented product overlap; accuracy and comparison quality untested. | [Google Maps Help](https://support.google.com/maps/answer/11470237?hl=en-GB) |
| ViaMichelin | Offers route planning positioned around journey costs, route choices and traffic. | Baseline brief documents overlap; current exact vehicle-cost inputs and UK behavior remain untested. | [ViaMichelin routes](https://www.viamichelin.com/routes) |
| ABRP | EV-focused route planning with vehicle/charging concerns. | Documented in baseline; current live-data behavior and applicability to combustion journeys untested. | [ABRP](https://abetterrouteplanner.com/home) |
| Drivelines | Positions routes around car/driver preferences and ride-related road characteristics. | Vendor claim only; capability, coverage and accuracy unresolved. | [Drivelines](https://drivelines.app/) |
| TomTom Routing | Documents real-time/historical traffic, eco alternatives, existing-route evaluation, alternative routes, and combustion/electric consumption models. | Documented provider capability; UK coverage, terms, pricing and project integration untested. The supplied URL also says a newer Orbis version exists, so reselect the current API in Phase 3. | [TomTom Routing API](https://docs.tomtom.com/routing-api/documentation/tomtom-orbis-maps/v2/product-information/introduction) |
| OBDLink | Documents CSV/binary logging, selectable vehicle-supported PIDs and export. | Documented app capability; no evidence yet that this GLC/adapter exposes a trustworthy fuel signal. | [OBDLink logs](https://support.obdlink.com/support/solutions/articles/43000709894) |
| OBDLink fuel settings | Documents vehicle settings involved in app fuel calculations. | Documented source to inspect in Phase 2; method/accuracy for this diesel unresolved. | [OBDLink vehicle settings](https://support.obdlink.com/support/solutions/articles/43000682239-edit-your-vehicle-settings) |
| Car Scanner | Publishes a records/export workflow. | Baseline documents a possible import route; actual format and supported signals untested. | [Car Scanner records](https://www.carscanner.info/records/) |
| GraphHopper | Open-source routing engine for OpenStreetMap with customisation facilities. | Documented candidate; dataset requirements, licence/operations and suitability untested. | [GraphHopper repository](https://github.com/graphhopper/graphhopper) |
| Valhalla | Open-source routing engine with configurable costing. | Documented candidate; bounded-region operation and project suitability untested. | [Valhalla documentation](https://valhalla.github.io/valhalla/) |
| Supabase RLS | PostgreSQL row-level policies can constrain exposed-table access; service keys can bypass RLS. | Documented mechanism, not proof of this app's security. Policies/grants require two-identity tests in 1B. | [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security) |
| Pumperly | Open-source fuel-oriented route planning; baseline identifies GPL-3.0. | Relevant prior art. Do not copy/relicense GPL code as MIT; licence must be rechecked before any reuse. | [Pumperly repository](https://github.com/GeiserX/Pumperly) |
| PathFinder | Repository describes road-quality scoring of route alternatives. | Relevant technical reference, not evidence of production coverage or accuracy. | [PathFinder repository](https://github.com/Ep1cGaimer/PathFinder) |

## Working research conclusion

Substantial overlap exists, so no uniqueness or market-leadership claim is
supported. The testable opportunity is a transparent, open comparison of fuel,
time, traffic and comfort for ordinary cars, calibrated against identifiable
vehicle evidence. Personal usefulness and public value are separate hypotheses.

## Unresolved evidence queue

- Actual `Fuel_Log.numbers` export, Shortcut actions, units/column meanings,
  full/partial history, count and purchase-total reconciliation.
- Whether the owner's Mbito scanner works with generic ELM327 software or
  only its own app; Bluetooth type (Classic or BLE) and phone OS (Phase 2).
- Elevation/gradient data source and licence, and whether this car's logged
  data shows a measurable incline effect (Phase 4).
- Phone OS, adapter ownership/model, GLC-supported signals, trip-display mode
  and units, and one real export/sample journey (Phase 2).
- Current traffic-provider coverage, future departure/live semantics,
  permitted storage/display/derivation, billable units, quotas and attribution
  (Phase 3).
- Directionally matched road-feature coverage and comparative performance on
  10–15 representative journeys; held-out evaluation remains future evidence.
