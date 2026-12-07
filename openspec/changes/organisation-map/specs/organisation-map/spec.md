## ADDED Requirements

### Requirement: The map document is generated from the store

`wanderer map <organisation-slug> --db <path> --out <file>` SHALL write
one JSON document with schema `wanderer.map/v1` that holds the
organisation, its nodes and its edges, built only from findings and
assessments in the store. Each node SHALL have a stable ID, a kind
(`organisation`, `domain`, `host` or `party`), a label and, when known,
a jurisdiction (ISO country code and whether it is inside the EEA).
Each edge SHALL have a stable ID, a source and target node, and a flow
(`hosting`, `mail`, `dns`, `certificate`, `transit`, `third_party`,
`registration`, `package_origin`, `telemetry`, `container_registry`,
`object_store`, `identity`, `egress`), or a structural relation:
`member` from the organisation to each of its domains and hosts, and
`served_by` from a domain to the host behind it. The same store SHALL produce a
byte-identical document apart from the `generated_at` field.

#### Scenario: Organisation with two scanned domains

- **Given** an organisation with two domains whose latest perimeter
  scans name the same mail provider
- **When** `wanderer map` runs for that organisation
- **Then** the document has one `organisation` node, two `domain` nodes,
  one `party` node for the mail provider and two `mail` edges to it
- **And** running it again on the same store gives the same nodes and
  edges in the same order

#### Scenario: Organisation does not exist

- **Given** a store without the slug `onbekend-org`
- **When** `wanderer map onbekend-org` runs
- **Then** the command exits non-zero with an error naming the slug
- **And** no output file is written

#### Scenario: Domain never scanned

- **Given** an organisation with a domain that has no completed scan
- **When** `wanderer map` runs
- **Then** the domain appears as a node with no outgoing flows and a gap
  `no_scan`, rather than being left out

### Requirement: Every fact names its source

Every fact on a node or edge SHALL carry the finding ID, the probe ID,
the subject and the attribute it was read from. A node or edge whose
flow has no backing finding SHALL be listed in the document's `gaps`
with a reason code, and SHALL NOT carry an invented fact.

#### Scenario: Mail edge with its evidence

- **Given** a domain whose scan holds a `dns.mx` finding and an `ip.asn`
  finding for the MX host
- **When** the map is built
- **Then** the `mail` edge carries two facts whose `finding_id` values
  are those two findings' IDs
- **And** each fact names its `probe_id` (`dns.mx`, `ip.asn`)

#### Scenario: Transit not measured

- **Given** a scan without any `transit.hop` finding
- **When** the map is built
- **Then** the `transit` flow for that domain is in `gaps` with reason
  `not_measured`
- **And** no transit edge carries facts

### Requirement: Party identity is deterministic and never fuzzy

Two findings SHALL name the same party node only when they share an
identity key: the autonomous system number for hosting and network
parties, the registrable domain of the host for mail and DNS operators
and third parties, the issuer organisation for certificate authorities,
and the registry host for container registries. Names SHALL NOT be
matched by similarity. When no key can be derived the finding SHALL get
its own party node.

#### Scenario: Several hostnames of one vendor

- **Given** MX hosts `mx1.mailvendor.example` and `mx2.mailvendor.example`
- **When** the map is built
- **Then** both resolve to one party node keyed `mailvendor.example`

#### Scenario: Missing ASN data

- **Given** an `ip.asn` finding whose address has no AS record in the
  GeoIP database (AS number 0)
- **When** the map is built
- **Then** the host gets its own party node with jurisdiction unknown
- **And** it is not merged with any other party

#### Scenario: GeoIP not configured

- **Given** a scan with an `ip.unavailable` finding instead of `ip.asn`
- **When** the map is built
- **Then** every hosting party has jurisdiction unknown and the domain's
  `hosting` flow is in `gaps` with reason `no_geoip`

### Requirement: Verdicts become colours without overclaiming

An overlay SHALL colour each node and edge from the wand verdicts of
the rules that apply to it: `afhankelijk` red, `voldoende` amber,
`soeverein` green, `onbekend` grey, structural not-applicable grey and
dashed. Red, amber, green and grey are semantic names: the page renders
them with the verdict palette tokens of `internal/ui` (`--afhankelijk`,
`--voldoende`, `--soeverein`, `--onbekend`), whose actual colours are
chosen and tested for colour-blind contrast, not new hex values. A node or edge SHALL take the worst colour of its rules, with
`onbekend` excluded from "worst" as in the assessor. An item with no
rule result SHALL be grey; "no result" SHALL NOT be green. Each
coloured item SHALL list the rule ID, the verdict sentence, the finding
IDs and, when red or amber, the rule pack's remediation sentence.

#### Scenario: Mail edge with a dependent verdict

