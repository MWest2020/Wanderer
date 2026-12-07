# Tasks: organisation-map

## 1. Map document (M1, due 2026-12-18)
- [ ] 1.1 `internal/orgmap`: document types for `wanderer.map/v1` (node,
      edge, fact, gap, jurisdiction), package comment, JSON round-trip test.
- [ ] 1.2 Builder: organisation → domains → latest completed perimeter
      scan per domain → nodes and edges for hosting, mail, dns,
      certificate, transit, third_party and registration; facts with
      finding and probe IDs; gaps with reason codes.
- [ ] 1.3 Party identity keys per the spec; table-driven tests including
      several hostnames of one vendor and missing ASN data.
- [ ] 1.4 Fact labels: the probe-ID-to-label table; a coverage test
      over the probe IDs the code emits; unmapped IDs get `derived` and a
      gap `unlabelled_probe`.
- [ ] 1.5 `wanderer map <slug> --db --out`: unknown slug exits non-zero
      and writes nothing; output is deterministic (golden-file test on
      the `baseline` fixture).
- [ ] 1.6 Document the probe IDs missing from
      `docs/reference/findings.md` (`transit.*`, `egress.flow.*`,
      `inventory.nextcloud.objectstore`, `inventory.nextcloud.oidc_provider`,
      `ip.hosting`, `dns.mx_routing`, `dns.ns_hosting`,
      `tls.chain_geography`, `http.cdn_front`, `http.origin_map`).
- [ ] 1.7 `docs/reference/map.md`: the schema, the identity keys, the
      gap reason codes. CHANGELOG entry.

## 2. Page and "now" overlay (M2, due 2026-12-24)
- [ ] 2.1 Overlay types for `wanderer.map-overlay/v1`; "now" overlay from
      the latest assessment per scan: worst-colour rule, grey for no
      result, grey-dashed for structural n.v.t., remediation on red and
      amber.
- [ ] 2.2 Renderer: one HTML file, layered SVG layout, colours from the
      verdict palette, verdict as text next to colour, evidence list
      under the picture, overlay switch without JavaScript.
- [ ] 2.3 Tests: no external URL in the output; palette reuse; golden
      HTML for the `baseline` fixture.
- [ ] 2.4 Playwright project `map-file`: opens the generated file
      offline, checks no network request, click-through to a fact, JS
      disabled still shows the list, axe check, 390 px without
      horizontal scroll.

## 3. Inside on the map (M3, due 2027-01-02)
- [ ] 3.1 Host nodes from inventory and egress findings: package origin,
      telemetry, container registry, object store, identity, egress.
- [ ] 3.2 Domain-to-host link: hypothesis when declared in the map
      config; derived on a shared address once the agent reports host
      addresses (3.4); nothing else.
- [ ] 3.3 Configured egress labelled `derived`, runtime flows `proven`.
- [ ] 3.4 (Separate change) wand rules over `egress.*`, the agent's
      "show before send", and a host-address finding from the agent. The
      map picks up the new egress verdicts with no change here; the
      host-address finding unblocks the derived matcher and its label
      entry in 3.2, which do need code here.

## 4. Story (M4, due 2027-01-09)
- [ ] 4.1 Fixture scenario `voorbeeldstad`: the fictional municipality on
      reserved example domains, documentation address ranges and
      private-use ASNs; outside findings, two agent hosts, a scan a month
      earlier for drift.
- [ ] 4.2 "what if" overlay per jurisdiction, every item `derived`, the
      page and document say it is a scenario.
- [ ] 4.3 One-page brief (`--brief`): at most 60 lines and 450 words, at
      most five red items, no statement that is not in the map or its
      overlays; the no-red case does not say "sovereign"; nothing
      assessed and an unwritable path are handled.
- [ ] 4.4 "since" overlay: run `internal/drift` on the latest scan before
      the date and the latest scan; `no_baseline` when there is no
      earlier scan.
- [ ] 4.5 Playwright: the demo script's steps on the fixture file.

## 5. Out
- [ ] 5.1 Release, then archive this change with the evidence.
