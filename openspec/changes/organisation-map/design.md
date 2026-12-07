# Design: organisation-map

## Context

The pieces exist under other names (see the mapping table in the
[vision](../../../docs/explanation/vision-2027-01-demo.md#how-the-pattern-maps-onto-wanderer)):
findings are the facts, an `Assessment` rationale is a verdict with its
evidence IDs and remediation sentence (`Handeling`), drift findings are
the "since" moment, and `internal/ui/diagram.go` already renders a
server-side SVG for one scan. What is missing is a model that spans an
organisation, shares party nodes across domains, and travels as a file.

## Decisions

### 1. Two documents: a map and its overlays

The map document (`wanderer.map/v1`) holds structure and facts only:
nodes, edges, facts, gaps. Overlays (`wanderer.map-overlay/v1`) hold
colour and marks, one per moment (`now`, `since`, `what-if`), and refer
to node and edge IDs. The HTML page embeds the map and every requested
overlay; switching overlays uses radio inputs with CSS `:checked` /
`:has(:checked)` rules, so it works without JavaScript.

Why: the facts do not change when the question changes. Keeping colour
out of the map document means a "what if" can never leak into the "now"
picture, and a test can diff two overlays on one map.

### 2. Stable IDs

Node IDs are `<kind>:<identity key>` (`domain:gemeente.example`,
`party:as64500`, `party:mailvendor.example`). Edge IDs are
`<flow>:<from>-><to>`, where flow includes the structural relations
`member` and `served_by`. Nodes and edges are sorted by ID. This makes the
document diffable and the generator testable with golden files.

### 3. Party identity

The M1 risk is deciding when two findings name the same party. The rule
is a fixed key per party kind (see the spec), derived from attributes
findings already carry (`ip.asn.asn`, the host's registrable domain via
`internal/domainutil`, `tls.issuer` organisation, the image reference's
registry host). No similarity matching, no hand-kept alias table in this
change. Over-splitting (one vendor as two nodes) is visible and honest;
a wrong merge is a claim the evidence does not make.

### 4. Layout

Server-side SVG, as `diagram.go` does today, with a fixed layered layout
as the default: column 1 the organisation, column 2 its domains and
hosts, column 3 parties, column 4 jurisdictions. Within a column, order
is by ID. A free graph layout is not attempted for January; the layered
layout is readable at any size and is deterministic, which the golden
tests need. Long columns wrap into a second column.

### 5. Labels

Derived from the finding, not from the rule: a probe that observed a
public answer (`dns.*`, `tls.*`, `ip.asn`, `http.*`, `transit.hop`,
`egress.flow.*`) gives `proven`; a rule verdict that combines findings,
and an egress finding read from configuration, gives `derived`; a
declaration (the organisation's own domain-to-host mapping, when one is
added in M3) gives `hypothesis`. The mapping is a table in code. Its
coverage test reads the probe IDs that the probes and scanner
correlations in code emit (not only `docs/reference/findings.md`,
which misses `transit.*`, `egress.flow.*`, the Nextcloud object store
and identity provider findings, and the scanner correlations such as
`ip.hosting` and `http.cdn_front`). An unmapped probe ID at run time
gets `derived` and a gap, never `proven`.

### 6. Linking a domain to a host (M3)

Only two links are allowed: **derived** when an address in the domain's
`dns.a`/`dns.aaaa` findings equals an address the agent reports for the
host, and **hypothesis** when the operator declares the link in the
map's config. Nothing else (same name prefix, same provider) links
outside to inside.

The agent does not report the host's own addresses today (no inventory
or egress finding carries them). A host-address finding is therefore a
prerequisite that belongs to the separate M3 agent change. Until it
exists, the map supports only the declared, `hypothesis` link.

## External systems and failure modes

| System | Used for | Failure mode | Handling |
| --- | --- | --- | --- |
| Local SQLite store | all input | locked, missing, old schema | migrations run as for every command; a missing store is an error, not an empty map |
| Browser opening the file | reading the page | JavaScript disabled, offline, print | content renders without JS; no network use; a print stylesheet keeps the evidence list |

There is no network dependency: the command makes no request and the
page loads nothing.

## The clever valkuil

Making the map look complete. It is tempting to draw a line from every
domain to "the cloud" when a CDN hides the origin, or to colour a node
green because none of its rules failed. Both turn the absence of
evidence into a verdict. The guard is in the spec: grey for no result,
gaps listed instead of hidden, the three labels on every fact, and the
"what if" overlay labelled derived on every item. These are tested, not
left to the renderer's good manners.

A second valkuil: inventing a scoring layer for nodes ("this vendor is
60 % sovereign"). The map projects existing wand verdicts; any new
judgement belongs in the rule pack, through its own change.

## Risks

- **Layout readability beyond about twenty nodes.** Mitigation: the
  layered layout, column wrapping, and the evidence list under the
  picture as the complete, linear view.
- **Fixture realism.** The fictional organisation must exercise every
  flow and every colour, on reserved example domains and documentation
  address ranges only (RFC 2606, RFC 5737, RFC 3849, private-use ASNs).
- **Toolchain.** Several dependencies' next releases need Go 1.26;
  nothing in this change needs them.
