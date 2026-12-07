# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
once a first release is cut. Until then every entry lives under
`[Unreleased]`.

## [Unreleased]

### Changed

- **Dependencies refreshed** (M0 housekeeping, from the December status).
  Go, all on the latest release that still builds with Go 1.25:
  `cilium/ebpf` v0.16.0 → v0.22.0, `coreos/go-oidc/v3` v3.18.0 → v3.22.0,
  `go-chi/chi/v5` v5.2.5 → v5.5.0, `go-jose/go-jose/v4` v4.1.4 → v4.1.8
  (now a direct requirement; the OIDC tests import it),
  `prometheus/client_golang` v1.23.2 →
  v1.24.1, `go.yaml.in/yaml/v2` v2.4.2 → v2.4.5, `golang.org/x/crypto`
  v0.50.0 → v0.55.0, `golang.org/x/net` v0.53.0 → v0.58.0,
  `modernc.org/sqlite` v1.49.1 → v1.59.0. Newer releases of
  `client_golang`, `x/crypto`, `x/net`, `x/oauth2` and `sqlite` require
  Go 1.26; moving the toolchain is its own change. Playwright 1.59.1 →
  1.65.1 (1.65.2 is less than two weeks old). The eBPF generator in
  `build/bpf-builder` stays on bpf2go v0.16.0 until that image has Go
  1.25 (see the note there). Outside the tree, Dependabot alerts are now
  switched on in the repository settings; the 20 alerts they raised on
  `main` are all fixed by these versions.

### Removed

- **Stray files in the repository root** (M0 housekeeping, from the
  December status): `run-report.json`, `.habitat/`, `.scratch-genhtpasswd/`,
  `scratch-genhtpasswd-tmp/`, `tmp_contrast/` (a throwaway Go package that
  CI compiled and tested) and `tmp_contrast.py`. `.gitignore` keeps them
  out from now on.
- **`middleware.RealIP` in the API router.** chi v5.5.0 deprecates it: it
  rewrites `RemoteAddr` from client-controlled headers. Nothing in
  Wanderer reads the client address, so it goes rather than being
  replaced.

### Fixed

- **Stale documentation.** `docs/explanation/agent.md` and the README no
  longer call the Docker inspector a placeholder (it lists containers and
  images and has wand rules), the agent page names the egress probe, and
  `docs/index.md` says wand scores instead of DICTU scores. The task note
  `tasks/2026-09-22-cli-assess-correlatie.md` is closed: its fix and test
  were already in the code.

### Added

- **OpenSpec change `organisation-map`** (milestone M0 of the January
  demo): proposal, design, spec and tasks per milestone for
  `wanderer map`, the map document, its overlays, the self-contained page
  and the one-page brief. The vision is recalibrated with the defaults of
  issue #12 in force: the brief stays if time runs short, the layered
  layout is the default, and party identity uses fixed keys. Only
  documentation; no behaviour changes.

### Added

- **Stand van zaken en visie voor de demo van januari 2027.**
  `docs/explanation/status-2026-12.md` (wat werkt, wat half af is, wat
  veroudert; gemeten op 2026-12-04), `docs/explanation/vision-2027-01-demo.md`
  (de organisatie als kaart: een voorstel met mijlpalen en open vragen) en
  `docs/reference/roadmap.yml` (de fasen en wat "af" betekent, als data).
  Alleen documentatie; er verandert geen gedrag.

## [0.12.2] - 2026-09-28

### Fixed

- **`drift.ip.country_changed` meldde landwissels die er niet waren voor
  hosts met meerdere adressen.** De regel sleutelde de `ip.asn`-meldingen
  van de vorige scan op hostnaam alleen, dus een host met verschillende
  adressen (IPv4 + IPv6, anycast) hield enkel het land van de laatst
  ingelezen melding, en elk adres van de nieuwe scan werd daartegen
  afgezet. `lennox.ns.cloudflare.com` heeft zes adressen in CA, US, CR en
  GB en "wisselde van land" bij vrijwel elke scan — 11 van de 11
  `drift.ip.country_changed`-meldingen tot nu toe waren vals, gemeten op
  een kopie van de prod-data (47 scans, 118 vergelijkingen: het land van
  een host veranderde nooit). `ipCountryChanged` vergelijkt nu per adres
  (sleutel: host + adres); het adres staat mee in de attributen naast
  `prev_country`/`curr_country`. Een host waarvan elk adres zijn land
  houdt, levert geen landwissel meer op; een adres dat erbij komt of
  wegvalt ook niet. Meldingen zonder `address`-attribuut vallen terug op
  de oude hostvergelijking, maar alleen als de host in beide scans
  precies één `ip.asn`-melding heeft — anders wordt niets gemeld.
  (`openspec/changes/2026-09-28-drift-land-per-adres`)

## [0.12.1] - 2026-09-26

### Fixed

- **Een nieuwe stylesheet kwam pas na uren aan bij de gebruiker.** v0.12.0
  ging live en de publieke edge (Cloudflare) bleef `main.css` teruggeven met
  `cache-control: max-age=14400` en `cf-cache-status: HIT` — gemeten op
  `age: 4046` terwijl de pod al de nieuwe versie serveerde. Alle tien
  templates linkten naar hetzelfde vaste adres
  (`/ui/static/main.css`), waardoor geen cache — browser of edge — kon weten
  dat de inhoud veranderd was. Het adres bevat nu de eerste 12 hex-tekens
  van de sha256 van de ingebedde `main.css`
  (`/ui/static/main.css?v=<hash>`), eenmalig berekend bij het opstarten via
  de nieuwe `stylesheet`-templatefunctie. Een gewijzigd bestand krijgt zo
  een nieuw adres; een ongewijzigd bestand houdt het zijne en blijft
  gecached. `internal/ui/stylesheet_test.go` rendert elk van de tien
  templates en toetst het adres tegen de hash van het huidige bestand, en
  scant `internal/ui/templates/*.tmpl` op elke kale verwijzing naar
  `/ui/static/main.css"` zodat een nieuwe template het probleem niet kan
  terugbrengen.
  (`openspec/changes/2026-09-26-stylesheet-versie`)

## [0.12.0] - 2026-09-26

### Changed

- **Oordeelkleuren zijn nu ook zonder kleurzien te onderscheiden.**
  Soeverein/voldoende/afhankelijk/onbekend liepen bij deuteranopie (de
  meest voorkomende vorm van kleurenblindheid) tot op ΔE 4,2 in elkaar
  over — "voldoende" en "afhankelijk" waren nagenoeg dezelfde kleur — en
  de rastercellen waren daarbovenop een 8%-tint, praktisch wit. Het
  nieuwe palet (`#004c8c`, `#3d8fd1`, `#c85200`, `#767676`) verschilt
  minstens ΔE 20 onder normaal zien én gesimuleerde protanopie,
  deuteranopie en tritanopie (Machado et al. 2009), en elke oordeelkleur
  rendert als volle kleur — rastercellen, badges, legenda-stippen,
  balken en de ring — met een tekstkleur die 4,5:1 contrast haalt op dat
  vlak (wit, behalve near-black op het middenblauw van voldoende).
  "Niet van toepassing" draagt geen van de vier oordeelkleuren meer: een
  gestippelde grijze omlijning in plaats van blauw, zodat het niet voor
  soeverein of voldoende kan worden aangezien. De eigenschap staat nu in
  `internal/ui/palette_test.go`, die de variabelen uit `main.css` leest
  in plaats van de cijfers alleen in een commentaarblok te laten staan,
  en een tweede test loopt elke CSS-regel af die een oordeelkleur als
  tekst gebruikt en meet het contrast tegen de eigen achtergrond van die
  regel — ook de antwoordbadges, de accountability-pillen en de
  rasterlegenda staan nu op een vol vlak.
  (`openspec/changes/2026-09-26-kleuren-voor-iedereen`)

## [0.11.2] - 2026-09-26

### Fixed

