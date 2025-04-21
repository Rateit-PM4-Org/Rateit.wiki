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

# Kubernetes-Deployment
Das Deployment wird über Kubernetes-Resourcen sichergestellt aus dem Ordner infrastructure/kubernetes:
- base: Basis-Definition
- production: Anpassungen/Patches für die Production-Umgebung
- staging: Anpassungen/Patches für die Staging-Umgebung

Ziel ist die möglichst vollständige Definition in diesen Files damit das Deployment reproduzierbar ist.
Es ist z.B. also nicht möglich die DB manuell zu bearbeiten auf den Live-Umgebungen.
Ausnahme:
- Secrets müssen manuell verwaltet werden direkt im Cluster (da diese nicht im Git-Repo sein dürfen).

## Base
- api: Beinhaltet ein Deployment+Service+Ingress für die API
- backup_access: Stellt die Backups aus backup_pvc im Web mit Auth zur Verfügung
- backup_db_job: CronJob, um die DB zu backupen auf backup_pvc
- db: Beinhaltet ein StatefulSet+Service für die DB. Persistent über ein PVC.
- frontend: Beinhaltet ein Deployment+Service+Ingress für das Frontend
- kustomization: Führt alle Files zusammen und definiert ConfigMaps (Env-Variablen)

## Staging
- Patches: Images für API/Frontend auf Tag stage, URL-Anpassungen  
URL's:
- https://stage-api-rateit.pm4.init-lab.ch/
- https://stage-frontend-rateit.pm4.init-lab.ch/
- https://stage-backups-rateit.pm4.init-lab.ch/

## Production
- Patches: Images für API/Frontend auf Tag stage, URL-Anpassungen  
URL's:
- https://api-rateit.pm4.init-lab.ch/
- https://rateit.pm4.init-lab.ch/
- https://backups-rateit.pm4.init-lab.ch/

# ArgoCD
Im wesentlichen wird anhand zweier Projekte im ArgoCD der aktuelle Stand auf dem Main/Stage-Branch synchronisiert.  
Änderungen an den Umgebungen werden durch ArgoCD automatisch angewendet.  
Es werden jedoch keine Resourcen standardmässig gelöscht (dies kann man manuell übers Dashboard dann ausführen: https://argocd.pm4.init-lab.ch/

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

Die API lässt sich mit folgendem Gradle-Task im Dev-Modus starten: `bootRun`.  
Hier müssen noch zusätzlich die beiden Profiles dev und default ins environment eingeplegt werden: SPRING_PROFILES_ACTIVE=dev,default  
Die API ist anschliessend unter localhost:8000 verfügbar.

### Angular installieren
- Folgende Commands ausführen:
`npm install -g @angular/cli`
`npm install -g @ionic/cli`
- Überprüfen der Installation mit Command: `ng version`

### Frontend einrichten
_Den **frontend-Ordner** mit einer IDE öffnen (Empfehlung: WebStorm)_

Das Frontend lässt sich mit folgendem Command starten: `npm run start`.
Das Frontend ist anschliessend unter localhost:4200 verfügbar.

### Frontend testen

- normal testing (Browser UI) `npm run test`
- Headles (wie auf github actions/sonarqube) `npm run test:ci`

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