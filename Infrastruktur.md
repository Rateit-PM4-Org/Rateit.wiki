# Projekt-Struktur
- DB: MongoDB (lokal mit Docker)
- API: SpringBoot-API kommuniziert mit MongoDB und ist öffentlich verfügbar
- Frontend: AngularJS, Daten werden client-seitig von der API bezogen über REST-API

# Repo-Struktur
- infrastructure: Beinhaltet alle Infrastruktur/CI/CD relevanten files.
- api: Backend-API Spring-Boot.
- frontend: Angular project to show api calls

# Github-Workflows
Folgende Workflows können wiederverwendet werden:
- module-docker-image-build-push: Buildet ein Docker image und pusht es zu ghcr.io-Repository.
- module-angular-test: Testet eine Angular Applikation. Aktuell Jasmin + SonarScanner (mit Report am Schluss).
- module-java-test: Testet eine Gradle-Applikation: mit SonarCloud + JaCoCo Coverage + Testresultate am Schluss.

Die folgenden Jobs sind aktuell aktiv:
- api-CD: Triggert alle CD-Workflows für die API (auf Push main/stage). Aktuell: docker-image build/push (einmal für push stage/main).
- frontend-CD: Triggert alle CD-Workflows für die API (auf Push main/stage). Aktuell: docker-image build/push (einmal für push stage/main).
- api-CI: Triggert CI-Workflows für API (auf Push main/stage + Pull-Requests auf main/stage). Aktuell java-test auf api-Folder.
- frontend-CI: Triggert CI-Workflows fürs Frontend (auf Push main/stage + Pull-Requests auf main/stage). Aktuell angular-test auf frontend-Folder.

Main/Stage sind geschützt und können erst mit einem Pull-Request geändert werden (bei denen die CI-Automatisierungen fehlerfrei laufen müssen). Beim Merge werden dann die neuen Docker-Images erstellt.

# Lokale Entwicklungsumgebung aufbauen

## Voraussetzungen
- Docker
- IDE
- Node.js (Überprüfen der Installation mit Command: `node -v`)
- Angular (Überprüfen der Installation mit Command: `ng version`)


## Setup

_Git-Repo vollständig clonen_

### Docker-Setup: Externe Komponenten
In **infrastructure/docker** das **docker-compose-dev.yaml** ausführen mit Docker (`docker compose -f docker-compose-dev.yaml up`)

Das Compose-File richtet alle benötigten nicht selbst-entwickelten Komponenten ein:
- MongoDB: verfügbar unter localhost:27017, Zugangsdaten root/test
- MongoExpress (Webclient für MongoDB): verfügbar unter localhost:8081

### API einrichten
_Den **api-Ordner** mit einer IDE öffnen (Empfehlung: IntelliJ)_  

Die API lässt sich mit folgendem Gradle-Task im Dev-Modus starten: `bootRunDev`.
Die API ist anschliessend unter localhost:8000 verfügbar.

### Angular installieren
- Folgenden Command ausführen: `npm install -g @angular/cli`
- Überprüfen der Installation mit Command: `ng version`

### Frontend einrichten
_Den **frontend-Ordner** mit einer IDE öffnen (Empfehlung: WebStorm)_

Das Frontend lässt sich mit folgendem Command starten: `ng serve`.
Das Frontend ist anschliessend unter localhost:4200 verfügbar.

## DB-Dump lokal aufsetzen
### Dump abholen
Unter folgenden URL's sind die Dumps verfügbar (werden jeweils alle 30min. erstellt und nach 7 Tagen gelöscht):
- https://stage-backups-rateit.pm4.init-lab.ch/db/
- https://backups-rateit.pm4.init-lab.ch/db/

Die URL's sind passwortgeschützt: falls es vergessen wurde bei Achille melden.
Dump kann direkt im Browser heruntergeladen werden und dann im Ordner infrastructure/docker/dumps platziert werden.
### Dump mit Docker auf DB spielen
ACHTUNG: Die DB muss am laufen sein im Docker.
Mittels folgendem CMD kann das Dump erneut reingespielt werden, in infrastructure/docker ausführen (ACHTUNG es werden alle Daten gelöscht und überschrieben): `docker compose -f .\docker-compose-dev.yaml up mongo-import-dump`