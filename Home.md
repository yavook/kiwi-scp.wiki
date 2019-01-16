# kiwi-config

## Was?

Dies ist `kiwi-config`, ein Servermanagement-Paradigma basierend auf [docker-compose](https://docs.docker.com/compose/), [GNU make](https://www.gnu.org/software/make/) und [git](https://git-scm.com/).

`kiwi-config` wurde ins Leben gerufen, um den Mail- und Begleitserver ["Kiwi"](https://kiwi.lenaisten.de) des [Lenaisten e.V.](https://www.lenaisten.de) zu administrieren.

## Die Idee

Erstellen und Pflegen von Services wurde ungemein vereinheitlicht durch die `docker`-Software. `docker-compose` hat bereits eine angenehme Syntax für Multi-Container-Umgebungen geschaffen. `kiwi-config` baut auf diese Ideen auf und realisiert ein schnelles Kommandozeilen-Frontend durch ein einziges zentrales `Makefile`.

Dieses Frontend übernimmt das Laden von globalen Einstellungen und die komfortable, leicht parallelisierbare Ausführung von Aktionsfolgen.

Letztendlich wird das System unterstützt durch `git` zur Synchronisierung, Sicherung und Änderungsverfolgung: Was einmal im `git` war, kommt kaum mehr abhanden. 

## kiwi-config

Eine Instanz von `kiwi-config` ist ein `git`-repository. Es enthält:

* das `Makefile` für den [kiwi-config-Befehlssatz](Befehlssatz)
* beliebig viele [Umgebungsdateien](Umgebungsdateien)
* beliebig viele [Projekte](Projekte)
* beliebige weitere Dateien

## Schnellstart

1. git-Repository der `kiwi-config`-Instanz auf den zu steuernden Server klonen oder aktualisieren.
2. `make` (oder `make update`) aufrufen und abwarten.
3. Zur Sicherheit die Logs aller Projekte sichten, dafür genügen wenige [kiwi-config Befehle](Befehlssatz).
4. Fertig!