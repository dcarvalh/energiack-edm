# openEDM

Energ-IACK 2026 · Défi 2 « EDM citoyen et souverain ».

**New here? Read [`START_HERE.md`](START_HERE.md)**: what is done and not done, run it in 5 minutes, where the code lives, next steps.

An open-source Energy Data Management tool (EDM) that a commune **owns**: open data format, readable code, runs on any static host
or on its own server with a database and logins, and the same format lets communes compare and share. Built at the
Energ-IACK hackathon, Geneva, 13–14 Nov 2026. **The project goes on after the hackathon: next presentation on Tue 1 Dec 2026.**

**Main link, the server version: https://openedm.isdeveloped.app/** The app on PostgreSQL, with several
municipalities, file imports through a staging area, and four roles (admin, technique, elu, public) enforced by the
server. "Log in" (top right) shows one-click demo accounts for each role. Fictional data only.

**Open static copy: https://dcarvalh.github.io/energiack-edm/** (FR/EN toggle top right; direct links `…/fr/` and `…/en/`, also `?lang=en`). GitHub
Pages, no login, every page visible; Data and Municipalities (upload, manage municipalities) say they need the
server version, with a link.

**Pitch deck: [French](https://dcarvalh.github.io/energiack-edm/pitch/) · [English](https://dcarvalh.github.io/energiack-edm/pitch/en.html)**
Seven slides in the browser; it also runs offline from `prototype/pitch/` (see "Pitch deck" below).

## What it shows

| View | For whom | What |
|---|---|---|
| **Accueil / Welcome** | everyone | the idea, who it is for (planned indicators per audience), what is online, next steps |
| **Gestion / Manage** | the commune's energy service | KPIs (energy, estimated cost, CO₂ vs 2030 target, fossil-heated sites, solar), monthly chart by fluid, CO₂ trajectory to 2030, site table with alerts incl. data defects. A site page has its monthly history per fluid, every meter with raw readings and quality flags, buildings, installations, heating history and a CSV download |
| **Citoyen·ne·s / Citizens** | residents | the year in one sentence, progress to the 2030 targets, numbers per resident (totals when the population is unknown), what changed |
| **Carte 3D / 3D map** | everyone | **Rive-Claire** (default): the challenge's fictional commune as schematic 3D blocks coloured by measured 2025 readings; scenery (lake, roads, trees) is generated. **Geneva**: 10,574 real buildings in central Geneva (SITG footprints and heights) on swisstopo terrain and aerial photo, coloured by heat index, heating energy, solar potential (real) or electricity and water (simulated, flagged). In Genève (démo) its sites are highlighted; a site's building panel shows its simulated readings and opens its building sheet |
| **Qualité / Data quality** | energy service, other communes | the import report: rows read, loaded, rejected; re-import of the same file adds 0 rows; 17 checks (reference IDs and links, unknown meter, month, unit, value, duplicates, gaps, estimated, negative, spikes, unusual zeros, two-monthly readings, kWh conversion, sub-meter vs parent, meter dates) with every finding, a link to the site and a CSV |
| **Comment ça marche / How it works** | jury, other communes | why sovereign, the Geneva context with sources, the open data model |
| **Données / Data** | energy service (server version only) | upload a ZIP of CSV files for the selected municipality: each table is recognised by its columns, the upload waits in a staging area with its quality report, rows can be corrected or removed, then it is committed or discarded. Also the loaded tables, row by row |
| **Localités / Municipalities** | administrators (server version only) | the municipalities on this server: create one (country: Switzerland or France), import a real 3D map for it from the national platform, delete one with all its data |
| **Utilisateurs / Users** | administrators (server version only) | every account and its role, roles changed in place, what each role sees |

### Logins and roles (server version)

| Role | Sees |
|---|---|
| Visitor / Public | Welcome, Citizens, 3D map, How it works; site pages without raw readings |
| Élu·e / Elected official | + Manage |
| Service technique / Technical staff | + Data quality, Data (imports), raw meter readings, CSV exports |
| Administrateur·rice / Administrator | + Municipalities, Users |

The server enforces this on the data: below "technical staff", `data.json` comes without raw readings or the quality
report. Pages the role cannot open ask for a login. On a static host (the Pages demo) there are no accounts and
every page is open.

### Several municipalities (server version)

One server holds several municipalities, each with its own buildings, meters, readings, imports and quality report
(every table is keyed by municipality, so two communes can use the same IDs). Once logged in, a selector in the side
menu switches between them. Rive-Claire is created at start as the demo. To add one: as administrator, **Localités ›
New**, then as technical staff **Données** and upload a ZIP in the Rive-Claire CSV format (`rive-claire/csv/`).
**Genève (démo)** is built in too: 39 real Geneva buildings in one neighbourhood (Plainpalais / Jonction; addresses and EGIDs from SITG) plus public lighting, with
**fully simulated** meters and readings (`tools/make_geneva_fake.py` → `geneve/csv/`, also zipped as
`geneve/geneve-energy-data.zip`, a ready-made upload example). A permanent banner and a "simulated" tag on every
figure say so. The static Pages demo shows Rive-Claire, Genève (map only) and Genève (démo)
(`prototype/data-geneve-demo.json`). With one-click demo accounts on, demo accounts are view-only: they see every page their role allows but change nothing (no import, delete, 3D map or role change); making changes needs a real account.

**Import a real 3D map per municipality (server version).** As administrator, **Localités › Carte 3D…**: search a
place and pick a zone size (up to 10 km), on the national platform of the municipality's country — **Switzerland**
(`geo.admin.ch`: GWR buildings, swissALTI3D terrain, SWISSIMAGE aerial) or **France** (IGN: BD TOPO, RGE ALTI, BD
ORTHO). The fetch runs in the background with a progress bar (in a floating chip and the Municipalities list); the
buildings are matched to the municipality's sites by their federal id (EGID in CH, RNB in FR), and real
**OpenStreetMap** footprints are draped over the blocks where available. The map is stored per municipality and
re-import replaces it. Needs outbound internet from the server; the OSM footprints are a best-effort overlay cached
per 1 km cell (see `docs/deploy.md`). Code: `tools/fetch_swiss_map.py`, `tools/fetch_france_map.py`, `server/mapjobs.py`.

Data: the organisers' fictional **Rive-Claire** dataset (CC BY 4.0): 48 sites, 50 buildings, 64 installations, 172 meters,
9,437 monthly readings 2021–2025. Rules applied from the dataset's dictionary: on-site electricity = EL + PV − EL-INJ;
heat = gas × 0.90 (gross → net) + district heat + oil + pellets; oil and pellets are deliveries; duplicate readings: first kept.
The checks are in `tools/rc_quality.py` (`python tools/rc_quality.py --selftest` injects one defect of each kind).
Rejected rows never reach the figures. Negative values and abnormal spikes are replaced in the totals by the median of the same month in other
years (the site shows an alert). Other flagged rows are loaded as they are and listed.
CO₂ = the dataset's factors (direct on-site emissions, so electricity and district heat count 0). Costs use **assumed**
prices, labelled "estimated". Licences and attributions: `THIRD_PARTY.md`.

## Run it locally

No build step, no framework, no external requests: `prototype/` is the whole app.

```bash
python3 -m http.server 8000 -d prototype     # then open http://127.0.0.1:8000/
```

Pushing to `main` deploys to GitHub Pages (`.github/workflows/pages.yml` publishes `prototype/`).

**With a database and logins** (PostgreSQL + API + Caddy web server, any Docker host):

```bash
cp .env.example .env          # set POSTGRES_PASSWORD (openssl rand -hex 24); DEMO_LOGIN=1 for one-click demo accounts
docker compose up -d --build  # open http://127.0.0.1:8088/ (Rive-Claire is loaded at start; re-imports add 0 rows)
docker compose exec api python -m server.cli adduser <name> --role admin     # a real account; asks for the password
tools/check_stack.sh          # full check in a throwaway copy of the stack: data, re-import, every role
tools/check_upgrade.sh        # a database created by origin/main starts with your code and keeps its data
```

The same app reads its data from PostgreSQL. Putting it on a server with HTTPS, roles, demo accounts, deploys and
backups: `docs/deploy.md`.

## Pitch deck

**Live: [French](https://dcarvalh.github.io/energiack-edm/pitch/) (`index.html`) · [English](https://dcarvalh.github.io/energiack-edm/pitch/en.html) (`en.html`)**
The pitch as a web page: a title slide and six slides, with short clips of the app, small animations and a QR code to
the server version (openedm.isdeveloped.app). Both decks use the same clips, recorded with the app in French. A
change to one deck goes into the other too.

- **Keys:** → / space / click = next, ← (or a click on the left quarter) = back, Home / End, `F` = full screen.
- **Run it locally, no server and no internet:** `prototype/pitch/` holds everything it needs (font, clips, QR code).
  Clone the repo (or "Code › Download ZIP" on GitHub), then open `prototype/pitch/index.html` (or `en.html`) in a browser. That folder
  can also be copied alone, to a USB stick for example. Only the QR code needs a connection, on the phone that scans it.
- **Or through the local server:** `python3 -m http.server 8000 -d prototype`, then http://127.0.0.1:8000/pitch/ (English: /pitch/en.html)
- **Edit a slide:** one `<section class="slide">` per slide in `prototype/pitch/index.html` and `en.html`.
- **Re-record a clip** (needs the tools setup under "Files"; then copy the MP4 to `prototype/pitch/clips/`):

```bash
.venv/bin/python tools/record_video.py --shots manage,quality,citizens --size 1280x720 --zoom 1.75 --slow 3   # Gestion, data quality, citizen page
.venv/bin/python tools/record_video.py --shots map_click --size 1280x720 --zoom 1.5    # Rive-Claire map: zoom, click a school, its building sheet
.venv/bin/python tools/record_video.py --shots map_ge --size 1200x900 --zoom 1.5       # Geneva 3D view
```
  The 3D shots record in slow motion (`--slow`, set per shot) and play back at real speed, so they stay smooth on a
  machine without a GPU. The poster is the clip's first frame: `ffmpeg -i clip.mp4 -frames:v 1 -q:v 3 clip.jpg`.

## Files

```
prototype/index.html    the whole app (one file); every visible string in the T.fr / T.en dictionaries
prototype/data.json     the dataset, in the open format described on the "How it works" page
prototype/map3d.js      the 3D map (three.js + three-mesh-bvh, vendored in prototype/vendor/, loaded only when the tab opens)
prototype/vendor/fonts/  the Inter font (OFL), so the app looks the same on every system without loading anything from outside
prototype/map-rc/       Rive-Claire map data      prototype/map/   Geneva map data (≈ 13 MB)
tools/import_rive_claire.py    builds data.json from the organisers' Rive-Claire guide
tools/make_rive_claire_map.py  builds prototype/map-rc/ from the same guide (--out/--scale/--year)
tools/make_map.py       builds prototype/map/ from SITG + swisstopo (--box/--out/--step/--px/--tiles)
tools/fetch_swiss_map.py   fetches a real 3D map for any Swiss zone at import time (GWR + swissALTI3D + SWISSIMAGE + OSM footprints)
tools/fetch_france_map.py  same for France (IGN BD TOPO + RGE ALTI + BD ORTHO); server/mapjobs.py runs the import in the background
tools/check_page.py     headless browser check: all views, FR/EN, desktop/phone, light/dark, JS errors, overflow
                        (on the server version: CHECK_ROLE=admin logs in first and adds the server-only views)
tools/record_video.py   records clips of the app: one MP4 per shot + joined file in video-out/
                        (--lang fr|en, --shots, --size, --zoom, --url, --audio); edit SHOTS at the top of the file
prototype/pitch/        the pitch deck, self-contained: index.html (French), en.html (English), clips/, fonts/, qr-server.svg (see "Pitch deck")
prototype/api/config.json  {"server": false} on a static host; on the server the API answers instead (logins on)
compose.yaml, .env.example the server version: PostgreSQL + API + Caddy
server/                 the API (FastAPI): schema.sql, store.py (database ↔ data.json), auth.py (accounts, roles), cli.py
tools/check_stack.sh    end-to-end check of the server version, incl. a second municipality from a ZIP (also run on every pull request)
tools/check_upgrade.sh  upgrade check: a database created by main must start with the new code, nothing lost (every pull request)
tools/csv_detect.py     recognises which table an uploaded CSV is, from its column names
tools/make_geneva_fake.py  generates geneve/: the fictional second municipality (CSV tables + ZIP to upload)
tools/check_roles.py    headless check of the app as a visitor and as each role, FR/EN, desktop/phone
docs/deploy.md          the server version: run, roles, demo accounts, hosting, deploys, backups
docs/research.md        what Geneva has today, with sources
rive-claire/            the Rive-Claire dataset as published by the organisers (guide, workbook, CSV tables)
docs/rive-claire-data.md  the Rive-Claire dataset: tables, rules, known defects
plan.md                 team plan, decisions, state, what's missing, next steps
```

The two Rive-Claire tools read the organisers' guide from `data/rive-claire/` (the dataset, CC BY 4.0, with its CSV tables).
Set up the tools:

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/playwright install chromium
.venv/bin/python tools/import_rive_claire.py
.venv/bin/python tools/check_page.py http://127.0.0.1:8000/
```

## Rule for contributors

Only public or fictional data goes in this repo and on the site. Data received under confidentiality at the event
(partner APIs, real municipal cases) stays on your own machine and never in git.

## Working together

- **Ideas and bugs:** open an issue (no GitHub skills needed): https://github.com/dcarvalh/energiack-edm/issues/new/choose
- **Code:** one branch per change (`feat/<name>` or `fix/<name>`, from an up-to-date `main`), then a pull request into
  `main`. Squash-merge when the checks pass; merging deploys the Pages site in about a minute. The server version is
  updated by hand for now (`docs/deploy.md`).
- **Check before the PR:** serve `prototype/` locally and run `tools/check_page.py http://127.0.0.1:8000/`. To run only
  the check, `pip install playwright==1.65.1` is enough (the rest of `requirements.txt` is for the map tools).
- **Avoid conflicts:** the app is one `index.html`. Split work by view, rebase on `main` before the PR, and bump
  `const V` just before merging.
