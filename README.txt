I Python-samanheng kjem forkortinga "src" ofte frå engelsk "source" (kjelde). Vanlege bruksmåtar:

    src/ — katalog som inneheld prosjektets kjeldekode.
    I import-stigar eller filnamn: src.module eller src/package — nytt som namespace for kjeldekode.
    I dokumentasjon eller README: src betyr typisk mappa med modul-/pakkekode.

Kort:       "src" betyr som regel "source" (kjelde / kjeldekode).

Kort sagt:  /src (source) inneheld stabil, produksjonsklar kjeldekode;

- Hovudformål
  - /src: Primærapplikasjonen eller biblioteket — produksjonskode som blir bygd, testa og deployert.

- Kvalitet og stabilitet
  - /src: Strukturerte modul- og pakkefiler, følgjer kodestandardar, inneheld testsett, CI-konfig, dokumentasjon og ofte requirements/pyproject-oppsett.

- Filar og mappeinnhald (typisk)
  - /src:
    - src/<pakke>/ (modularisert Python-pakke)
    - tests/ eller tests/ ved rodroot (men nokre prosjekt har tests nært src)
    - pyproject.toml / setup.cfg / requirements.txt (prosjektkonfig)
    - README.md, LICENSE, docs/

- Branching og livssyklus
  - /src: vedlikehaldast, code reviews, versjonshandtering etter semver, blir refaktorert inn i hovudgrenen.

- Når du bør flytte frå /poc til /src
  - Når eksperimentet er stabilt, har tests, klar API eller skal distribuerast — refaktorer og flytt koden inn i /src med proper pakkeoppsett.

Råd for struktur
- Hald /src og /poc klare og separate for å unngå forvirring.
- I /poc bruk README og korte kommentarar som forklarer hensikt og forventningar (skal dette bli produksjon eller kan det slettast?).
- I /src følg standard pakkeoppsett (pyproject.toml / setup.cfg) og inkluder tests og CI.
