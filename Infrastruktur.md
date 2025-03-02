# Projekt-Struktur
- DB: MongoDB (lokal mit Docker)
- API: SpringBoot-API kommuniziert mit MongoDB und ist öffentlich verfügbar
- Frontend: AngularJS, Daten werden client-seitig von der API bezogen über REST-API

# Repo-Struktur
- infrastructure: Beinhaltet alle Infrastruktur/CI/CD relevanten files.
- api: Backend-API Spring-Boot.

# Lokale Entwicklungsumgebung aufbauen

## Voraussetzungen
- Docker
- IDE

## Setup
**Git-Repo vollständig clonen.**
### Docker-Setup: Externe Komponenten
**In infrastructure/docker das docker-compose-dev.yaml ausführen mit Docker.**  
Das Compose-File richtet alle benötigten nicht selbst-entwickelten Komponenten ein:
- MongoDB: verfügbar unter localhost:27017, Zugangsdaten root/test
- MongoExpress (Webclient für MongoDB): verfügbar unter localhost:8081
### API einrichten
Den api-Ordner mit einer IDE öffnen (Empfehlung: IntelliJ).
Die API lässt sich mit folgendem Gradle-Task im Dev-Modus starten: bootRunDev
Die API ist anschliessend unter localhost:8000 verfügbar.