- **Een domein verwijderen kon alleen vanaf een kolom die op een telefoon
  buiten beeld viel.** Op `/ui/orgs/{slug}/fleet` stond "Verwijderen" in de
  laatste kolom van een brede tabel — op 390px zichtbaar noch bereikbaar
  (x = 776), en `/ui/` bood helemaal geen weg om een domein te verwijderen.
  De verwijderhandeling staat nu naast de domeinnaam, zowel in het
  overzicht (`/ui/`, `/ui/orgs/{slug}`) als op het vlootscherm, en vraagt
  één keer om bevestiging zonder JavaScript (`<details>` met "Ja, haal
  {domein} uit de vloot"). Na het verwijderen komt de gebruiker terug op de
  pagina waar die klikte; een terugadres buiten `/ui/`,
  `/ui/orgs/{slug}` of het vlootscherm van dezelfde organisatie wordt
  genegeerd. Het vlootscherm scrolt nu ook zelf op een smal scherm
  (`.table-scroll`), zoals het overzicht al deed.
  (`openspec/changes/2026-09-26-verwijderen-waar-je-kijkt`)
- **Het overzicht (`/ui/`, `/ui/orgs/{slug}`) toonde een verwijderd domein
  nog.** De pagina bouwt uit scans, niet uit `ListFleetDomains` — alleen die
  laatste filterde op `removed_at`, dus een verwijderd domein bleef in het
  raster staan en telde nog mee in de vlootscore. `ListScans` accepteert nu
  een `ActiveTargetsOnly`-selector die het overzicht zet en verder niemand:
  exports, Trends, de regelpagina, drift, de scanpagina en MCP blijven de
  volledige geschiedenis tonen.
  (`openspec/changes/2026-09-26-verwijderen-waar-je-kijkt`)

## [0.11.1] - 2026-09-24

### Fixed

- **`/ui/` had geen weg meer naar het vlootbeheer bij één organisatie.**
  v0.11.0 verbergt de Organisations-tabel zodra er maar één organisatie is
  (`vloot-in-beeld`, taak 1.6) — dat was de laatste route van `/ui/` naar
  `/ui/orgs/{slug}/fleet`. `/ui/` toont nu zelf een "vloot beheren →"-link
  naar die organisatie's vloot zodra het overzicht de vloot van één
  organisatie toont; met meer dan één organisatie blijft de tabel de weg
  erheen, ongewijzigd. (`openspec/changes/2026-09-24-vloot-beheren-bereikbaar`)

## [0.11.0] - 2026-09-24

### Changed

- **`/ui/` en `/ui/orgs/{slug}` tonen de vloot in beeld, niet in tekst.**
  Het scan-invoerveld staat nu bovenaan, direct onder de kop. De
  vlootscore rendert als ring (soeverein / niet-soeverein / onbeantwoord,
  `x/n` in het midden), de verdeling per stroom als gestapelde balk per
  stroom, en de domeinen als raster (domein × stroom, één gekleurde cel
  per stroom, slechtste eerst) — de "zwaarste: …"-zin per domein
  vervalt. De top-3 duurste regels spreken nu de handeling ("Verhuis de
  hosting van elk getroffen domein naar …"), met de stroom ervoor als
  de regel er een heeft, en een balk "7 van 11 domeinen", in plaats van
  de Engelse rationale; een kale regel-ID alleen als er geen handeling
  is. De ring heeft een zichtbare legenda (soeverein, niet soeverein,
  onbeantwoord, met aantallen) en het raster een legenda voor
  S/V/N/?. Op een telefoon blijven de stroombalken zichtbaar (naam
  erboven) en scrollt alleen het raster, niet de pagina. De
  Organisations-tabel verschijnt alleen nog met meer dan één
  organisatie. Alles inline SVG/CSS vanuit Go, geen JavaScript, geen
  nieuwe dependency; elk beeld draagt dezelfde feiten ook als tekst
  (aria-label, titel, label). (`openspec/changes/2026-09-24-vloot-in-beeld`)

## [0.10.1] - 2026-09-23

### Fixed

- **An import scan can no longer stand in for a domain's latest (or
  previous) scan.** `wanderer import internetnl` / `POST
  /imports/internetnl` create a scan that carries only imported
  Findings and no assessment of its own; the fleet screen, the
  dashboard and its roll-ups, the trends layer, the demo page, and the
  drift engine (`PreviousScanForTarget`) all picked "the newest scan"
  by `started_at` without excluding it. On prod this showed four
  domains as 0/0 right after their first import, and would have made
  the drift engine diff a perimeter scan against an import instead of
  the perimeter scan before it. "Is this an import scan" is now
  decided in one place in `internal/store`
  (`internal/store/importscan.go`); every listed selection site uses
  it. Import scans are unaffected otherwise — they stay in the store
  and stay reachable at `/ui/scans/{id}`.

## [0.10.0] - 2026-09-23

### Added

- **`POST /imports/internetnl`.** `wanderer serve` now accepts a
  `netnl-findings/v1` document over HTTP, imported through the exact
  same code path as `wanderer import internetnl` — one
  implementation, called from both doors — and answers with the same
  three counts (`imported`, `skipped_unknown`, `skipped_already`).
  This exists because the server is the only writer of its SQLite
  database; a CronJob mounting the volume to import directly would be
  a second writer. The route requires `Authorization: Bearer
  $WANDERER_IMPORT_TOKEN`, checked with a constant-time compare; with
  the variable unset, the route stays registered but refuses every
  request, and the server logs `import.internetnl.inactive` once at
  startup. See `docs/how-to/internetnl-ci.md`.

## [0.9.2] - 2026-09-23

### Changed

- **De copyrighthouder in `LICENSE` is Mark Westerweel.** Een
  copyrighthouder hoort een rechtspersoon of een mensennaam te zijn;
  v0.9.1 zette er de GitHub-handle neer. De overige vermeldingen
  (de `author` van de Action, wie de wand-regelpack onderhoudt)
  blijven MWest2020 — dat gaat over publicatie en onderhoud, niet
  over eigendom.

## [0.9.1] - 2026-09-22

### Changed

- **Eigenaarschap en licentie staan op MWest2020.** De
  copyrighthouder in `LICENSE`, de `author` van de GitHub Action, en
  elke plek in README, ADR-0011, de referentiedocumentatie en de
  capability-specs die zei wie de wand-regelpack bezit. De
  voorbeelddata in de testfixtures heet nu `Voorbeeld B.V.` /
  `voorbeeld.nl`, in de stijl van de `ACME B.V.`-organisatie die er
  al naast stond.

### Fixed

- **De Nextcloud-inspecteur zweeg als hij de uitvoer niet begreep.**
  `ParseSystemConfig` gaf `nil, nil` terug bij onleesbare JSON, dus de
  eucsf-regel meldde "inspector did not run or no relevant
  configuration" — één zin voor drie verschillende situaties, waarvan
  er één een fout van ons is die leest als een lege configuratie bij
  de klant. Onleesbare uitvoer levert nu een waarschuwing in het log
  én een bevinding met reden `scanner_unreadable_output`, die als
  operatorwaarschuwing rendert in plaats van als antwoord over het
  doel.
- **Vier Playwright-specs liepen achter op de UI.** De navigatie heet
  sinds v0.9.0 "Overzicht" en de frameworktabellen staan achter een
  klik; twee specs zochten nog "Overview" en twee beoordeelden
  verborgen rijen zonder ze te openen. Dat bleef verborgen omdat de
  suite tegen een oude gebouwde binary draaide — `make playwright`
  bouwt en seedt, kaal `npx playwright test` niet.

## [0.9.0] - 2026-09-22

### Added

- **`standards` dimension: Internet.nl measurements, imported, not
  reimplemented.** `wanderer import internetnl <findings-file>` reads
  a `netnl-findings/v1` file (exported by the standalone **netnl**
  tool) and scores six rules — DNSSEC, SPF/DKIM/DMARC,
  STARTTLS/DANE, IPv6, RPKI, TLS configuration — by mapping
  Internet.nl's own verdicts, never recomputing its percentage score.
  Renders through the existing per-rule table (no new page); the
  imported Internet.nl report URL is now a clickable link in the
  Verdict text instead of inert text, and a target with no import
  shows "not measured" with the onbekend badge rather than an empty or
  good-looking row. The fleet screen's x/n sovereignty score is
  deliberately untouched by this dimension — see
  [assessor.md](docs/reference/assessor.md#the-standards-dimension)
  and the new how-to,
  [Feed Internet.nl results from CI](docs/how-to/internetnl-ci.md).
  Wanderer will not implement its own probes for any of these six
  measurement domains — see
  [Permanent non-goals](docs/explanation/internetnl-non-goals.md).

## [0.8.2] - 2026-09-22

### Fixed

- **Een scan zonder beoordeling maakte de demopagina leeg.** Gevonden
  door het live te doen: `POST /scans` op de draaiende instantie
  beoordeelt niet (dat is met opzet een aparte route), maar
  `latestCompletedScan` koos de nieuwste voltooide scan zonder te
  kijken of er een beoordeling bij hoorde. De publieke pagina zei
  daarna "nog geen meting voor dit domein" terwijl de hele
  geschiedenis er stond. Hij loopt nu de kandidaten van nieuw naar oud
  af en slaat een scan zonder beoordeling over. `POST /scans` is
  bewust níét gaan beoordelen: de pagina hoort tegen een half
  afgemaakte keten te kunnen.

## [0.8.1] - 2026-09-22

### Changed

- **De demopagina leidt nu met de score.** De publieke voorbeeldpagina
  toonde een kale "Nee — ..." zonder x/n, terwijl de antwoordpagina
  achter de inlog die wel had — de demopagina heeft een eigen sjabloon
  en was bij die wijziging overgeslagen. Het is de enige pagina die een
  bezoeker zonder inlog ziet.
- **De drie lagen staan in de UI en in een ADR.** `/ui/` is de vloot
  (toerist), de antwoordpagina één domein met de zeven vragen (boer),
  de onderbouwing de techniek (explorer) — met de twee
  frameworktabellen achter één klik. Vastgelegd in ADR-0018, die
  ADR-0017 vervangt.
- **Taalresten weg.** De stroomlabels (Certificaat, Netwerkpad,
  Hyperscaler, Derde partijen) en de navigatie zijn Nederlands; de
  kopzin noemt de stroomnaam niet langer twee keer.

## [0.8.0] - 2026-09-22

### Fixed

- **DNS-transactie-ID's kwamen uit `math/rand`**
  (`internal/probe/dns/resolver.go`, `internal/probe/soa/resolver.go`).
  Dat ID is de enige bescherming tegen een vervalst DNS-antwoord (RFC
  5452): wie het kan voorspellen, kan de resolver een ander antwoord
  voeren dan de nameserver gaf — en die antwoorden komen als bewijs in
  het rapport terecht. Beide resolvers trekken het ID nu uit
  `crypto/rand`.
- **De docker-regel in de README startte de server in plaats van de
  CLI.** `docker run ... wanderer-exapp:latest wanderer version` kwam
  nooit terug: het image heeft `ENTRYPOINT ["/start.sh",
  "/usr/local/bin/wanderer-exapp"]`, dus de argumenten gingen naar de
  ExApp-server. De regel overschrijft nu de entrypoint.

- **Eén keer is één keer: replayed findings-batches werden dubbel
  opgeslagen** (`2026-09-20-agent-enrollment`, run 03). Elke batch
  draagt nu een door de agent gegenereerde `X-Wanderer-Batch-Id`; de
  kern slaat een batch één keer op en beantwoordt een herhaling met
  `200 {"received": 0, "duplicate": true}`. De outbox bewaart die
  identificatie op schijf, zodat een batch die een herstart overleeft
  bij aflevering nog steeds wordt herkend.

- **Toegankelijkheid: contrast, kleur-als-enige-onderscheid, brede
  tabellen, lege tabelkop** (`2026-09-22-toegankelijkheid`, run 02).
  Alle oordeelkleuren (`ja`/`nee`/`onbekend`/`n.v.t.`,
  `soeverein`/`voldoende`/`afhankelijk`/`onbekend`) halen nu ten minste
  4,5:1 contrast bij hun werkelijke tekstgrootte (13,6px) — gecontroleerd
  met de WCAG 2.1-formule, niet geschat. De trends- en
  onderbouwingstabellen scrollen nu binnen hun eigen kader in plaats van
  de hele pagina horizontaal mee te trekken op 390px. De lege tabelkop
  op trends ("Report →") heeft nu een naam. Oordeelslogica is
  ongewijzigd — dit is uitsluitend een visuele/leesbaarheidsfix bovenop
  de axe-gate uit run 01. Zie [`docs/reference/accessibility.md`](docs/reference/accessibility.md):
  **een groene run betekent "geen geautomatiseerd te vinden fouten van
  dit type", niet "toegankelijk".** Vervolgens bleek de linkkleur
  (`--accent`, `#1a73e8`) op de onderbouwingspagina te licht tegen de
  getinte kaart-/rij-achtergronden (`#fafafa` resp. `#f9f3f3`): 4,32
  en 4,11 in plaats van 4,5. `--accent` is verdonkerd naar `#1558b0`
  (6,88 op wit, 6,59 op `#fafafa`, 6,27 op `#f9f3f3`).

### Added

- **GitHub Action** (`2026-09-21-distributie`, run 02). `action.yml` at
  the repo root: a composite action that downloads the published
  release archive for the runner's OS/arch, verifies it against the
  release's `checksums.txt`, runs `wanderer scan` + `wanderer assess`
  against one domain, and writes the score, which rule(s) decided the
  verdict, and a remediation sentence per `afhankelijk` rule to
  `$GITHUB_STEP_SUMMARY`. Inputs: `domain` (required), `fail-on`
  (`afhankelijk` | `onbekend`, empty by default — a sovereignty
  verdict is not a build error unless you opt in), `geoip` (optional
  mmdb path — without it, jurisdiction-dependent answers are honestly
  reported as `onbekend`, not silently dropped), `version` (defaults
  to latest). Outputs: `score`, `verdict`, `report-path`. The action
  runs entirely in the caller's runner: it talks to the scanned domain
  and to this repository's releases, and to nothing of ours — no
  telemetry, no default GeoIP download. Example workflow at
  `docs/examples/wanderer-scan.yml`; full reference at
  `docs/how-to/action.md`. Task 2.4 (exercising the action in this
  repo's own CI against a real domain) is out of scope for the builder
  role — it touches `.github/workflows/`, which this agent's token
  cannot push to.

## [0.7.0] - 2026-09-21

### Fixed

- **CAA werd nooit opgezocht** (`2026-09-21-caa-echt-opzoeken`, run
  01). `netResolver.LookupCAA` unconditionally returned `nil, nil` for
  every domain — the probe recorded "no CAA records" for everyone,
  always. Nagemeten op 2026-09-21: digid.nl, mijnoverheid.nl, and
  ncsc.nl all have real, restrictive CAA records (certsign.ro,
  digicert.com; ncsc.nl also an iodef) and all three still got "no CAA
  records — any public CA may issue". Every past
  `wand.operationeel.caa_restricts_issuance` verdict was worthless:
  the rule's scoring logic was correct, but it was never given real
  data to score. `git log` shows this adapter has read this way since
  the DNS probe was first written; there is no earlier commit where it
  queried anything.
  - `LookupCAA` now sends a real DNS query (type 257) via a hand-rolled
    UDP client, the same approach `internal/probe/soa` already uses
    for its own net.Resolver gap.
  - Finding nothing on the queried name, the probe climbs one label at
    a time to the registrable domain (RFC 8659 §3), reusing the
    registrable-domain heuristic already used by the scanner's
    NS-holder lookup (now `internal/domainutil.Registrable`). Records
    found on an ancestor carry `inherited_from`, and the assessor
    verdict text names that origin.
  - Audited the rest of `internal/probe` for the same "silently
    returns nothing" shape (task 2.1): the only other instance is
    `internal/probe/egress/flow.hasBPFCap`, which always returns
    `false` — but that is a disclosed placeholder ("root remains the
    only signal we honour"), not a claim of having checked and found
    nothing. Left as-is; out of scope for this change.

## [0.6.0] - 2026-09-21

### Added

- **Demo-pagina** (`2026-09-21-demo-pagina`, run 01). A public,
  read-only `/demo` route — on the root router, not under `/ui`, so
  it carries none of the login gate and none of the rest of the UI —
  shows the latest completed scan of exactly one pre-configured
  domain (`demo.target` in `serve.yaml`). It reuses the same
  `BuildAnswerVerdict` headline and `BuildFlowAnswers` onderbouwing
  the login-gated assessment page renders, not a second
  implementation, and states nothing about any other domain: no
  fleet, no organisations, no regelpagina's, no nav to the rest of
  the UI. There is deliberately no scan button: an open "scan mijn
  domein" button on a public page would turn this instance into a
  scanner-for-hire, which is an abuse surface this demo is not meant
  to prove. `demo.target` empty (the default) means the route does
  not exist at all — `/demo` 404s — and that fact is logged once at
  startup (`demo.disabled` / `demo.enabled`), the same shape
  `agent.ingest.inactive` already uses for "log the exceptional
  startup state".

## [0.5.1] - 2026-09-21

### Added

- **Wie bezit een drempel** (`2026-09-21-wie-bezit-een-drempel`). The
  `tls` and `variants` probes now carry the number their judgement
  flags rest on alongside the flag itself, out of the same constant
  used for the comparison: `tls.validity` adds
  `expiring_soon_threshold` (30 days) next to `expiring_soon`, and
  `http.variants` adds `path_count` (8) next to the existing
  `connection_budget` (24). `wand.operationeel.cert_validity` and
  `wand.operationeel.variant_convergence` — the two rules that only
  read those flags, never compare against a number themselves — now
  state that boundary on their regelpagina too, naming the observation
  that applies it ("de tls-waarneming hanteert 30 dagen") instead of
  "deze regel kijkt of iets aanwezig is". Rejected alternative: have
  the probes report only raw data (`days_left`) and move the decision
  into each rule's `Match` — cleaner in theory, but it pushes the same
  work onto every future rule and breaks any already-stored Finding
  that assumed the probe had decided. See
  [`docs/reference/assessor.md`](docs/reference/assessor.md#who-owns-a-threshold).

## [0.5.0] - 2026-09-21

### Added

- **Vloot en regels** (`2026-09-20-vloot-en-regels`). Domains are now
  tracked as a fleet, independent of scanning: `/ui/orgs/{slug}/fleet`
  lets a signed-in user add and remove domains, shows each one's last
  scan and schedule, and sorts on domain, score, change, and last
  scan (a never-scanned domain always sorts last). Score reads **x
  van n**, never ja/nee: the number of sovereign answers out of the
  number that could be answered, with unanswered questions shown
  separately and never counted as a pass or towards `n`, plus the
  heaviest open finding alongside the score. Every rule's page
  (`/ui/reporting/{framework}/{ruleID}`) now states its threshold as
  an explicit, human-readable value instead of leaving it implicit in
  the code, and shows one concrete **handeling** — naming the domain —
  for every target that scores `afhankelijk`; a rule without one fails
  the tests, same as a missing `Rationale`.
  `tests/playwright/specs/vloot-en-regels.spec.ts` (in the `scan-dev`
  project) covers adding a domain, sorting the fleet screen, and the
  regelpagina's threshold + handeling.

## [0.4.0] - 2026-09-20

### Added

- **Answer-first UI** (`answer-first-ui`). `/ui/` leads with one
  domain/host input instead of a fleet table; submitting (signed-in
  users only) starts a scan and lands on that target's answer page —
  one Dutch sentence, ja/nee/onbekend, naming the observation that
  decided it, never promoting an unanswered flow to "ja". The answer
  page fills in as findings land (meta-refresh fallback, no JS
  required) and links one click to the reasoning: the seven
  sovereignty flows plus accountability as plain-language questions,
  rule IDs and evidence collapsed. The fleet table, rule catalogue and
  matrix moved to `/ui/trends`, unchanged otherwise. `tests/playwright/specs/answer-first-flow.spec.ts` covers the
  door → answer → reasoning flow and the "onbekend is not a yes"
  case, in the `scan-dev` project (see ADR-0017 addendum).

## [0.3.1] - 2026-09-20

### Added

- **Geplande scans leveren ook een oordeel** (`assess-scheduled-scans`).
  After every successful scheduled scan, the scheduler now judges it with
  both rule packs (wand and EUCSF) — the same assessor pipeline `wanderer
  assess --framework both` and `POST /scans/{id}/assessments` use — and
  persists the resulting Assessments, so the report page shows a
  judgement without an operator having to run `wanderer assess` by hand.
  A failed assessment logs `scan.assess_failed` and leaves the scan in
  place; the next tick is unaffected. Schedules can opt out per entry
  with `assess: false` in the schedules YAML; the field is optional and
  defaults to on.

## [0.3.0] - 2026-09-20

### Added

- **Accountability dimension** (`propose-accountability-dimension`). wand
  gains a sixth, wand-native dimension — `accountability` — answering the
  sovereignty question DICTU's instrument does not ask: who is answerable
  for a piece of infrastructure, and can you actually reach them? Five new
  rules score it: `wand.accountability.registrant_identifiable`,
  `no_reseller`, `soa_rname`, `securitytxt`, and `ns_holder_transparent`;
  two continuity-flavoured rules land under the existing `operationeel`
  dimension instead — `domain_expiry` and `variant_convergence`. New
  Findings back them: the whois probe now parses RDAP entities
  recursively and emits `whois.registrant_identity`, `whois.reseller`,
  `whois.status`, and `whois.expiry`; a new SOA probe emits `dns.soa`
  (RNAME mailbox contactability — existence and MX presence only, no
  SMTP); the HTTP probe fetches `/.well-known/security.txt` and emits
  `http.securitytxt` (RFC 9116); a new variants probe walks all eight
  apex/www × IPv4/IPv6 × http/https paths under a 24-connection budget
  and emits `http.variants`; the scanner performs one RDAP lookup per
  unique nameserver-holder domain (`whois.ns_holder`) and records the
  organisation's declared registrant names at scan time
  (`config.expected_registrant`, set via `wanderer org add
  --expected-registrant NAME`, repeatable). All answer-sheet copy for the
  seven rules lives in one Dutch string table,
  `internal/assessor/wand/accountability_nl.yaml`; the report page
  renders it as five/seven plain-language questions with evidence
  collapsed underneath, not a rule dump. For `.nl` targets, SIDN's
  registry-wide redaction means two of the five accountability questions
  render "n.v.t." rather than a false negative — see
  [`docs/explanation/accountability-boundaries.md`](docs/explanation/accountability-boundaries.md).
- **Reason codes** (generic mechanism, first used by the accountability
  dimension). A `RuleResult`/`models.Rationale` may now carry a
  machine-readable `Reason`, classified in a single registry
  (`internal/assessor/reason.go`) as `structural` ("n.v.t.", excluded
  from worst-score and completeness) or `gap` ("onbekend", counts as a
  measurement hole), and as subject `target` or `scanner` — a
  scanner-subject reason (e.g. `scanner_no_ipv6`, when the scanning host
  has no working IPv6 route) renders as an operator environment warning,
  never as a property of the target. A dimension whose every rule carries
  a `structural` reason is marked not applicable and excluded from the
  target's overall score. Additive: assessments persisted before this
  change load unchanged.

### Changed

- `assessor.DICTUDimensions` is renamed to `assessor.WandDimensions` and
  now lists six dimensions (the DICTU five plus `accountability`).
  Consumers iterate the list; none may assume a fixed length.
  `models.DimensionHint` gains the `accountability` value.
- `organisations` gains an `expected_registrant` column (JSON array,
  default `[]`); `wanderer org add`/`org show` read and write it.

## [0.2.0] - 2026-09-19

Eerste release sinds v0.1.0: alles hieronder, plus vendored dependencies
(`vendor/`) voor offline builds.

### Added

- **TLS-chain geography** (`propose-tls-chain-geography`, closes Wave 2 of
  `research-high-signal-observability`). The cert rule scored *where* a
  cert was issued but never named *who* — the CA that controls the site's
  cryptographic identity. The scanner reads the apex `tls.issuer` +
  `tls.chain` into one observed `tls.chain_geography` Finding — "the TLS
  certificate for w3.org is issued by Google Trust Services (US); chain ←
  …" — naming the CA from an in-repo issuer-org/CN table (Let's Encrypt,
  DigiCert, Sectigo, GlobalSign, Google Trust Services, …) with the raw
  issuer as fallback. The `tls.chain` probe is enriched to record each
  intermediate's organisation and country (passive, from the presented
  certs). The existing `wand.juridisch.cert_issuer_eea` rule now leads its
  verdict with the named CA, and the certificate gains its own
  **Certificate** row in the Sovereignty overview. EEA scoring unchanged.
  Reuses `tls.issuer`/`tls.chain` — no new network, no schema change. This
  completes the seven who/where signals (Hosting, Mail, DNS, Transit, page
  origin map, CDN front, certificate).

- **CDN / front detection** (`propose-cdn-front`, the second Wave-2 lead
  of `research-high-signal-observability`). A CDN-fronted apex reads as
  "hosted at Cloudflare (US)" — but that is the edge, not the origin. The
  scanner correlates the apex `ip.asn` organisation with the
  `http.response` `server` header (and `tls.issuer` as corroboration)
  against a conservative CDN-signature table and emits one observed
  `http.cdn_front` Finding — "discord.com's apex is fronted by Cloudflare
  (US)", or "no CDN/edge front detected — apex served directly". It
  records which signal(s) fired (ASN org, server header) as evidence. The
  existing `wand.technologie.no_us_hyperscaler` rule now leads its verdict
  with the named front ("apex fronted by Cloudflare (US); …"), which the
  CDN / hyperscaler row of the Sovereignty overview renders; its
  US-hyperscaler-reach scoring is unchanged. Degrades gracefully without
  GeoLite2 (server-header-only) and on anycast edges. Reuses
  `ip.asn`/`http.response`/`tls.issuer` — no new network, no schema
  change. TLS-chain geography polish split to its own follow-up lead.

- **Web third-party origin map** (`propose-third-party-origin`, the first
  Wave-2 lead of `research-high-signal-observability`). The scanner
  correlates the `http.third_party` hosts (and the resource `kinds` they
  serve) with the `ip.asn` lookups run on them and emits one observed
  `http.origin_map` Finding, grouped by vendor — "example.com loads fonts
  from Google Fonts (US), scripts from jsDelivr (US)". A small in-repo
  host-suffix table (reusing `operatorBySuffix`) names the common vendors
  (Google Fonts/Analytics/Tag Manager, jsDelivr, cdnjs, Meta, …) with the
  ASN organisation as fallback; hosts from one vendor collapse into a
  single entry. The existing `wand.technologie.third_parties_eea` rule now
  leads its verdict with the non-EEA vendor names (the export surface)
  while keeping the in/out-EEA host count; all-EEA pages stay clean. The
  Third-parties row of the Sovereignty overview renders it. Degrades
  gracefully without GeoLite2 and on pages that load no third parties.
  Reuses `http.third_party`/`ip.asn` — no new network, no schema change.

- **Hosting identity** (`propose-hosting-identity`, Wave 1 of
  `research-high-signal-observability`; the fourth and last cheap
  who/where twin, after transit, mail, and DNS). The scanner correlates
  the apex `dns.a`/`dns.aaaa` addresses with the `ip.asn` lookups run on
  them and emits one observed `ip.hosting` Finding stating it plainly —
  "example.com is hosted at Hetzner (DE)". The apex IP's ASN organisation
  is the "who"; a small in-repo normalisation table friendly-names the
  common hosts (Hetzner, AWS, Microsoft Azure, Google Cloud, Cloudflare,
  OVH, Leaseweb, TransIP, …) and falls back to the raw organisation. The
  existing `wand.juridisch.apex_ip_eea` rule now leads its verdict with
  the operator, which the Hosting row of the Sovereignty overview renders.
  Degrades gracefully without GeoLite2 (operator undetermined), on anycast
  apex IPs (country undetermined), and on domains with no resolvable apex.
  Reuses `dns.a`/`ip.asn` — no new network, no schema change.

- **DNS hosting** (`propose-dns-hosting`, Wave 1 of
  `research-high-signal-observability`; structural twin of mail routing).
  The scanner correlates the `dns.ns` hosts with the `ip.asn` lookups run
  on them and emits one observed `dns.ns_hosting` Finding stating it
  plainly — "DNS for example.com is run by Cloudflare (US)". A small
  curated NS-host suffix table names the managed-DNS operator (Cloudflare,
  AWS Route 53, Azure DNS, Google Cloud DNS, NS1, TransIP, …) with the
  ASN organisation as fallback. The existing
  `wand.juridisch.ns_vendor_jurisdiction` rule now leads its verdict with
  the operator, which the DNS row of the Sovereignty overview renders.
  Degrades gracefully without GeoLite2 (operator only), on anycast
  nameservers (country undetermined), and on domains with no resolvable
  authoritative DNS.

- **Mail routing** (`propose-email-routing`, Wave 1 of
  `research-high-signal-observability`). The scanner correlates the
  `dns.mx` hosts with the `ip.asn` lookups run on them and emits one
  observed `dns.mx_routing` Finding stating it plainly — "inbound mail
  for example.com lands at Google Workspace (US)". A small curated
  MX-host suffix table names the operator (Google Workspace, Microsoft
  365, Proton, …) with the ASN organisation as fallback. The existing
  `wand.juridisch.mx_vendor_jurisdiction` rule now leads its verdict
  with the operator, which the Mail row of the Sovereignty overview
  renders. Degrades gracefully without GeoLite2 (operator only) and on
  domains with no MX.

- **Dev-mode scan from the UI** (`propose-ui-dev-scan`, ADR-0016).
  `wanderer serve --ui-allow-scan` (default off) adds a "Scan a target"
  form on the dashboard + the single sanctioned mutating route
  `POST /ui/scan`, which scans + assesses the target and redirects to its
  assessment page (overview + diagram). Read-only stays the prod
  default; the static read-only test is tightened (PUT/PATCH/DELETE
  blocked, `/scan` the only POST). SSRF guard unchanged; serve warns
  when enabled without UI auth.

- **`make install`** — installs the version-stamped `wanderer` binary
  onto your PATH (`~/.local/bin` by default; `PREFIX=/usr/local` for
  system-wide), plus `make uninstall`. Run `wanderer` instead of
  `./bin/wanderer`.

- **HTTP exposure scoring** (`propose-http-exposure`). A new
  `wand.operationeel.http_exposure` rule scores the passive exposure
  posture from signals the HTTP probe already observed: missing HSTS →
  afhankelijk, HSTS present but other baseline headers missing →
  voldoende, all present → soeverein; a Server / X-Powered-By stack
  disclosure is named in the verdict. The "what is exposed / misusable"
  axis — passive, no intrusive probing.

- **Sovereignty overview** (`propose-sovereignty-overview`, ADR-0015).
  A synthesis panel on the assessment page that re-groups the
  already-scored rule rationales into an ordered "what goes where" set
  of flows — Hosting, Mail, DNS, Transit path, CDN / hyperscaler, Third
  parties — each with its observed verdict and score. Pure presentation
  (`internal/ui/SovereigntyFlows`): no new collection, no jurisdiction
  logic in the view. The synthesis that answers the "weinigzeggend"
  feedback — the org/host as the spider in the web. (Textual list
  first.)
- **Sovereignty flow diagram** (`propose-sovereignty-diagram`). A
  server-rendered, **no-JS inline SVG** hub-and-spoke beside the
  overview table: the target at the centre, each flow a spoke whose
  node is coloured by its score — the visual "spider in the web".
  Reuses the flow model + the score colour variables. A progressive JS
  interactivity layer is a follow-up.
- **Org-level sovereignty roll-up** (`propose-org-sovereignty-rollup`).
  A "Sovereignty by flow" section on the dashboard (instance and
  per-organisation) that rolls the per-target flows up across the scans
  in scope — per flow category: how many targets, how many outside the
  EEA, and the worst score reached. The organisation-as-the-spider-in-
  the-web posture ("Mail: 3 of 5 outside EEA"). Reuses the flow model;
  no new collection.
- **DNS-hosting jurisdiction** (`propose-dns-hosting-jurisdiction`).
  The scanner now feeds `dns.ns` (nameserver) hosts to the IP probe,
  and a new `wand.juridisch.ns_vendor_jurisdiction` rule scores who
  runs the authoritative DNS and where — "your DNS is run by Cloudflare
  (US)" — mirroring the MX-jurisdiction rule (all-EEA → soeverein,
  split → voldoende, none → afhankelijk). Wave-1 lead from the
  high-signal observability direction. (`dns_redundancy` previously
  scored only NS *count*, never location.)
- **Transit-path probe** (`propose-transit-path-probe`). A new
  `transit` probe traces the network path to a target and attributes
  each hop — IP, reverse DNS, ASN, organisation, country, RTT — plus a
  `transit.path` aggregate, answering "where is this actually hosted
  and which jurisdictions does the traffic cross". Uses the
  unprivileged `tracepath`/`traceroute` tool (degrades to
  `transit.unavailable` when absent), reuses the GeoLite2 enrichment,
  and handles no-reply hops as gaps. New `wand.transit.eu_path` rule
  scores the destination jurisdiction (EEA → soeverein, non-EEA →
  afhankelijk) and names non-EEA transit hops informationally. First
  instance of the high-signal observability direction
  (`research-high-signal-observability`). New `transit-probe`
  capability spec.

First tagged release. Everything below was developed pre-1.0; the tag
exists so downstream consumers (e.g. the `wanderer-exapp` Nextcloud
ExApp) can pin a reproducible version instead of `@main`.

### Added

- **Nextcloud as OIDC login** for `wanderer serve --ui` — accept a
  Nextcloud (or any OIDC provider) as the identity hub. New
  `internal/auth/oidc` (go-oidc/v3 + x/oauth2, lazy discovery),
  server-side SQLite session table (migration 006), a gate that falls
  back through session → htpasswd break-glass → OIDC redirect, and a
  `serve.yaml` `oidc:` block. See ADR-0013.
- **Nextcloud as output** — publish each completed scan into a
  Nextcloud over WebDAV as a JSON-LD + Markdown bundle. New
  `internal/export/nextcloud` + a post-scan publisher hook (bounded
  retry, never fails the scan, ADR-0008 redaction + Evidence-drop
  before publish) and a `serve.yaml` `nextcloud:` block.
- **Marketplace distribution decided** — Wanderer ships as a Nextcloud
  AppAPI ExApp (architecture D) from the downstream `wanderer-exapp`
  repo; the core stays PHP/Composer-free. See ADR-0014.
- **Playwright smoke tests for the UI.** New `tests/playwright/`
  with `@playwright/test` 1.59.1 pinned, two spec files
  (`dar.spec.ts` covering DAR layering + organisation scope
  persistence + Analysis-page nav; `reporting-catalogue.spec.ts`
  covering the rule catalogue + status column), and a
  Makefile-driven workflow: `make playwright-install` (with
  signature verification, no lifecycle scripts per the global
  supply-chain rule), `make playwright` (boots `wanderer
  serve` against the configured DB, runs the spec set, tears
  down). Webserver block in `playwright.config.ts` handles the
  boot. New Go test
  `internal/ui/playwright_coverage_test.go` walks
  `docs/decisions/` for `## UI surface` sections and fails if
  a matching Playwright spec is missing — the ADR coverage
  contract from the OpenSpec proposal.

### Fixed

- The Reporting nav tab now threads the active org filter
  (`?org=<slug>`) through to `/ui/reporting`. The link was
  scope-aware in `fix-nav-org-context` but lost the filter in
  a later edit during the DAR layer restructure;
  `add-reporting-status-column` made the catalogue scope-aware
  again, so the nav link now matches. Caught by the new
  Playwright spec.

### Changed

- Reporting catalogue gained a compact "current state" column —
  worst score reached on the rule across the snapshots in
  scope, plus an "X of Y targets" triage hint. The full
  per-score matrix stays on Analysis; this is a hint so an
  operator with many rules can spot the problem rules at a
  glance. Catalogue is org-aware via `?org=<slug>` (mirrors
  Analysis). Rules with no recorded rationale render "no
  rationale yet". Spec amendment in
  `openspec/specs/web-ui/spec.md`.

- **DAR layer roles refined.** Mark refined the model on
  2026-05-10: *"bij dashboarding enkel goed/niet goed, analysis
  zie je de matrix en reporting de regels."* The UI now
  reflects that:
  - **Dashboard** stays slim: per-framework verdict pills
    (worst-score reached) plus the headline-stats strip plus
    the organisations list. The External / Internal posture
    blocks, Top concerns table, and Recent activity table are
    removed from the Dashboard — they answered steering
    questions that belong on Analysis.
  - **Analysis** moves to `/ui/analysis` (with `?org=<slug>`
    filter). It's the rule × score-counts matrix that
    previously lived at `/ui/reporting`. The per-target slice
    (`/ui/targets`) is reachable as "per-target view →" from
    the matrix page.
  - **Reporting** at `/ui/reporting` becomes a rule catalogue:
    every registered rule with framework, dimension,
    description, and rationale — no scoring data. The per-rule
    detail page at `/ui/reporting/{framework}/{ruleID}` keeps
    its existing shape.
  Spec delta in `openspec/specs/web-ui/spec.md` adds the new
  layer requirements with scenarios; `docs/architecture.md`
  rewrites the "Read-only operator UI" section around the
  refined roles.

### Fixed

- The DAR cross-page navigation now persists the active
  organisation scope across every tab. Selecting an org and
  clicking Analysis or Reporting no longer dumps the operator
  out of their context — Dashboard threads to
  `/ui/orgs/<slug>`, Analysis to `/ui/targets?org=<slug>`,
  Reporting to `/ui/reporting?org=<slug>`. The Reporting
  index, rule-detail, and Targets pages render a "Scope:
  {orgName}" pill in the header so the filtered view is
  visibly distinct from the global one. The Reporting nav
  tab now appears on Analysis pages too (was previously
  omitted because those handlers passed `HasReporting=false`,
  left over from when Reporting did not yet exist).
- The `/ui/targets` page accepts `?org=<slug>` to filter the
  targets list to one organisation, mirroring the existing
  filter on `/ui/reporting`. Unknown slug → 404.

### Added

- **Organisations** as a first-class concept. Every Target
  (perimeter domain or agent host) now belongs to exactly one
  Organisation; a seeded `default` Organisation picks up any
  pre-existing or unspecified Target. Migration 005 lands the
  schema (new `organisations` table, `targets.organisation_id`
  column, `o_default` seed). The full surface ships in one
  change: CLI (`wanderer org add/list/show/rename` plus
  `--from-yaml` bulk seed), `--organisation <slug>` flag on
  `wanderer scan` with `flag > env > yaml > default` precedence,
  `core.organisation` field in the agent YAML, `scan.organisation`
  fallback in `serve.yaml`, optional per-schedule
  `organisation:` field, instance-wide `/ui/` listing every
  organisation with drill-in links, per-organisation dashboard
  at `/ui/orgs/{slug}`, optional `?org=<slug>` filter on
  `/ui/reporting`, and three MCP methods (`org_list`,
  `org_show`, `org_targets`). Mark approved every recommendation
  in the design pass on 2026-05-03; the resolved-decisions
  table is preserved in
  `openspec/changes/archive/2026-05-04-add-organisation-pivot/proposal.md`.
- Per-check Reporting page in the operator UI. New routes
  `/ui/reporting` (list every rule that has fired across the
  persisted Assessments, with distinct-target counts per
  `soeverein` / `voldoende` / `afhankelijk` / `onbekend`) and
  `/ui/reporting/{framework}/{ruleID}` (per-rule deep dive: the
  rule's description and rationale plus every target the rule
  fired on, with a back-link to the originating scan's
  assessment page). The Reporting tab in the cross-page nav now
  lights up — `redesign-dashboard-pontificaal` reserved the slot;
  this change wires it. New aggregator helpers `RuleSummary` and
  `RuleTargetRows` in `internal/ui/aggregate.go`. Distinct-target
  counts mirror the dashboard's Top concerns convention: a rule
  firing twice on one target counts once. Spec delta in
  `openspec/specs/web-ui/spec.md` adds the index and detail
  contracts with scenarios.

### Changed

- The read-only operator UI's `/ui/` page is now a Dashboard in
  the strict sense: a pontificaal headline (last scan, total
  scans, external + internal coverage counts, frameworks
  scored), an explicit **External posture** block for perimeter
  targets (`Kind=domain`), and an **Internal posture** block for
  agent-host targets (`Kind=host`) with empty-state copy
  pointing at `wanderer agent` when no host is reporting yet.
  A small `nav.tmpl` partial renders Dashboard / Analysis /
  Reporting tabs across every UI page so the layering is
  reinforced everywhere; the Reporting tab is omitted until the
  sibling `add-reporting-per-check` proposal lands. The page's
  Top concerns and Recent activity tables are unchanged. Spec
  delta in `openspec/specs/web-ui/spec.md` adds the headline
  and external/internal split as requirements.

### Added

- YAML config file for `wanderer serve`. New `--config <path>`
  flag (and `WANDERER_CONFIG` env var) loads a YAML covering every
  operator-tunable setting: `listen`, `db`, `geoip`, `ui`,
  `schedules`, and the `scan.*` block. Setting precedence is
  flag > env > YAML > default, so `serve.yaml` is the durable
  source of truth and a one-off `--addr :7070` still wins
  cleanly. The parser is strict — typos like `htpasswrd` fail
  at startup with an error naming the bad field. New package
  `internal/serveconfig/` with full unit-test coverage of every
  resolver layer. `docs/operator.md` carries the schema, an
  example config, and a sample systemd unit. When `--config` is
  unset, `wanderer serve` behaves byte-identically to today.

### Added

- arm64 BPF build target for the egress flow probe. `gen.go` now
  passes `-target amd64,arm64` to bpf2go; both
  `connect_x86_bpfel.{go,o}` and `connect_arm64_bpfel.{go,o}` ship
  in the repo. Selection between the two artefacts is a build-time
  concern resolved by `//go:build` constraints, so a `wanderer
  agent` binary built for either GOARCH carries exactly one BPF
  object — no runtime detection logic. Closes the arm64
  follow-up named in ADR-0010; the addendum to that ADR records
  the landing. Verified at change time with native `go build
  ./...` plus `GOARCH=arm64 go build
  ./internal/probe/egress/flow/...`. A CI matrix for the cross
  build is intentionally out of scope and tracked separately.

### Added

- Optional reverse DNS annotation on flow Findings. When the
  operator sets `egress.flow.reverse_dns.enabled: true`, each unique
  destination IP in the sampling window is resolved via the host's
  resolver and the resulting Finding gets a `reverse_dns:
  "<hostname>"` attribute. Off by default — a PTR query leaks the
  observation back through the host's DNS path, which a sovereignty
  monitor cannot default-on without consent. Per-IP cache inside
  the Aggregator window guarantees one PTR query per unique IP per
  tick. ADR-0010 carries the privacy-tradeoff addendum; spec delta
  in `openspec/specs/egress-probe/spec.md`. Configurable
  `egress.flow.reverse_dns.timeout` (default 500ms) caps each
  individual lookup.

### Changed (breaking)

- The first-party rule pack — formerly named **`dictu`** after the
  Dutch government's *Dienst ICT Uitvoering* — has been renamed to
  **`wand`** (Wanderer-NL) per
  [ADR-0011](docs/decisions/0011-rename-dictu-to-wand.md). DICTU's
  publicly-available *Toetsingsinstrument Soevereiniteit
  Clouddiensten* remains credited as the inspiration; the rule
  pack's identity is MWest2020's. Affects: the Go package
  (`internal/assessor/dictu/` → `internal/assessor/wand/`), every
  rule ID (`dictu.<dim>.<short>` → `wand.<dim>.<short>`), the
  persisted `Assessment.Framework` value (`"dictu"` →
  `"wand"`), the CLI flag default (`--framework wand` is the new
  canonical), and every documentation surface. Schema migration
  v4 rewrites existing assessment rows on first `store.Open` —
  both the framework column and the JSON-encoded `criterium_id`
  strings inside the dimensions blob, in one transaction.
  External consumers reading the JSON API or the SQLite
  assessments table will see `framework: "wand"` after this
  change; integration code that pinned `"dictu"` needs updating.

### Added

- `--framework dictu` continues to work as a deprecated alias for
  `--framework wand` for one release. Operators using the alias
  see one stderr line at startup pointing at the canonical name
  and the docs that explain the rename. The alias goes away in
  the next release.
- `internal/ui/registry.go::lookupRule` accepts both `wand` and
  `dictu` as the framework key for one release so any DB row that
  bypassed the migration still renders against the live rule
  registry. Removed in the next release.
- ADR-0011 documents the legal motivation for the rename;
  ADR-0009 (dual-framework assessor) and ADR-0004 (assessor rule
  engine) gain rename addenda pointing at ADR-0011 so the
  package layout described in the older ADRs stays
  cross-referenceable.

### Added

- Operator UI Dashboard page (closes the DAR triad with the
  Analysis page that landed earlier today). `/ui/` now renders a
  posture summary (counts of targets per worst-dimension score
  per framework), top concerns (rules whose `afhankelijk`
  rationales span the most distinct targets, target-counted —
  one rule firing 50× on one target counts once), and recent
  activity (the five most recent scans across the estate, each
  linking to the per-scan Analysis page if it has an Assessment).
  An empty-state path renders a `wanderer scan <domain>` hint
  when no scans exist. New `internal/ui/aggregate.go` exposes
  pure-Go helpers (`WorstScore`, `PostureCounts`, `TopConcerns`,
  `RecentActivity`) covered by `aggregate_test.go`. End-to-end
  tests cover empty store, posture counts, target-counted
  concerns, and the activity-row cap.
  (`internal/ui/aggregate.go`, `internal/ui/aggregate_test.go`,
  `internal/ui/ui.go`,
  `internal/ui/templates/dashboard.tmpl`,
  `internal/ui/static/main.css`, `internal/ui/ui_test.go`)

### Changed

- Operator UI: the previous flat targets table that lived at
  `/ui/` moved to `/ui/targets`. The dashboard at `/ui/` is the
  new entry point; the targets table is one click away ("All
  targets →" in the dashboard header). All in-page back-links
  ("← all targets") on scan / drift / assessment pages now
  point at the dashboard with a secondary "all targets" link
  pointing at `/ui/targets`. Operators with bookmarks to the
  flat table need to update them.
  (`internal/ui/ui.go`, `internal/ui/templates/index.tmpl`,
  `internal/ui/templates/scan.tmpl`,
  `internal/ui/templates/drift.tmpl`,
  `internal/ui/templates/assessment.tmpl`)

- Operator UI Analysis page: `/ui/scans/{id}/assessment` renders
  every persisted Assessment for the scan as one card per
  framework, dimension cards with the score badge and
  completeness flag, and one row per Rationale showing the rule's
  CriteriumID + verdict + a "why this matters" expandable detail
  with cited evidence Findings linking back to the scan-detail
  page. Scans without an Assessment render an empty-state hint
  pointing at `wanderer assess`. The scan-detail page gains an
  "Open assessment →" link when at least one Assessment exists.
  `assessor.Rule` grows a required `Rationale` field — every
  DICTU and EUCSF rule now ships with a paragraph explaining what
  it observes and why it matters; new
  `TestEveryRuleHasRationale` per pack fails the build if any
  rule's Rationale is empty or duplicates the Description.
  Read-only contract preserved: every new handler is GET-only,
  the existing static-analysis test still pins it.
  (`internal/assessor/rule.go`,
  `internal/assessor/dictu/rules.go`,
  `internal/assessor/eucsf/rules.go`,
  `internal/ui/registry.go`, `internal/ui/registry_test.go`,
  `internal/ui/ui.go`,
  `internal/ui/templates/assessment.tmpl`,
  `internal/ui/templates/scan.tmpl`,
  `internal/ui/static/main.css`, `internal/ui/ui_test.go`)

### Changed (breaking)

- `assessor.Rule.Rationale` is now a required field on every Rule
  registered with `dictu.DefaultRules()` /
  `eucsf.DefaultRules()`. External consumers that build their own
  rule packs must populate the field; an empty value is caught by
  the per-pack `TestEveryRuleHasRationale` rather than going
  silently into production.

### Added

- GeoLite2 onboarding: `wanderer scan` and `wanderer serve` emit one
  warning to stderr at startup when no `--geoip` / `WANDERER_GEOIP_ASN`
  is configured, so a fresh-installed operator notices the missing
  ASN data instead of silently scoring half the DICTU rules
  `onbekend`. New `--no-geoip` flag (and `WANDERER_GEOIP_OPTIONAL=1`
  env) silences the warning for offline labs / CI without changing
  runtime behaviour. New `scripts/geoip-stub.sh` produces a
  deterministic empty-but-valid GeoLite2-shaped mmdb so the test
  suite can exercise the populated-but-empty branch without a real
  MaxMind license. `docs/operator.md` gains an explicit "GeoLite2
  setup" section (license-key acquisition, recommended
  `geoipupdate` via systemd timer, opt-out, test stub);
  `docs/architecture.md` and `docs/tutorial.md` link into it.
  Adds dev-time dependency `github.com/maxmind/mmdbwriter` (used
  only by the stub script via `//go:build ignore`).
  (`cmd/wanderer/geoip.go`, `cmd/wanderer/geoip_test.go`,
  `cmd/wanderer/scan.go`, `cmd/wanderer/serve.go`,
  `scripts/geoip-stub.sh`, `scripts/geoip-stub/main.go`,
  `docs/operator.md`, `docs/architecture.md`, `docs/tutorial.md`)

- Egress flow probe **kernel attach** lands. Earlier today the
  userspace half (Aggregator, Inspector surface, classifier reuse,
  agent wiring, ADR-0010) shipped with the BPF object compile
  deferred. The deferral is now closed: a pinned Fedora-42 builder
  container (`build/bpf-builder/Dockerfile`) and a
  `./scripts/bpf-build.sh` driver run `go generate` against the
  bpf2go directive in `internal/probe/egress/flow/gen.go`,
  producing committed `connect_x86_bpfel.{go,o}` artefacts. New
  `kernel_linux.go` (build-tagged `linux && amd64`) loads the
  embedded BPF object via `cilium/ebpf`, attaches to
  `tracepoint/syscalls/sys_enter_connect`, and feeds a perf-ring
  reader into the existing Aggregator. `cmd/wanderer/agent.go`
  constructs the kernel source eagerly when `egress.flow.enabled:
  true`; load failures are captured on Flow.SourceErr so
  Available() reports the specific reason without crashing the
  agent. `go build ./...` still works on hosts without
  clang/llvm — only the developer regenerating the BPF object
  needs the builder container.
  (`build/bpf-builder/Dockerfile`, `scripts/bpf-build.sh`,
  `internal/probe/egress/flow/gen.go`,
  `internal/probe/egress/flow/kernel_linux.go`,
  `internal/probe/egress/flow/kernel_stub.go`,
  `internal/probe/egress/flow/connect_x86_bpfel.go` (generated),
  `internal/probe/egress/flow/connect_x86_bpfel.o` (generated),
  `cmd/wanderer/agent.go`,
  `docs/decisions/0010-ebpf-flow-probe.md`,
  `docs/egress.md`, `.gitignore`)

- Egress runtime flow probe (eBPF) — userspace half landed
  2026-04-29; kernel attach deferred to a follow-up that needs a
  clang/llvm toolchain. The new `internal/probe/egress/flow`
  package ships an Inspector with proper `Available()` detection
  (kernel BTF + CAP_BPF + loader presence), an Aggregator that
  dedups by `(destination_ip, destination_port)` and emits one
  Finding per unique destination through the existing classifier,
  and a `Run` method the agent invokes only when
  `egress.flow.enabled: true` is set in the agent config. Default
  config does not construct the inspector, so the agent emits no
  `egress.flow.*` findings (not even `unavailable`) until an
  operator opts in. The CO-RE C source for the
  `sys_enter_connect` tracepoint program ships at
  `internal/probe/egress/flow/bpf/connect.bpf.c` for review;
  ADR-0010 documents the kernel-version contract and the
  deferred bpf2go integration.
  (`internal/probe/egress/flow/flow.go`,
  `internal/probe/egress/flow/flow_test.go`,
  `internal/probe/egress/flow/bpf/connect.bpf.c`,
  `internal/agent/config.go`, `cmd/wanderer/agent.go`,
  `docs/egress.md`, `docs/decisions/0010-ebpf-flow-probe.md`)

### Changed

- `docs/architecture.md` is rewritten around the three-modi triad
  (perimeter / inventory / egress) with a Mermaid diagram, per-modus
  prose, and four how-to-extend sections (perimeter probe, inventory
  inspector, egress scanner, DICTU rule). Cross-references the
  per-capability docs (`assessor.md`, `agent.md`, `egress.md`,
  `mcp.md`, `scheduling.md`, `drift.md`, `exporters.md`,
  `operator.md`, `observability.md`, `maintainability.md`,
  `tutorial.md`) so a new contributor lands in the right reference
  for whatever they are touching. The probe-level meta-finding
  convention is documented inline. (`docs/architecture.md`)

### Added

- Docker inventory inspector reports containers and images. The
  placeholder that emitted only `inventory.docker.unavailable` has
  been replaced with real Engine API reads via a unix-socket
  http.Client (stdlib only, no Docker SDK dependency). New
  ProbeIDs: `inventory.docker.container` (with `image`,
  `image_digest`, `state`, `status`, `created_at`, `labels`) and
  `inventory.docker.image` (with `digest`, `repo_tags`,
  `size_bytes`, `created_at`). Non-2xx Engine responses surface as
  `inventory.docker.error` with the status code attached;
  permission-denied / socket-missing branches keep emitting
  `inventory.docker.unavailable`. Read-only contract enforced: the
  inspector issues only GET calls to `/v1.41/containers/json` and
  `/v1.41/images/json`.
  (`internal/probe/inventory/docker/docker.go`,
  `internal/probe/inventory/docker/client.go`,
  `internal/probe/inventory/docker/docker_test.go`,
  `docs/agent.md`, `docs/findings.md`)

- Remote-mode `wanderer agent` no longer drops findings on a
  transient network outage. New `internal/agent/outbox.go`
  persists any batch that fails to POST after three retries (0s /
  250ms / 1s with jitter) to a local directory (default
  `/var/lib/wanderer/agent/outbox`), and drains the directory on
  the next tick before collecting fresh findings. The outbox is
  bounded by `core.outbox_max_bytes` (default 100 MiB); a corrupt
  spool file is renamed `<name>.corrupt` and skipped so it does
  not block the drain. Configuration knobs `core.outbox_dir` and
  `core.outbox_max_bytes` are optional. Refactored
  `agent.Remote.Send` exposes `MarshalBatch` and `SendBytes` so
  the outbox can re-POST the exact same body without
  re-marshalling.
  (`internal/agent/outbox.go`, `internal/agent/outbox_test.go`,
  `internal/agent/remote.go`, `internal/agent/config.go`,
  `cmd/wanderer/agent.go`, `docs/agent.md`)

- Egress classifier vendor / region table is now loaded from
  `internal/probe/egress/vendors.yaml` via `//go:embed`, so a
  contributor adding a new log shipper or webhook host edits a YAML
  file rather than Go source. Operators can override the embedded
  list with `wanderer agent --vendors <path>` or
  `WANDERER_VENDORS=<path>`; a missing file, malformed YAML, invalid
  regex, or missing required key is fatal at agent start. The
  classifier publishes the per-vendor `rule_id` from the YAML in
  the Finding's `classifier_rule` attribute, so an auditor can
  trace each verdict back to the line that produced it.
  (`internal/probe/egress/vendors.go`,
  `internal/probe/egress/vendors.yaml`,
  `internal/probe/egress/vendors_test.go`,
  `internal/probe/egress/classify.go`,
  `cmd/wanderer/agent.go`, `docs/egress.md`)

- `pkg/models.TargetKind` distinguishes a perimeter `domain` Target
  from an agent `host` Target. Public-domain validation (one dot,
  printable ASCII) still applies to `domain` Targets; `host` Targets
  use the new `NormaliseHost` helper which trims and lowercases but
  drops the TLD requirement so a bare Linux hostname like
  `webapp-01` round-trips. Migration 003 adds a `kind` column to the
  `targets` table with a `'domain'` default. New `Store.GetTarget`
  exposes the row, including Kind, by ID.
  (`pkg/models/target.go`, `pkg/models/target_test.go`,
  `internal/store/migrations.go`, `internal/store/sqlite.go`,
  `internal/store/store_test.go`, `cmd/wanderer/agent.go`,
  `docs/agent.md`)

### Fixed

- `wanderer agent` no longer fails with `domain: "<hostname>" has no
  TLD` on hosts whose `hostname` is a bare label. The agent now sets
  `Kind: TargetKindHost` on the bootstrap Target, so the validator
  uses host normalisation rather than the public-domain rules.

- Assessor rules that count or aggregate Findings by `ProbeID` now skip
  meta-rows (an `error` attribute, `no_answer: true`, or
  `unavailable: true`) before treating them as evidence. The
  `dictu.data_ai.mx_present` smoke test on a `.invalid` domain
  previously returned `voldoende` because the lookup-error `dns.mx`
  rows counted as configured mail exchangers; it now returns
  `onbekend`. New helper `assessor.IsEvidenceLike` plus a regression
  test pin the invariant. The probe-level meta-finding convention is
  now documented in `docs/findings.md`.
  (`internal/assessor/rule.go`, `internal/assessor/rule_test.go`,
  `internal/assessor/dictu/rules.go`,
  `internal/assessor/dictu/rules_test.go`, `docs/findings.md`)
- DICTU rule `dictu.juridisch.apex_ip_eea` looked for `ProbeID == "dns.A"`
  / `"dns.AAAA"` while the DNS probe emits the lowercase variants
  documented in `docs/findings.md`. The unit test agreed with the rule
  (also using uppercase) so the bug was invisible in CI but caused
  every real scan to return Onbekend for the apex jurisdiction. Rule
  and unit test are now both lowercase, with a comment pinning the
  invariant. (`internal/assessor/dictu/rules.go`,
  `internal/assessor/dictu/rules_test.go`)
- Scanner now feeds DNS- and HTTP-discovered hosts into the IP probe
  before it runs. Previously the IP probe only resolved `target.Domain`
  and the operator-provided `target.Related`; MX hosts (`dns.mx`) and
  third-party hosts (`http.third_party`) found by other probes were
  never looked up, so `dictu.juridisch.mx_vendor_jurisdiction`,
  `dictu.technologie.third_parties_eea`, and the third-party half of
  `dictu.technologie.no_us_hyperscaler` silently returned Onbekend on
  every real scan. New `expandRelatedFromFindings` helper builds an
  enriched target only for the IP probe (other probes still see the
  original target). `buildProbes` now orders the IP probe last so the
  HTTP probe has had a chance to discover third parties.
  (`internal/scanner/scanner.go`, `cmd/wanderer/scan.go`)

### Added

- SSRF guard for outbound probe traffic. `internal/probe/ssrf.go` ships
  a `SafeDialer` plus a static `*net.IPNet` table covering loopback,
  link-local, RFC1918, CGNAT, IPv6 ULA, IPv6 link-local and the cloud
  metadata IPs (169.254.169.254, fd00:ec2::254). The dialer is wired
  into the HTTP probe's `http.Client.Transport` and the TLS probe's
  `tls.Dialer`. `wanderer scan` and `wanderer serve` gain
  `--allow-private-targets` (default off — private blocked); the
  `POST /scans` handler refuses requests whose domain resolves only to
  private addresses unless the flag is set, so an authenticated API
  client cannot turn the scanner into an internal-network probe. Unit
  tests cover one blocked family per address class.
  (`openspec/changes/fill-mvp-gaps` goal #3)
- Passive subdomain discovery. `internal/probe/tls/tls.go` extracts SAN
  names from the apex certificate and emits each as a `dns.subdomain`
  Finding tagged `source: "ct_log"`. `internal/probe/dns/subdomains.go`
  probes 18 common prefixes via the system resolver; resolving names
  emit `dns.subdomain` Findings tagged `source: "prefix_probe"`. When
  every prefix resolves to the same IP set, the probe collapses the
  noise into a single `dns.subdomain.wildcard` Finding rather than 18
  spurious hits. Discovered subdomains feed pass 2 of the scanner via
  `expandRelatedFromFindings` so the IP probe resolves them. Unit tests
  cover hit / miss / wildcard against a fake resolver.
  (`openspec/changes/fill-mvp-gaps` goal #4)
- Amass importer. `internal/scanner/amass.go` parses the JSONL produced
  by `amass enum -json` and returns the FQDN list to `target.Related`.
  `wanderer scan --amass <file>` and `POST /scans` `amass_json` field
  (server-local path only; no inline body) wire it through. Malformed
  JSON aborts at startup so an unenriched scan does not silently look
  fine. `docs/operator.md` documents the
  `amass enum -passive -d … -json out.json && wanderer scan … --amass
  out.json` recipe.
  (`openspec/changes/fill-mvp-gaps` goal #5)
- EU CSF / SEAL rule pack. New `pkg/models.SealLevel` (SEAL0–SEAL4)
  and `models.Framework` enum. `internal/assessor/eucsf/rules.go`
  ships five rules — `eucsf.sov2.cert_issuer_eu`,
  `eucsf.sov2.apex_jurisdiction`, `eucsf.sov3.mx_jurisdiction`,
  `eucsf.sov4.operational_eu`, `eucsf.sov6.no_us_hyperscaler` —
  with at least one EU and one non-EU fixture per rule.
  `wanderer assess --framework dictu|eucsf|both` selects which pack
  runs, plumbed through CLI flags, the HTTP API, and persistence.
  `docs/assessor.md` carries the SEAL section with the score-mapping
  table.
  (`openspec/changes/fill-mvp-gaps` goal #6)
- Read-only operator UI on `wanderer serve` (`--ui`). Mounts at
  `/ui/` with three GET-only routes: `/` (target overview with
  latest scan and worst-dimension framework score per target),
  `/scans/{id}` (findings grouped by probe prefix), and
  `/targets/{id}/drift` (drift findings since `?since=<RFC3339>`).
  Templates and CSS are embedded via `go:embed`; no JavaScript, no
  external assets. Authentication is HTTP Basic against an htpasswd
  file (`--ui-htpasswd <path>` or `WANDERER_UI_HTPASSWD`). Only
  bcrypt entries (`$2a$`/`$2b$`/`$2y$`) are accepted; `$apr1$` MD5,
  `{SHA}` SHA-1, `$5$` and `$6$` crypt entries are rejected at
  startup with an explicit "use bcrypt (`htpasswd -B`)" error — one
  algorithm = one battle-tested verification path. The htpasswd
  file is re-read on every request so credentials can rotate without
  restarting. `ui_test.go` includes a static-analysis check that
  greps the package source for `r.Post|Patch|Delete|Put` and fails
  the build if any mutating handler appears, locking in the
  read-only invariant. Default is off; the JSON API and existing
  flags are unchanged. (`internal/ui/`, `cmd/wanderer/serve.go`,
  `openspec/changes/fill-mvp-gaps` goal #7)
- Concurrent pass-1 execution. The scanner now fans out DNS, TLS,
  HTTP and WHOIS probes via `errgroup.WithContext`, each wrapped in a
  `defer recover()` that converts panics to a nil group error so a
  single misbehaving probe cannot poison the whole scan. Pass 2
  (the IP probe) still runs serially after the pass-1 join so it can
  consume hosts the others discovered. The global budget remains a
  single `context.WithTimeout`. A wall-clock test asserts pass 1
  finishes in roughly the slowest probe's duration, not the sum.
  (`openspec/changes/fill-mvp-gaps` goal #8)
- RDAP / WHOIS probe. `internal/probe/whois/whois.go` calls
  `https://rdap.org/domain/<domain>` (injectable for tests) with a
  5-second timeout and walks the vCard array per RFC 7483. Emits
  `whois.registrant` (country, juridisch dimension, finding
  severity), `whois.registrar` (name, info), and a single
  `whois.unavailable` Finding on any network/parse failure so the
  rest of the scan continues. New rule
  `dictu.juridisch.registrar_jurisdiction` consults the registrant
  country (EEA → soeverein, outside-EEA → afhankelijk, absent →
  onbekend). Stdlib `net/http` only — no WHOIS-43 socket, no
  third-party SDK. Tests cover happy path, HTTP error, malformed
  JSON, empty domain, and no-entities cases.
  (`openspec/changes/fill-mvp-gaps` goal #9)
- Numbered schema migrations. `internal/store/migrations.go`
  introduces a `schema_migrations` table and a versioned migration
  slice. The current schema becomes migration 001 (idempotent
  `CREATE TABLE IF NOT EXISTS` so pre-migration databases adopt it
  cleanly) and the `findings.source_modus` ALTER becomes migration
  002. The previous string-matched ALTER tolerance is removed in
  favour of the migration runner. Tests cover: fresh DB applies all
  migrations, a DB at version N applies only N+1..M, and a failing
  migration rolls back without recording its version.
  (`openspec/changes/fill-mvp-gaps` goal #10)
- End-to-end integration tests in `internal/assessor/dictu/integration_test.go`
  that drive the real DNS probe through the real DICTU rules. Pins the
  probe-ID/assessor-ID contract for `apex_ip_eea`,
  `mx_vendor_jurisdiction`, and `third_parties_eea` so future drift on
  either side breaks the build instead of silently returning Onbekend.
- Scanner unit test `TestIPProbeReceivesDiscoveredHosts` pins the
  fan-out invariant: the IP probe sees discovered hosts in
  `target.Related`, while other probes continue to see the original
  target.
- Egress probe: agent-side observation of where data goes when it
  leaves the host. New `internal/probe/egress/` walks configured
  config files (`.env`, `.yaml`, `.yml`, `.toml`, `.ini`, `.conf`,
  `.json`), `/proc/<pid>/environ`, and systemd unit files, then
  classifies discovered URLs and hosts into nine categories
  (`object_storage`, `database`, `smtp`, `oidc`, `log_shipper`,
  `webhook`, plus `unknown` / `unconfigured` / `error`). Findings
  are tagged with `SourceModus = "egress"` and carry a
  `classifier_rule` attribute. Optional GeoLite2 annotation adds
  ASN/organisation/country per host. The redactor runs in front of
  every value emission path; ADR-0008 documents the contract and
  test discipline. Symlinks pointing outside the configured root
  are not followed. `docs/egress.md` is the operator guide.
  (`openspec/changes/add-egress-probe`)
- Inventory probe + agent: new `wanderer agent` subcommand running
  host-side inspectors (systemd, dpkg, rpm; nextcloud opt-in;
  docker as graceful-unavailable placeholder pending a follow-up).
  New `pkg/models.SourceModus` field tags every Finding with its
  origin (perimeter / inventory / egress / drift) so the assessor's
  completeness calculation can distinguish them; the `findings`
  table gains a `source_modus` column with idempotent migration.
  New `POST /scans/{id}/findings` endpoint authenticates agents via
  HMAC-SHA256 over `<timestamp>\n<body>` with a ±5-minute replay
  window (constant-time compare; single 401 surface). Agent config
  in YAML covers local-mode (writes to a shared SQLite file) and
  remote-mode (HMAC-signed HTTPS to a central core). ADR-0007
  records the trust-model rationale; `docs/agent.md` is the
  operator guide.
  (`openspec/changes/add-inventory-probe`)
- Scheduling + drift: an in-process cron scheduler runs alongside
  `wanderer serve` (via `--schedules <file>`), invoking
  `scanner.Scan` per tick and feeding each new scan to the drift
  engine. New `internal/drift/` engine compares consecutive scans of
  the same target and emits `drift.*` Findings (TLS issuer, days
  left, MX/NS sets, IP country, HTTP third parties). New
  `wanderer diff <scan-a> <scan-b>` CLI prints would-be drift as
  markdown without touching the store. New `GET
  /targets/{id}/drift?since=<RFC3339>` HTTP endpoint. ADR-0006
  records why the scheduler is in-process rather than a Kubernetes
  CronJob.
  (`openspec/changes/add-scheduling`)
- MCP server: `wanderer mcp` subcommand speaks the Model Context
  Protocol over stdio (line-delimited JSON-RPC 2.0). Exposes five
  tools (`scan_domain`, `get_scan`, `list_scans`, `assess_scan`,
  `get_assessment`) and the `wanderer://` resource family for
  reading scans and assessments. Hand-rolled dispatcher in
  `internal/mcp/`; no new dependencies. ADR-0005 records the
  transport choice. `docs/mcp.md` carries the install snippet for
  Claude Desktop / Claude Code.
  (`openspec/changes/add-mcp-server`)
- Exporters: `wanderer export <findings|scans|assessments>` subcommand
  with `--format csv|jsonl`, file or stdout output, and composable
  `--scan`, `--probe`, `--dimension`, `--since`, `--until` selectors
  pushed down to the SQL query. Adds `internal/export/` writers,
  `store.ListFindings` / `ListScans` / `ListAssessments` query
  helpers (with a `Selectors` type), and `docs/exporters.md` for
  recipes (Excel, jq, Grafana, diff).
  (`openspec/changes/add-exporters`)
- Assessor: `pkg/models.Assessment` and its supporting types
  (`Score`, `Completeness`, `DimensionScore`, `Rationale`), the
  `internal/assessor` rule engine, the DICTU MVP rule set under
  `internal/assessor/dictu/` (10 rules across four dimensions),
  markdown/JSON/text report renderers, the `wanderer assess` CLI
  subcommand, and `POST /scans/{id}/assessments` +
  `GET /assessments/{id}` on the HTTP API. Assessments are persisted
  in a new `assessments` table via `store.CreateAssessment`,
  `store.GetAssessment`, and `store.ListAssessmentsForScan`. ADR-0004
  records why rules are Go functions rather than a DSL.
  (`openspec/changes/add-assessor`)
- Maintainability baseline: `CHANGELOG.md`, `CODEOWNERS`, the
  `docs/decisions/` ADR folder with seed records for the OpenSpec
  workflow, API stability classes, and dependency policy, plus
  `docs/maintainability.md` as the single contributor entry point.
  (`openspec/changes/add-maintainability-baseline`)
- Initial MVP scanner suite: DNS (A/AAAA/MX/NS/CNAME/TXT/CAA), TLS
  chain + crt.sh certificate-transparency lookup, IP→ASN→country via
  a local MaxMind GeoLite2 database, and HTTP apex fetch with
  third-party resource extraction. Findings persist to SQLite through
  `modernc.org/sqlite`, the `wanderer` CLI exposes `scan` and `serve`
  subcommands, and a chi-based HTTP API serves `POST /scans` and
  `GET /scans/{id}`. slog (JSON) and Prometheus counters are wired
  into scanner and probes; OpenTelemetry traces were intentionally
  deferred (see `docs/observability.md`).
  (`openspec/changes/archive/2026-04-24-init-mvp-scanners`)

[Unreleased]: https://github.com/MWest2020/wanderer/compare/v0.12.2...main
[0.12.2]: https://github.com/MWest2020/wanderer/compare/v0.12.1...v0.12.2
[0.12.1]: https://github.com/MWest2020/wanderer/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/MWest2020/wanderer/compare/v0.11.2...v0.12.0
[0.11.2]: https://github.com/MWest2020/wanderer/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/MWest2020/wanderer/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/MWest2020/wanderer/compare/v0.10.1...v0.11.0
[0.10.1]: https://github.com/MWest2020/wanderer/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/MWest2020/wanderer/compare/v0.9.2...v0.10.0
[0.9.2]: https://github.com/MWest2020/wanderer/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/MWest2020/wanderer/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/MWest2020/wanderer/compare/v0.8.2...v0.9.0
[0.8.2]: https://github.com/MWest2020/wanderer/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/MWest2020/wanderer/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/MWest2020/wanderer/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/MWest2020/wanderer/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/MWest2020/wanderer/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/MWest2020/wanderer/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/MWest2020/wanderer/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/MWest2020/wanderer/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/MWest2020/wanderer/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/MWest2020/wanderer/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/MWest2020/wanderer/compare/v0.1.0...v0.2.0
