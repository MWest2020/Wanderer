---
status: draft
last_reviewed: 2026-12-07
---

# Vision for the January 2027 demo: the organisation as a map

Written 2026-12-04 and recalibrated on 2026-12-07 (milestone M0, see
[Recalibration](#recalibration-2026-12-07)). The five open questions are
not answered yet; their defaults are in force until they are (issue
[#12](https://github.com/MWest2020/Wanderer/issues/12)). It rests on
[the December status](status-2026-12.md); the open items are in
[`docs/reference/roadmap.yml`](../reference/roadmap.yml), and the map
itself is specified in the OpenSpec change
[`organisation-map`](../../openspec/changes/organisation-map/proposal.md).

## The idea in one paragraph

Show an organisation as one picture: what runs where, which data flows
where, and where a dependency is **not sovereign** (a cloud, a SaaS or
a jurisdiction outside the EEA). Every block and every line can be
clicked, and what you see is the measured fact, the verdict, and how we
know. Two sources feed it: probes from the outside, and an agent inside
the organisation's network. The wand rule pack stays the analysis
engine; the map is a new way to read its verdicts.

## The pattern we borrow

The shape comes from evidence-linked flow diagrams as used in incident
post-mortems. Only the generic pattern is taken:

1. **A spec**: a JSON document of nodes (components) and edges (flows).
   Each carries facts.
2. **Every fact names its source.** A fact without a source is shown as
   a gap, not hidden.
3. **Overlays**: a separate small document per moment that marks nodes
   and edges red, amber or green, with a note that explains the colour.
   Unchecked items stay grey. "No result" is never green.
4. **One self-contained HTML page**: no external scripts or fonts,
   readable without JavaScript, shareable as a file.
5. **A one-page brief** and a longer write-up generated from the same
   data.
6. **Labels on conclusions**: proven, derived or hypothesis.

## How the pattern maps onto Wanderer

Wanderer already has most of the parts under other names.

| Pattern | Wanderer today | To build |
| --- | --- | --- |
| Fact | a `Finding` (probe ID, subject, attributes, raw evidence) | nothing; findings are the facts |
| Source of a fact | the finding ID, its probe ID and its stored evidence | show the probe and the raw evidence next to the fact |
| Node | a target (domain or host), and the parties findings name: hosting AS, mail provider, DNS operator, certificate authority, CDN, third-party host, registry, object store, identity provider | derive nodes for an organisation from its findings |
| Edge | the seven flows of the answer page, per domain | generalise to organisation-wide flows, and add inside flows |
| Spec | none; `internal/ui/diagram.go` computes a hub and spokes per scan | a generated map document per organisation |
| Overlay | an `Assessment`: per rule a score, a verdict sentence and the finding IDs behind it | project the assessment onto nodes and edges |
| Moment overlay | drift between two scans | project drift findings onto the same map |
| Brief | the markdown report | a one-page summary of the map |
| Label | not present | derive from the kind of evidence (below) |

The difference from the incident pattern: there a person writes the
spec and the overlay by hand. Here both are **generated** from the
store, so the map cannot say more than the findings do.

### Which rules produce facts on which part of the map

| Part of the map | Findings | Rules that colour it |
| --- | --- | --- |
| Domain to hosting | `dns.a`, `dns.aaaa`, `ip.asn` | `wand.juridisch.apex_ip_eea`, `wand.technologie.no_us_hyperscaler` |
| Domain to mail | `dns.mx`, `ip.asn` | `wand.juridisch.mx_vendor_jurisdiction`, `wand.data_ai.mx_present` |
| Domain to DNS operator | `dns.ns`, `ip.asn`, `whois.ns_holder` | `wand.juridisch.ns_vendor_jurisdiction`, `wand.operationeel.dns_redundancy`, `wand.accountability.ns_holder_transparent` |
| Domain to certificate authority | `tls.issuer`, `tls.validity`, `dns.caa` | `wand.juridisch.cert_issuer_eea`, `wand.operationeel.cert_validity`, `wand.operationeel.caa_restricts_issuance` |
| Network path | `transit.hop` | `wand.transit.eu_path` |
| Website to third parties | `http.third_party`, `ip.asn` | `wand.technologie.third_parties_eea` |
| Who answers for the domain | `whois.*`, `dns.soa`, `http.securitytxt` | `wand.juridisch.registrar_jurisdiction`, `wand.accountability.registrant_identifiable`, `wand.accountability.no_reseller`, `wand.accountability.soa_rname`, `wand.accountability.securitytxt`, `wand.operationeel.domain_expiry` |
| Standards on a domain | `internetnl.*` | `wand.standards.*` |
| Host to package vendors | `inventory.packages.*` | `wand.host.eu_package_origin`, `wand.host.no_us_telemetry_packages` |
| Host to telemetry | `inventory.systemd.service` | `wand.host.no_us_telemetry_services` |
| Host to container registries | `inventory.docker.*` | `wand.docker.images_us_registry`, `wand.docker.containers_us_registry` |
| Nextcloud to object store and identity provider | `inventory.nextcloud.*` | `wand.nextcloud.objectstore_eu`, `wand.nextcloud.oidc_provider_eu` |
| Host to where data leaves (storage, database, mail relay, identity, logs, webhooks) | `egress.*`, `egress.flow.*` | **none yet**; `wand.data_ai.oidc_federation` is a placeholder |

The last row is the main thing to build in the rule pack.

### From a sovereignty verdict to a colour

| Wand score | On the map | Meaning |
| --- | --- | --- |
| `afhankelijk` | red | Proven dependency on a non-sovereign party |
| `voldoende` | amber | Adequate, but not sovereign; worth a look |
| `soeverein` | green | Checked and fine |
| `onbekend` | grey | Not measured, or the measurement gave no evidence |
| not applicable (structural) | grey, dashed | The question cannot be answered here by design |

Rules:

- A node or edge takes the **worst** colour of the rules on it, as a
  dimension does today.
- Every coloured item shows the verdict sentence, the finding IDs, the
  raw evidence and, when red or amber, the remediation sentence the
  rule pack already carries.
- The colours themselves come from the existing verdict palette, which
  is tested for contrast under normal vision and under simulated
  protanopia, deuteranopia and tritanopia
  (`internal/ui/palette_test.go`). Red, amber and green are the meaning,
  not new hex values.
- Labels: **proven** for a finding observed directly (a DNS answer, a
  runtime connection); **derived** for a verdict that combines findings
  (an MX host plus its AS country) or reads configuration that was not
  seen in use; **hypothesis** for what the organisation declared but
  Wanderer did not observe.

### Three kinds of overlay

1. **Now**: the latest assessment per target. The default view.
2. **Since**: drift between two dates. What moved (a new third party, a
   certificate authority change, an address that changed country).
3. **What if**: a scenario, for example "every party under one
   jurisdiction becomes unavailable or must hand over data". This marks
   the nodes under that jurisdiction and the flows that depend on them.
   It is derived from the facts on the map, not measured, and the page
   says so.

## Inside and outside

```mermaid
flowchart LR
    subgraph outside [outside: public signals]
        P[perimeter probes]
        I[Internet.nl import]
    end
    subgraph org [inside the organisation, opt-in]
        A1[agent on host A]
        A2[agent on host B]
    end
    P --> C[(core: store)]
    I --> C
    A1 -- signed HTTPS, outbound only --> C
    A2 -- signed HTTPS, outbound only --> C
    C --> W[wand rules]
    W --> M[map document + overlays]
    M --> H[one HTML file]
    M --> B[one-page brief]
```

**Outside** needs nothing from the organisation but a domain name. It
exists: DNS, TLS, hosting location, CDN and hyperscaler, third parties,
registration data, transit path, and mail and web standards through
Internet.nl.

**Inside** is the existing `wanderer agent`. What it sees today:
services, packages, containers and images, Nextcloud configuration,
configured egress destinations, and (opt-in) runtime connections via
eBPF. What the demo wish also names but does not exist: internal DNS,
internal certificates and cloud provider APIs.

Security principles for the inside agent. The first four hold today;
the last two are to build:

| Principle | State |
| --- | --- |
| Read-only: the agent never changes the host | holds (`docs/explanation/agent.md`) |
| Outbound only: the agent calls the core over HMAC-signed HTTPS; the core never calls in | holds (ADR-0007) |
| No secrets leave: the egress probe passes every value through a redactor before it becomes a finding | holds (ADR-0008) |
| Opt-in per source: every inspector and the egress probe are off until switched on in the agent's config | holds (`internal/agent/config.go`; ADR-0010 for eBPF) |
| Show before send: the operator can print exactly what would be sent, and send nothing | to build |
| The core can run inside the organisation, and the map is a file that never has to go to a third-party service | core holds; the map is to build |

## The demo story

A fictional organisation: **Gemeente Voorbeeldstad**, a municipality
with a website, a citizen portal, mail and a Nextcloud. All data is
seeded from fixtures on reserved example domains, so the demo runs
offline and names no real party as a culprit.

1. **Only a domain name.** We type the municipality's domain. The
   outside probes run and the map appears: website, portal, mail, DNS,
   certificate, CDN, third parties, each with the country it sits in.
2. **Where it goes wrong.** Three lines are red. We click the mail
   line: the fact (the mail exchangers and the AS they sit in), the raw
   record, the rule, and the sentence that says what to do.
3. **What we do not know.** Everything behind the front door is grey.
   Grey is honest: nobody measured it.
4. **The agent goes in.** We show what the agent would send, then
   switch it on for two hosts. The map grows inward: the portal host,
   its containers from a registry outside the EEA, a telemetry agent,
   an object store in a foreign region, the identity provider the login
   federates to.
5. **Since last month.** The drift overlay: a third party that appeared
   and an address that moved.
6. **What if.** The scenario overlay for one jurisdiction: which flows
   stop, and which keep working.
7. **For the board.** The one-page brief: three red dependencies, what
   each costs to fix, and how we know. The HTML file goes along as the
   evidence.

The claim of the demo: a sovereignty picture that starts from what an
organisation runs, not from what it declared, and that proves every
line.

## Recalibration (2026-12-07)

M0 checked the vision against the repository and against the defaults
of the open questions. What holds, and what moved:

| Topic | Before | Now | Why |
| --- | --- | --- | --- |
| Open questions | open, defaults proposed | defaults in force: a CISO audience, fixtures plus an optional live scan of a domain Mark owns, today's agent only, `voldoende` amber, a file first | no answer on #12; work goes on with the defaults and changes course if an answer differs |
| What drops first if late | "what if", then the brief | "since", then the "what if" overlay; the brief stays | with a CISO audience the brief and "what if" lead (question 1); "since" is the least needed for that reader |
| Layout | free graph, layered layout as fallback | layered layout (organisation, domains and hosts, parties, jurisdictions) by default; no free graph for January | deterministic, readable at any size, and testable with golden files |
| When two findings are one party | the main risk of M1 | a fixed identity key per party kind (AS number, registrable domain, issuer organisation, registry host); never by similar names | a wrong merge is a claim the evidence does not make; a split is visible and honest |
| Fixture | a fictional municipality on example domains | the same, on reserved names only: RFC 2606 domains, RFC 5737 and RFC 3849 address ranges, private-use AS numbers | names no real party, works offline |
| Linking a domain to its host (M3) | "without guessing" | a shared address (derived) needs a host-address finding the agent does not emit today; it joins the M3 agent change, and until then only a declared link (hypothesis) is drawn | the agent reports inventory and egress, not its own addresses |
| Toolchain | Go 1.25 | Go 1.25 until after the demo | the newest releases of five dependencies need Go 1.26; nothing for the demo does |
| Map specification | this page | the OpenSpec change `organisation-map` (proposal, design, spec, tasks per milestone) | M0 deliverable |

The story, the inside/outside split, the colour table and the milestone
dates are unchanged.

## Milestones to mid-January

Sizes: S is up to one day of agent work, M two to three days, L four to
five. Every milestone ships through OpenSpec with tests, and the map
page gets its own Playwright spec.

| # | By | Milestone | Size | Main risk |
| --- | --- | --- | --- | --- |
| M0 | 2026-12-11 | Vision recalibrated; OpenSpec proposal for the map; housekeeping from the status document | S | Scope stays open too long |
| M1 | 2026-12-18 | Map model: `wanderer map <organisation>` writes the map document (nodes, edges, facts with finding IDs) from the store, for outside findings | M | Deciding when two findings name the same party (one vendor, many hostnames) |
| M2 | 2026-12-24 | Page: one self-contained HTML file with the map, click-through to facts and evidence, and the "now" overlay | L | The layered layout staying readable beyond about forty nodes |
| M3 | 2027-01-02 | Inside: wand rules over `egress.*`, host nodes on the map, a link between a domain and the host behind it, "show before send" | M | Linking outside to inside without guessing; eBPF on the demo host |
| M4 | 2027-01-09 | Story: the fictional organisation as a fixture, the "what if" overlay, the one-page brief, the "since" overlay | M | The scenario overlay overclaims; it must stay labelled as derived |
| M5 | 2027-01-14 | Rehearsal: release, deploy, a full run of the demo script, fixes | S | Holiday weeks leave no slack before this |

Risks that span milestones:

- **Time.** Six weeks including the holidays. If it runs late, M4 drops
  "since" first, then "what if"; the brief stays, because the audience
  is a CISO. Steps 1 to 4 and 7 of the story are then the demo.
- **Layout.** The layered layout (organisation, domains and hosts,
  parties, jurisdictions) is the default since the recalibration; the
  evidence list under the picture is the complete view when a column
  grows long.
- **Evidence discipline.** A generated map must not look more certain
  than the findings. Grey and the three labels are the guard, and they
  are tested.
- **The agent in someone else's network.** For January only the
  fixture and Mark's own hosts. A real organisation's network needs a
  written agreement first and is not part of the demo.

## Out of scope for January

- Cloud provider APIs, internal DNS and internal certificate inventory
  in the agent.
- A live scan of a real organisation during the demo.
- Editing the map by hand.
- New dimensions or a `mens` rule set.
- Hosting the map as a service.

## Open questions

Each has a default that holds until answered. Asked on
[#12](https://github.com/MWest2020/Wanderer/issues/12) on 2026-12-04;
unanswered on 2026-12-07, so M0 and M1 proceed with the defaults.

1. Who is the audience in January: a CISO or board member, or
   engineers? Default: a CISO; the brief and the "what if" overlay lead.
2. Is a fictional organisation from fixtures enough, or must a real
   domain be scanned live? Default: fixtures, plus an optional live scan
   of a domain Mark owns.
3. Does the inside view stay within what the agent sees today (plus
   egress rules), or must cloud APIs be in? Default: today's agent only.
4. Is `voldoende` amber or green on the map? Default: amber.
5. Is the map a file that `wanderer map` writes, or also a page in the
   live UI? Default: a file first; a page in the UI only if M2 lands
   early.
