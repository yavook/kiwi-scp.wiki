# Projekte

Ein Projekt ist eine Gruppierung von beliebig vielen [Docker-Containern](https://www.docker.com/resources/what-container). Jedes Projekt besteht mindestens aus einem Verzeichnis im Namensformat "\<name\>.docker", vorzugsweise mit alphanumerischem Namen, im Hauptverzeichnis des Repositorys.

Innerhalb dieses Ordners ist eine Datei mit dem Namen `docker-compose.yml` anzulegen, die mit der installierten Version von `compose` kompatibel ist.

Es darf ein Unterordner mit dem reservierten Namen `conf` angelegt werden, der lokale Konfigurationsdateien für die einzelnen Container beinhaltet.

## Beispielprojekt

Hier wird ein Beispielprojekt "meinprojekt" vorgestellt, das bloß einen Container "testsql" hat.

### Verzeichnisstruktur

* kiwi-config
    * Makefile
    * (...)
    * meinprojekt.docker
        * conf
            * testsql
                * helloworld.txt
        * docker-compose.yml

### Inhalt von "helloworld.txt" (beliebig)

```
Hallo, Welt!
```

### Inhalt von "docker-compose.yml"

```
version: '2'

networks:
  default:
    external:
      name: $DOCKERNET

services:
  testsql:
    image: mariadb:latest
    volumes:
     - "$CONFDIR/testsql:/testconf:ro"
     - "$TARGETDIR/testsql/mysql:/var/lib/mysql"
```

`TARGETROOT` und `DOCKERNET` sind wie in den [Umgebungsdateien](Umgebungsdateien) angegeben.  
`TARGETDIR` ist das persistente Verzeichnis für dieses Projekt.  
`CONFDIR` ist das Zielverzeichnis für Konfigurationsdateien.

## Beispielprojekt testen

1. In Ordner "kiwi-config" wechseln
2. `make meinprojekt`
3. Wenn alles geklappt hat, sollte die Datei "/testconf/helloworld.txt" im Container "testsql" also unseren Inhalt haben. Um das zu überprüfen, funktionieren mehrere Sachen:
    * interaktive Shell: `make meinprojekt-sh x=testsql`, dann `cat /testconf/helloworld.txt`, beenden mit Strg+D oder `exit`.
    * Via [docker-compose exec](https://docs.docker.com/compose/reference/exec/): `make meinprojekt-cmd x="exec testsql cat /testconf/helloworld.txt"`
    * nicht-interaktive Shell: `make test-sh x=testsql s="cat /testconf/helloworld.txt"`

## Achtung

Um undefiniertes Verhalten zu vermeiden, sollte jeder Dateiname unter "conf/" unter **allen** Projekten eindeutig sein!

Alle Konfigurationsdateien einer `kiwi-config`-Instanz werden im Ordner für persistente Daten gespeichert. Wird z.B. das beschriebene Beispielprojekt dupliziert, so würden beide Versionen der Datei "conf/testsql/helloworld.txt" am selben Ort abgelegt.