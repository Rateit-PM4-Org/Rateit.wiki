# Projekt-Struktur
- DB: MongoDB (lokal mit Docker)
- API: SpringBoot-API kommuniziert mit MongoDB und ist öffentlich verfügbar
- Frontend: AngularJS, Daten werden client-seitig von der API bezogen über REST-API

# Repo-Struktur
- infrastructure: Beinhaltet alle Infrastruktur/CI/CD relevanten files.
- api: Backend-API Spring-Boot.

# Github-Workflows
- docker-image-build-push: Buildet ein Docker image und pusht es zu ghcr.io-Repository. Ist wiederverwendbar in anderen Workflows.
- api-CI: Triggert alle CI-Workflows für die API. Aktuell: docker-image build/push

# Lokale Entwicklungsumgebung aufbauen

## Voraussetzungen
- Docker
- IDE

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