# Change: organisation-map

## Why

Wanderer can say, per domain, which of seven flows is sovereign, and the
assessment page draws one hub-and-spoke picture per scan
(`internal/ui/diagram.go`). It cannot show an **organisation**: several
domains, the hosts behind them, and the parties they share (one mail
provider for five domains, one CDN in front of three sites). It also has
no way to hand that picture to someone who will not log in to the UI.

The January 2027 demo
([vision](../../../docs/explanation/vision-2027-01-demo.md)) needs exactly
that: one picture per organisation in which every block and line can be
opened to the measured fact, the verdict and the raw evidence, and in
which "not measured" stays visibly grey. The audience is a CISO (the
default for open question 1 on issue #12), so a one-page brief and a
"what if" view come from the same data.

## What changes

A new capability, `organisation-map`, built in four steps that follow the
demo milestones:

1. **Map document (M1).** `wanderer map <organisation>` reads the store
   and writes one JSON document: nodes (the organisation, its domains,
   hosts, and the parties findings name), edges (flows between them),
   and on each node and edge the facts behind it, every fact carrying
   its finding ID and probe ID. Built from outside findings first.
2. **Page and "now" overlay (M2).** The same command writes one
   self-contained HTML file: no external scripts, fonts or styles,
   readable without JavaScript, with click-through from every node and
   edge to its facts, verdicts and evidence. The "now" overlay colours
   the map from the latest assessments: red, amber, green, grey.
3. **Inside (M3).** Host nodes from agent findings (inventory and
   egress), and a link between a domain and the host behind it only
   when the evidence supports it: declared by the operator (hypothesis)
   or, once the agent reports its host's addresses, a shared address
   (derived). The wand rules over `egress.*`, the agent's "show before
   send" and that host-address finding are a separate change (they touch
   the rule pack and the agent, not the map).
4. **Story (M4).** The "since" overlay (drift between two dates), the
   "what if" overlay (one jurisdiction becomes unavailable; derived, and
   labelled so), and a one-page brief generated from the map and its
   overlays.

The map adds no probe and no rule. It is a new reading of findings and
assessments that already exist, and it can never say more than they do.

## Dimensions informed

All six wand dimensions with rules (Juridisch, Data & AI, Technologie,
Operationeel, Accountability, Standards) and the host rules: the map
projects their existing verdicts onto nodes and edges. It adds no
verdict of its own. The "what if" overlay is a scenario over the
Juridisch dimension's facts (where a party sits), not a new score.
`Mens` has no rules and does not appear.

## Passive/active boundary

No new observation. `wanderer map` reads the local store only: no DNS
query, no HTTP request, no connection to any target. The HTML file it
writes loads nothing from the network when opened.

## Out of scope

- New probes, cloud provider APIs, internal DNS or internal certificates.
- Wand rules over `egress.*` and "show before send" (own change, M3).
- Editing the map by hand, or hosting it as a service.
- A page in the live UI (question 5 on #12; default: a file first, a UI
  page only if M2 lands early, and then as its own change).

## Impact

- New package `internal/orgmap` (document model, builder, overlays,
  renderer) and a `wanderer map` subcommand in `cmd/wanderer`.
- `pkg/models` is not changed; the map document has its own versioned
  schema (`wanderer.map/v1`) documented in `docs/reference/map.md`.
- New fixture scenario for the fictional organisation (M4), on reserved
  example domains only.
- New Playwright project for the map page (M2).
