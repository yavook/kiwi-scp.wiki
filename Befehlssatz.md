# kiwi-config Befehlssatz
Alle hier genannten Befehle sind Multithreading-kompatibel. Statt `make xyz` kann also immer `make -j2 xyz` o.ä. aufgerufen werden, um mehrere (in diesem Fall 2) Aktionen parallel auszuführen.

## Für *alle* [Projekte](Projekte)

Schema: `make [befehl]`

* `make` oder `make up`: Startet alle Projekte. Ignoriert verfügbare Updates. Siehe auch [hier](https://docs.docker.com/compose/reference/up/).
* `make down`: Stoppt alle Projekte und löscht flüchtige Daten. Siehe auch [hier](https://docs.docker.com/compose/reference/down/).
* `make update`: Sucht und installiert alle verfügbaren Updates. Aktualisiert anschließend alle betroffenen Container.

## Für *ein* gesamtes Projekt

Schema: `make <projekt>-<befehl>`

* Beispiel: `make meinprojekt-up` – Startet das Projekt "meinprojekt".
* Verfügbar mit Befehlen `up`, `down` und `update` wie oben.

Zusätzliche Befehle:
* `logs`: Zeigt alle Logs im Projekt an, durch [less](https://www.gnu.org/software/less/) scrollbar.
* `logf`: Zeigt die letzten 10 Zeilen jedes Logs im Projekt an. Hängt live neue Logeinträge an.
* `enable`, `disable`: Aktiviert oder deaktiviert das Projekt. Projekte müssen aktiviert sein, um andere Befehle zu verarbeiten.
* `pull`, `build`: Benötigt von `update`, siehe auch [hier](https://docs.docker.com/compose/reference/pull/) und [hier](https://docs.docker.com/compose/reference/build/). Im Betrieb gibt es keinen Grund, diese beiden zu benutzen.

## Für *einzelne* Container

Schema: `make <projekt>-<befehl> x=<container>`

* Beispiel: `make meinprojekt-up x=www` – Startet den Container "www" im Projekt "meinprojekt".
* Verfügbar mit Befehlen `up`, `down`, `update`, `logs`, `logf`, `pull` und `build` wie oben.

Zusätzliche Befehle:
* `sh`: Eine Shell im Container ausführen (Standard: `bash`).
    * Andere Shell ausführen: `make <projekt>-sh x=<container> s=<shell>` – Führt die Shell "shell" im Container "container" im Projekt "projekt" aus.


## Beliebige [docker-compose-Kommandos](https://docs.docker.com/compose/reference/)

* Schema: `make <projekt>-cmd x="<kommando>"`
* Beispiel: `make meinprojekt-cmd x="restart www"` – Startet den Container "www" im Projekt "meinprojekt" neu.