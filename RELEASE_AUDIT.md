# V86 release audit — technical findings

## File reviewed

- `ENGINEERING_CALCULATIONS_V86.html`
- Source SHA-256: `42a05c51e80e893deb6779a2ba71ad90a621a65d787301bab4adf396fc509fe7`
- Size: approximately 8.29 MB

## Static checks

- HTML parsed by Python's standard HTML parser.
- 4,493 element IDs inspected; no duplicate IDs found.
- 229 script elements found. One script element contains a JSON formula-registry payload rather than JavaScript; it was excluded from JavaScript syntax checking. The remaining executable inline scripts passed `node --check`.
- ASHRAE, IIAR, and Menon references: zero matches in the reviewed HTML. The 17 malformed `handbook..org` links left by the earlier source-name cleanup were removed, and 285 orphaned generic `Handbook` labels were changed to indicate that the publisher source was removed from this public candidate.
- CoolProp JavaScript/WASM payloads: not embedded in the HTML; optional runtime is fetched separately as described by the app.
- The first-page/home region contains no export control text in the reviewed region. This is a static text check, not a full visual/browser interaction test.

## Source and redistribution review

- NIST occurrences reviewed as citations/links and engineering reference descriptions; no bulk NIST publication/database copy was identified in the HTML scan. Individual NIST products and third-party materials still require their own terms to be respected.
- IAPWS occurrences include source citations, implemented formulations, and derived/reference property values. The reviewed file does not appear to contain a wholesale static reproduction of an IAPWS steam-table publication. IAPWS permission statements are release-specific. The reviewed cover pages for R6-95(2018) and SR6-08(2011) expressly allow publication in whole or in part in all countries with attribution. A separate IAPWS committee document describes individual-use permission and directs commercial-use inquiries to the relevant National Committee/IAPWS; it is not treated as a blanket term for every release. See `THIRD_PARTY_NOTICES.md`.
- CoolProp is an optional external dependency and its runtime files are not bundled in this HTML. CoolProp is MIT-licensed; preserve its notice if those files are bundled later.

## Not claimed as completed

- No legal opinion or definitive clearance of all rights/ownership is provided. Permission for each IAPWS-derived implementation/data item has not been independently matched to its exact source release and intended downstream commercial scope.
- No GitHub push or repository mutation was performed.
- A headless Chromium launch was attempted but timed out before producing a DOM snapshot; browser runtime testing is therefore **not passed / not verified**. Full browser interaction/regression testing of every module has not been completed. Static parsing and JavaScript syntax checks do not prove all calculations or UI workflows work correctly.
- Engineering calculation validation remains module-specific; do not treat this publication audit as a full independent validation of every engineering equation.
