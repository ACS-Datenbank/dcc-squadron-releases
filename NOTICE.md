# Hinweise zu Drittquellen

Der Quellcode von Squadron Commander steht unter der MIT-Lizenz (siehe `LICENSE`).
Die MIT-Lizenz gilt **nur für den Code**. Die folgenden Daten stammen aus fremden Quellen,
gehören ihren jeweiligen Urhebern und sind von der MIT-Lizenz nicht erfasst.

## Stationstabellen der Flugzeuge

`packages/campaign/src/pylon-stations.ts` ist aus dem
[dcs-lua-datamine](https://github.com/Quaggles/dcs-lua-datamine) von **Quaggles** erzeugt
(Skript `scripts/pylons/gen-pylons.py`). Der Datamine ist eine Aufbereitung der Lua-Daten
von **DCS World**; die zugrunde liegenden Daten (Stationen, zulässige Waffen, CLSIDs) sind
Eigentum von **Eagle Dynamics SA**.

## Waffenbilder

Die Bilder der Waffen im Bewaffnungsschirm (Frontansichten aus dem Missionseditor,
`MissionEditor/data/images/Loadout/Weapon` sowie die Ordner der Module) werden **nicht** mit
der App ausgeliefert. `apps/core/src/main/api/campaign/weapon-pictures.ts` liest sie zur
Laufzeit aus der DCS-Installation des Spielers. Sie gehören **Eagle Dynamics SA** und den
jeweiligen Modulherstellern.

## Deckaufstellungen des Supercarriers

`packages/generate-miz/src/deck-layouts.ts` basiert auf
„DCS Supercarrier Dynamic Decks 1.0“ von **Adalla (Shockwave)**, aufbauend auf den
ursprünglichen Vorlagen von **Redkite**
(<https://forum.dcs.world/topic/326304-dcs-supercarrier-dynamic-deck-templates/>).
Die Aufstellungen wurden auf kompakte Zeilen reduziert; die Urheberschaft liegt bei den Autoren.

`packages/data/src/authored-sam-sites.generated.ts` (Startnetz, 21.11.2026) enthält Ort und Typ der
SAM-Stellungen aus **DCC Project Germany** von **Samuel_Blew**
(<https://github.com/Samuelblew/DCC-Project-Germany->, MIT-Lizenz, mit seiner Zustimmung). Die
Germany-Stellungen gehen dort auf die Vorlage „Sentry Germany 1985“ von **S3ATRY** zurück, die
Kaukasus-Stellungen auf die Vorlage „Caucasus 1988“.

`packages/generate-miz/src/ramp-crew.ts` und `scripts/dcc-ramp-crew.lua` (Bodencrew am Jet) folgen
in Aufbau und Platzierung `ramp-scene.ts` und `immersion.lua` aus demselben Projekt von
**Samuel_Blew** (MIT-Lizenz, mit seiner Zustimmung).

## Missionsskripte

Die erzeugten Missionen enthalten zwei fremde Lua-Skripte, unverändert bis auf einen Kopfkommentar:

- **Skynet IADS** 3.3.0 von **walder** (<https://github.com/walder/Skynet-IADS>),
  `packages/generate-miz/src/scripts/skynet-iads.lua`, unter der **Apache License 2.0**.
  Lizenztext: `licenses/Skynet-IADS-Apache-2.0.md`.
- **MIST – Mission Scripting Tools** 4.5.126 von **Speed, Grimes und lukrop**
  (<https://github.com/mrSkortch/MissionScriptingTools>),
  `packages/generate-miz/src/scripts/mist_4_5_126.lua`, unter der **GNU GPL Version 3**.
  Lizenztext: `licenses/MIST-GPL-3.0.md`. MIST wird als eigenständiges Skript in die Mission
  gelegt und bleibt unter der GPL; der Quelltext ist die Datei selbst.

## Fremdprogramme für den Funk (nicht enthalten)

Squadron Commander kann die Programme **DCS-SimpleRadio-Standalone (SRS)** von Ciribob
(GPL 3.0), **DCS-ATC** von Iceman1991 (GPL 3.0) und **LivingRadio** von FarkaskomaHU
(CC BY-NC 4.0) einrichten, einstellen und starten. Keines davon ist Teil dieses Projekts oder
seines Installers: SRS und DCS-ATC lädt die App auf Wunsch von den GitHub-Veröffentlichungen ihrer
Autoren und startet deren eigene Installer, LivingRadio installiert der Nutzer selbst. Einzelheiten
in `docs/funk-tools.md`.

## Kartenkacheln

Die Offline-Karten (`apps/frontend/public/maps/*.pmtiles`) sind mit den
[Protomaps Basemaps](https://github.com/protomaps/basemaps) erzeugt. Die Kartendaten stammen
von **© OpenStreetMap-Mitwirkende** und stehen unter der
[Open Database License (ODbL)](https://www.openstreetmap.org/copyright). Die Karte zeigt die
Quellenangabe in der Ecke.

Die Wassertiefe (`apps/frontend/public/maps/*/bathymetry.json`) stammt aus
[Natural Earth](https://www.naturalearthdata.com) (ne_10m_bathymetry, gemeinfrei), zugeschnitten mit
`apps/frontend/scripts/build-bathymetry.mjs`.

## Musik und Geräusche

Die Herkunft jeder Datei steht in `apps/frontend/src/assets/audio/README.md`:

- Musik: selbst erzeugt mit **ACE-Step v1** (Modell unter Apache 2.0, Ausgabe frei nutzbar).
- Umgebungsgeräusche: Mischungen aus Aufnahmen von **Freesound** unter **CC0 1.0**
  (keine Namensnennung nötig; die einzelnen Aufnahmen sind dort zur Nachverfolgung gelistet).
- Bediengeräusche: eigene Synthese.

## Marken

DCS World und Supercarrier sind Produkte von Eagle Dynamics SA. Squadron Commander ist ein
Fanprojekt und steht in keiner Verbindung zu Eagle Dynamics.

## Sprachausgabe des Tafel-Briefings

Der Installer enthält **Piper** 2023.11.14-2 von **Michael Hansen / rhasspy**
(<https://github.com/rhasspy/piper>, MIT-Lizenz) samt **espeak-ng** (<https://github.com/espeak-ng/espeak-ng>,
GNU GPL Version 3, Lizenztext wie in `licenses/MIST-GPL-3.0.md`) sowie die Stimme
**en_US-ryan-medium** aus `rhasspy/piper-voices`, trainiert auf dem Datensatz **RyanSpeech**
(<https://www.kaggle.com/datasets/roholazandie/ryanspeech>) unter der Lizenz
**CC BY-NC-SA 4.0** (<https://creativecommons.org/licenses/by-nc-sa/4.0/>). Die Stimmdatei wird
unverändert und nur nicht-kommerziell weitergegeben; sie fällt nicht unter die MIT-Lizenz des Codes.
Für den Funk der Trainingsmissionen (Friedensbetrieb, seit 26.11.2026) kommt die Stimme
**en_US-joe-medium** aus `rhasspy/piper-voices` dazu (Datensatz NabuCasa voice-datasets, Lizenz
**CC0**). Für den Fluglehrer im Schulungsraum (seit 26.11.2026) kommen **de_DE-thorsten-medium**
(Datensatz Thorsten-Voice, Lizenz **CC0**) und **es_ES-davefx-medium** (Datensatz davefx, Lizenz
**CC0**) dazu. Alles wird beim Bau des Installers geladen (`scripts/piper-fetch.ts`) und liegt nicht im Repo.