- **Given** `wand.juridisch.mx_vendor_jurisdiction` scores `afhankelijk`
  for a domain
- **When** the "now" overlay is built
- **Then** that domain's `mail` edge is red
- **And** it lists the rule ID, its verdict sentence, its evidence IDs
  and its remediation sentence

#### Scenario: All rules on an item are onbekend

- **Given** every rule on an edge scores `onbekend`
- **When** the overlay is built
- **Then** the edge is grey, not green

#### Scenario: Assessment missing for a scan

- **Given** a domain whose latest scan has no stored assessment
- **When** the overlay is built
- **Then** every item of that domain is grey with reason `no_assessment`

### Requirement: Conclusions carry a label

Every fact and overlay item SHALL carry one label: `proven` for a
finding observed directly (a DNS answer, a TLS handshake, a runtime
connection), `derived` for a verdict that combines findings or reads
configuration that was not seen in use, and `hypothesis` for something
declared to Wanderer but not observed. The "what if" overlay SHALL
label every item `derived`.

#### Scenario: Configured egress versus runtime flow

- **Given** a host with an `egress.*` finding from a configuration file
  and no runtime flow to that destination
- **When** the map is built
- **Then** the egress edge's fact is labelled `derived`, not `proven`

#### Scenario: Probe ID without a label

- **Given** a finding whose probe ID is not in the label table (a probe
  added later)
- **When** the map is built
- **Then** its fact is labelled `derived`, never `proven`
- **And** the document lists a gap `unlabelled_probe` naming the probe ID

### Requirement: The map page is one self-contained file

`wanderer map --html <file>` SHALL write one HTML file that embeds its
styles and data, loads no external script, font, style or image, and
shows every node, edge, colour, fact and gap without JavaScript. Colours
SHALL come from the existing verdict palette (`internal/ui`), so the
contrast guarantees of `palette_test.go` hold on the map. Colour SHALL
never be the only carrier of a verdict: each item also shows its
verdict as text.

#### Scenario: Opened offline

- **Given** the generated HTML file
- **When** it is opened in a browser with the network disabled
- **Then** the map, the legend and the evidence of every item render
- **And** the browser records no network request

#### Scenario: JavaScript disabled

- **Given** the generated HTML file
- **When** it is opened with JavaScript disabled
- **Then** every node and edge with its verdict text and facts is still
  readable as a list under the picture

#### Scenario: A column longer than the page

- **Given** an organisation whose map has more than forty nodes
- **When** the page is rendered in the layered layout (organisation,
  domains and hosts, parties, jurisdictions)
- **Then** a long column wraps into a second column and no two nodes
  overlap
- **And** the evidence list under the picture still lists every node

### Requirement: Moment overlays for since and what if

`wanderer map --overlay since=<date>` SHALL mark the items that changed
between the latest scan before that date and the latest scan of each
domain, by running the existing drift rules (`internal/drift`) on those
two scans at map time, so it does not depend on drift findings the
scheduler may or may not have stored. `wanderer map --overlay what-if=<country>` SHALL
mark every party node in that jurisdiction and every flow that depends
on one, and SHALL state on the page and in the document that it is a
scenario derived from the facts, not a measurement.

#### Scenario: A third party appeared

- **Given** a third-party host present in the latest scan and absent
  from the latest scan before the date
- **When** the "since" overlay is built
- **Then** the third-party edge is marked `added`, citing the drift
  rule, both scan IDs and the new `http.third_party` finding's ID

#### Scenario: No scan before the date

- **Given** no scan of a domain before the requested date
- **When** the "since" overlay is built
- **Then** the domain's items are marked `no_baseline`, not `unchanged`

#### Scenario: What if for a jurisdiction

- **Given** two party nodes with jurisdiction `US`
- **When** the "what if" overlay for `US` is built
- **Then** both nodes and every edge into them are marked affected
- **And** every marked item is labelled `derived`

### Requirement: A one-page brief from the same data

`wanderer map --brief <file>` SHALL write a markdown brief of at most
60 lines and 450 words: the organisation, the date of the newest scan, the
red items (at most five, worst first) each with its remediation
sentence and how we know (finding count and label), the number of grey
items, and the "what if" summary when that overlay was requested. The
brief SHALL contain no statement that is not in the map document or
its overlays.

#### Scenario: Organisation without red items

- **Given** a map with no red items
- **When** the brief is written
- **Then** it says no proven dependency was found and names the number
  of grey items, rather than calling the organisation sovereign

#### Scenario: Nothing assessed

- **Given** an organisation none of whose scans has a stored assessment
- **When** the brief is written
- **Then** it says that nothing was assessed and lists no red, amber or
  green item

#### Scenario: Output path not writable

- **Given** a `--brief` path in a directory that does not exist
- **When** the command runs
- **Then** it exits non-zero naming the path and leaves no partial file
