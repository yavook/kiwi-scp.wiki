# Umgebungsdateien

Eine Umgebungsdatei ist ein `bash`-Skript im Namensformat "\<name\>.conf", das vor jedem Befehl automatisch ausgeführt wird. Sie wurden eingeführt, um per `export` Umgebungsvariablen zu setzen, die in allen Projekten verfügbar sind.

Aktuell **müssen** die Umgebungsdateien mindestens die Variablen `DOCKERNET` und `TARGETROOT` definieren.

* `DOCKERNET`: Name des docker-Netzwerks, in das die Projekte standardmäßig integriert werden
* `TARGETROOT`: Verzeichnis für persistente Daten der Container

Alle Variablen, die in Umgebungsdateien exportiert werden, sind in den docker-compose.yml verfügbar!

## Minimalbeispiel

```
export DOCKERNET=kiwinet
export TARGETROOT=/var/kiwi
```