når eg programmerer i python og lagar eit prosjekt, blir eg anbefalt å ha ei fil i mappen /docs med namnet "roadmap.md". Korleis vil innholdet i denne fila sjå ut?

---

Ja — `docs/roadmap.md` blir ofte brukt som ein enkel plan for kor prosjektet skal vidare. Han fungerer som ei blanding av:

- framtidsplan
- prioriteringsliste
- milepælar
- idébank
- teknisk retning

I Python-prosjekt er dette veldig vanleg, spesielt i open source eller større prosjekt.

Typisk struktur ser slik ut:

```md
# Roadmap

## Vision
Kort beskriving av kva prosjektet skal bli.

Eksempel:
Dette prosjektet skal bli eit enkelt CLI-verktøy for automatisk backup av filer til skytenester.

---

# Current Status

## v0.1.0
- [x] Grunnleggjande prosjektstruktur
- [x] Logging
- [x] Konfigurasjonsfil
- [ ] Unit tests
- [ ] Docker-støtte

---

# Next Milestone (v0.2.0)

## Features
- [ ] Automatisk backup-scheduling
- [ ] Støtte for Google Drive
- [ ] Støtte for Dropbox

## Improvements
- [ ] Betre feilmeldingar
- [ ] Refaktorering av filhandtering
- [ ] Meir dokumentasjon

---

# Future Ideas

## GUI
- Enkel desktop-app med Tkinter eller PyQt

## Cloud
- AWS S3-støtte
- Azure Blob Storage

## Security
- Kryptering av backup-filer
- API-token management

---

# Known Problems

- Backup er treg på store filer
- Manglar retry-system ved nettverksfeil

---

# Long-Term Goals

## v1.0
- Stabil API
- Full testdekning
- Publisering til PyPI
```

Vanlege ting som blir inkludert:

| Seksjon        | Forklaring                         |
| -------------- | ---------------------------------- |
| Vision         | Kva prosjektet skal bli            |
| Current Status | Kva som er ferdig                  |
| Milestones     | Neste større mål                   |
| Features       | Nye funksjonar                     |
| Technical Debt | Ting som må ryddast opp            |
| Known Issues   | Kjende problem                     |
| Future Ideas   | Idear ein kanskje vil lage seinare |
| Release Goals  | Plan for versjonar                 |

Mange brukar også GitHub-style checkboxes:

```md
- [x] Ferdig
- [ ] Ikkje ferdig
```

Det gjer roadmapen lett å lese både i VS Code og på GitHub.

I mindre hobbyprosjekt kan `roadmap.md` vere veldig kort:

```md
# Roadmap

## TODO
- [ ] Lage API
- [ ] Lage database
- [ ] Skrive tests
- [ ] Deploye app
```

Mens i større prosjekt kan roadmapen bli nesten som eit produktdokument.

Eit vanleg oppsett er:

```text
project/
│
├── docs/
│   ├── roadmap.md
│   ├── architecture.md
│   └── api.md
│
├── src/
├── tests/
└── README.md
```

Forskjellen mellom `README.md` og `roadmap.md` er ofte:

| README               | ROADMAP                 |
| -------------------- | ----------------------- |
| Kva prosjektet ER no | Kva prosjektet skal bli |
| Korleis bruke det    | Kva som kjem seinare    |
| Installasjon         | Planar og retning       |

For Python-prosjekt er dette spesielt nyttig når:

- du kjem tilbake til prosjektet etter månader
- fleire utviklarar samarbeider
- du vil halde oversikt over prioriteringar
- du jobbar iterativt med AI-assistentar eller agentsystem som les dokumentasjonen automatisk

Ein veldig moderne variant er å dele roadmap inn i:

- `now`
- `next`
- `later`

Eksempel:

```md
# Roadmap

## NOW
- API authentication
- Unit tests

## NEXT
- Web dashboard
- Docker support

## LATER
- Mobile app
- Plugin system
```

Det blir ofte meir vedlikehaldbart enn store versjonsplanar.
