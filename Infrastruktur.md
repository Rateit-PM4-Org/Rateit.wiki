# Projekt-Struktur
- DB: MongoDB (lokal mit Docker)
- API: SpringBoot-API kommuniziert mit MongoDB und ist öffentlich verfügbar
- Frontend: AngularJS, Daten werden client-seitig von der API bezogen über REST-API

# Repo-Struktur
- infrastructure: Beinhaltet alle Infrastruktur/CI/CD relevanten files.
- api: Backend-API Spring-Boot.
- frontend: Angular project to show api calls

# Github-Workflows
- module-docker-image-build-push: Buildet ein Docker image und pusht es zu ghcr.io-Repository. Ist wiederverwendbar in anderen Workflows.
- module-angular-test: Testet eine Angular Applikation. Aktuell Jasmin + SonarScanner (mit Report am Schluss).
- module-java-test: Testet eine Gradle-Applikation: mit SonarCloud + JaCoCo Coverage + Testresultate am Schluss.

Alle folgenden Jobs werden nur bei Änderungen in den entsprechenden Folders ausgeführt (ansonsten wird auf die vorherige Ausführung verwiesen).
- api-CD: Triggert alle CD-Workflows für die API. Aktuell: docker-image build/push (einmal für push stage/main).
- frontend-CD: Triggert alle CD-Workflows für die API. Aktuell: docker-image build/push (einmal für push stage/main).
- api-CI: Triggert CI-Workflows für API. Aktuell java-test auf api-Folder.
- frontend-CI: Triggert CI-Workflows fürs Frontend. Aktuell java-test auf api-Folder.

Main/Stage sind geschützt und können erst mit einem Pull-Request geändert werden (bei denen die CI-Automatisierungen laufen). Beim Merge werden dann die neuen Docker-Images erstellt.

# Lokale Entwicklungsumgebung aufbauen

## Voraussetzungen
- Docker
- IDE
- Node.js (Überprüfen der Installation mit Command: node -v)
- Angular (Überprüfen der Installation mit Command: ng version)


## Setup
_Git-Repo vollständig clonen_
### Docker-Setup: Externe Komponenten
_In infrastructure/docker das docker-compose-dev.yaml ausführen mit Docker._  
Das Compose-File richtet alle benötigten nicht selbst-entwickelten Komponenten ein:
- MongoDB: verfügbar unter localhost:27017, Zugangsdaten root/test
- MongoExpress (Webclient für MongoDB): verfügbar unter localhost:8081
### API einrichten
_Den api-Ordner mit einer IDE öffnen (Empfehlung: IntelliJ)_  
Die API lässt sich mit folgendem Gradle-Task im Dev-Modus starten: bootRunDev.
Die API ist anschliessend unter localhost:8000 verfügbar.
### Angular installieren
- Folgenden Command ausführen: npm install -g @angular/cli
- Überprüfen der Installation mit Command: ng version
### Frontend einrichten
_Den frontend-Ordner mit einer IDE öffnen (Empfehlung: WebStorm)_
Das Frontend lässt sich mit folgendem Command starten: ng serve.
Das Frontend ist anschliessend unter localhost:4200 verfügbar.