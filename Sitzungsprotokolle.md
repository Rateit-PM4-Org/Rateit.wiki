# Template Sitzungsprotokoll - 
Datum:

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Pascal Küng
- Samuel Kreyenbühl

Abwesend:

## Agenda

## Notizen

## Fragerunde

## Ziele

---

# Sitzungsprotokoll - Sprint 1
Datum: 06.03.2025  
Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Pascal Küng
- Samuel Kreyenbühl

Abwesend:

## Notizen

- Team einigt sich, dass ein Produkteintrag ein "Rit" heisst

Input Achille:
- Vorstellung Infrastruktur
- Lokale Entwicklung ist bereits möglich, Pipeline wird etwa Ende Iteration bereitstehen
- NoTech: Projektskizze entspricht dem Software Guidebook, Pascal erstellt ein PDF und gibt es auf Moodle ab


Input Pascal:
- Social Aspekt (User Folgen mit Feed der Aktivitäten) wäre ein unique selling point und gut für unser Story-Telling -> sollen wir das einplanen (auch nach der Abgabe)?


## Projekt-Scope 
- Bewertungssystem
- Produkterfassung (inkl. QR-Scanning)
- Filter- und Suchfunktionen
- User Login, Accounterstellung

### Geplante Weiterentwicklungen
- Social Aspekte: User folgen, Produkte teilen


## NoTech-Produkt: 
- Form: Landing/Store Page 
- Lead: Pascal & Fabio


## Todos bis 13.03.2025
- Samuel: User Stories ableiten (in Form von Issues)
- Pascal: Projektskizze erstellen und abgeben
- Fabio: User Stories ableiten (in Form von Issues)
- Micha: User Stories ableiten (in Form von Issues)
- Michèle: User Stories ableiten (in Form von Issues)
- Achille & Nicolas: Weiter an den Infrastruktur

# Sitzungsprotokoll - Sprint 1
Datum: 13.03.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Pascal Küng
- Samuel Kreyenbühl

Abwesend:

## Agenda
- Projektskizze Stand + Abgabe (hier noch grober Zeitplan besprechen)
- User Stories Stand + Besprechung
- Infrastruktur Stand
- Was muss für nächste Woche noch gemacht werden?

## Notizen
### Projektskizze Stand + Abgabe (hier noch grober Zeitplan besprechen)
- Projektskizze ist soweit erledigt. Ressourcen (Skills)**** und Zeitplanung wurden ergänzt.

### User Stories Stand + Besprechung
- Initiale User Stories wurden erfasst und haben den Tag "MVP", nachträglich hinzugefügte User Stories sind daran erkennbar, dass diese keinen "MVP" Tag haben. Issues können die Prioritäten "prio-high", "prio-medium" oder "prio-low" haben.
- User Stories im Team besprochen und priorisiert.
- Neue User Story "Suchen eines Rits mittels Barcode" aus der User Story "Erfassen eines Rits" abgeleitet.
- Verantwortlichkeit für User Stories eingeteilt

### Infrastruktur
- Push von Code nur über Pull Requests möglich.
- Um zu mergen, muss man die aktuellste Version vom Staging haben und es müssen alle Tests erfolgreich durchlaufen.


## Fragerunde
- Input Michèle: Abwesend in der ersten Woche von Sprint 2 (Datum noch hinzufügen)
- Input Fabio: Abwesend in der ersten Woche von Sprint 2 (Datum noch hinzufügen)


## Todos bis 20.03.2025
- Alle Teammitglieder*innen testen die lokale Entwicklungsumgebung. Anleitung: [Lokale Entwicklungsumgebung aufbauen](https://github.com/Rateit-PM4-Org/Rateit/wiki/Infrastruktur#lokale-entwicklungsumgebung-aufbauen).

## Ziele für Sprint 2
Achille, Nicolas, Fabio: 
- [Profil erstellen und anmelden #65](https://github.com/Rateit-PM4-Org/Rateit/issues/65)

Micha, Michèle, Pascal, Samuel: 
- [Erfassen eines Rit #48](https://github.com/Rateit-PM4-Org/Rateit/issues/48)
- [Bewerten eines Rit #52](https://github.com/Rateit-PM4-Org/Rateit/issues/52)


---
# Sitzungsprotokoll - Retrospektive Sprint 1/Planning Sprint 2
Datum: 20.03.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Samuel Kreyenbühl

Abwesend:
- Pascal Küng

## Agenda
### Retrospektive Sprint 1

Was wurde erreicht?
- Infrastruktur aufgebaut
- Dokumentationen gut aufgebaut

Was hat gut funktioniert?
- Effiziente Feature und Aufteilungs Entscheidung
- Flexible Termine, wurden gut eingehalten

Was kann verbessert werden?
- Sitzungsleitung anders zuweisen
- Jeder Inputs für Meetings liefern (aktuell begrenzt wegen Iterationsinhalt)(Agenda)

### Fragen Thematisch

Wie gehen wir mit Übersetzungen/Sprachen um?
- Analyse durch Micha
- Standardsprache: Englisch

Wie soll gereviewed werden?
- 4-Augen Prinzip

Sollen wir noch Story-Points für UserStories vergeben (dann kann man auch gut Sprint-Statistiken machen)
- Lassen wir aktuell weg
### Infrastruktur Infos (Achille)

Hat das aufsetzen bei allen lokal funktioniert?
- 2 noch nicht sicher, rest ok

Fertig aufgesetzt mit ArgoCD/persistente Datenbank/Backups abholen und halbwegs dokumentiert.

Ich kann sonst kurz den Ablauf eines kleinen Merges zeigen.

Ablauf grundsätzlich: neuer Branch aus stage -> implementieren -> pull-request zu stage -> review, mergen -> stage-umgebung überprüfen -> falls gut von stage zu main

möglichst kurzlebige Branches (was nicht schadet immer commiten), immer tests aber mitmergen

=> Bei Problemen/komischen Dingen melden (es gibt Einschränkungen beim Mergen etc, kann Achille oder Samuel überschreiben falls nötig)
### Fragen Technisch

User Frontends minimalistisch ok bei Login/Usermgmt? Später Design von Rit Team übernehmen?
- Ziel: 1.Woche Rit Team Fokus auf Frontend, User Team Fokus auf Backend (API/DB). 2.Woche Wechsel

Benutzerflow Frontend?
- Subpages

Login state in Angular?
- Authguard locks, redirect
- State kann an Subkomponenten weitergegeben werden

Component Library?
- Ionic?
- Mobile-First
### Planning Sprint 2
Was wird in diesem Sprint gemacht?

- Bereits entschiedene 3 User Storys:

Achille, Nicolas, Fabio: 
- [Profil erstellen und anmelden #65](https://github.com/Rateit-PM4-Org/Rateit/issues/65)

Micha, Michèle, Pascal, Samuel: 
- [Erfassen eines Rit #48](https://github.com/Rateit-PM4-Org/Rateit/issues/48)
- [Bewerten eines Rit #52](https://github.com/Rateit-PM4-Org/Rateit/issues/52)

## Notizen
Sitzungsleitung nächstes Meeting: Samuel
## Fragerunde


## Ziele
- User Story Implementation begonnen
- C4 begonnen: Samuel, Fabio

---
# Sitzungsprotokoll - Weekly Sprint 2
Datum: 27.03.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Samuel Kreyenbühl
- Pascal Küng

Abwesend:


## Agenda
- Projektskizzenfeedback erhalten: wie siehts mit dem sprachlichen Produkt aus (Achille)?
- Stand C4 (Samuel, Fabio)
	- noch nicht begonnen, wäre gut wenn vorhanden bis 03.04.2025
- Reviewing und Integration: lieber kleinere Teile reviewen lassen und integrieren (Achille).
- Kurze Vorstellung Endpunkte/Service/Business in der API integrieren (Achille)
- Vorstellung Angular/Ionic Setup https://github.com/Rateit-PM4-Org/Rateit/pull/160 (Micha)
- Multi Language Support Angular https://github.com/Rateit-PM4-Org/Rateit/issues/136 (Micha)
- Stand Iteration 2: wie siehts aus, bei uns siehts nach etwas Verzug aus (Achille)?
- Wer macht das Review nächste Woche (Achille)?

## Notizen
- Projektreview:
	- User: Nicolas
	- Rit: Samuel

## Fragerunde
- Wann Abgabe Bewertungsraster?
- Wer merged PRs?
	- Grundsätzlich Ersteller, nicht Reviewer
- Bumps mergebar?
	- Ja, müssen einfach auch geprüft werden
- Multilanguage
	- am besten von Anfang an mit einbauen
- Stand Iteration 2?
	- Beide Teams etwas in Verzug

## Ziele
- C4 fertigstellen
- Bereit für Projektreview

----
# Sitzungsprotokoll - Retrospektive Sprint 2/Planning Sprint 3
Datum: 03.04.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Samuel Kreyenbühl

Abwesend:
- Pascal Küng

## Agenda
- Review 2
- Retrospektive Sprint 2 (Achille)
- DefinitionOfDone/DefinitionOnReady erstellen (Achille)
- State-Management Angular: kurze Demo + Architekturentscheid (Micha + Achille)
- Repriorisierung: SSO + Passwort-Reset, konnte nicht in dieser Iteration gemacht werden, zeitlich [#175](https://github.com/Rateit-PM4-Org/Rateit/issues/175) [#176](https://github.com/Rateit-PM4-Org/Rateit/issues/176) (Achille)
- Backlog refinement: fokus nochmals mehr auf die Demo setzen und uns klar werden, was das Ziel ist (Samuel)
- Achille möchte mehr backend machen, ne... weniger frontend :)
- C4 erklären und in Doku einbetten (Samuel, Fabio)
- Planning Sprint 3

## Notizen
### Retrospektive Sprint 2

Was wurde erreicht?
- login funktional fertig
- rit create backend & frontend komponenten fertig (ohne Bilder)
- rate-limiting
- reproducable builds

Was hat gut funktioniert?
- Teamwork
- Sitzungsleitung gewechselt
- Agenda vor Meetings befüllt

Was kann verbessert werden?
- nicht vollständige Features nicht zeigen/ausblenden (Micha)
	- Featureflags in Frontend
- Featurepriorisierung auf Demo ausrichten (Samuel)
- Kanban Board besser pflegen (Samuel)
- Experten für Frontend und Backend (Micha und Achille)

### Sonstiges
- Achille mehr ins Backend (mehr Knowledge)

## Fragerunde

## Ziele
- featureflag einbauen, ob in frontend zeigen
- DoD und DoR definieren (Fabio)

----
# Sitzungsprotokoll - Weekly Sprint 3
Datum: 10.04.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Samuel Kreyenbühl
- Pascal Küng

Abwesend:


## Agenda
- Landing-Page, wie gehts weiter? Hat Fabio/Pascal Zeit für Programmierung? (Achille)
	- Fabio/Pascal machen Landingpage (Ziel Ende April fertig)
- Architekturentscheide, müsste man überarbeiten (Achille)
	- Bilateral besprechen (Nicolas)
- DoD/DoR => ins SoftwareGuideBook, so ok? (Achille)
	- Kapitel "Verwendete Prinzipien"
- Planung Ende des Sprints, Tasks verteilen (Achille)
- Kommunikation über neue features (zb. create button erst nach login sichtbar) kommunizieren. Wie?
	- bei Bilateralem: in Teams, "technical discussions"

## Notizen
- Team sollte mehr in Pull-Requests schauen
	- Idee dahinter: grundsätzliche Übersicht verschaffen

## Fragerunde
- Software Guide Stand?

## Ziele
- Ende April Landing page done (Fabio/Pascal)
- Software Guidebook refactor (?)
- DoD/DoR einhalten

## Vorbereitung Reviews
- Pullrequests bereit am Montagabend (EoD)
- Merging in Stage Dienstagabend (EoD)
- Durchführung Review (Micha, Fabio)

----
# Sitzungsprotokoll - Retrospektive Sprint 3/Planning Sprint 4
Datum: 17.04.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Pascal Küng
- Samuel Kreyenbühl

Abwesend:

## Agenda

## Notizen
### Retrospektive Sprint 3

Was wurde erreicht?
- Featurepriorisierung auf Demo ausgerichtet
- Kanban Board besser gepflegt
- Experten für Frontend und Backend sind bestimmt (Micha und Achille)
	- nicht gelebt (gut ergeben)

Was hat gut funktioniert?
- Alle erreichbar, Kommunikation funktioniert

Was kann verbessert werden?
- Klare Review Deadlines setzen (Auslastung Achille zu hoch)
	- Tasks über 2 Wochen planen

### Sonstiges

## Fragerunde

## Ziele
- Landingpage bis nächstes Review

----
# Sitzungsprotokoll - Weekly Sprint 4
Datum: 24.04.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Pascal Küng
- Samuel Kreyenbühl

Abwesend:

## Agenda
- Wie siehts aus mit den Tasks. Hat jeder noch Arbeit? Gibts Blocker? (Achille)
	- Kleinere Blocker mit Barcode scanning (Nicolas)
- Vorgaben nächstes Review durchgehen und einplanen (gemäss Dozent-Teams) (Achille)
	- Review durchführen (Samuel)
	- Planung in Ticket [Review Iteration 4/5 #272](https://github.com/Rateit-PM4-Org/Rateit/issues/272) (Samuel)
- Was ist der Stand von rateit.tech? (Samuel)
	- Design bereit, Inhalt und Screenshots noch zu tun
- Wann Termin mit Sprachdozentin? (Samuel)
	- noch nicht gesetzt. Pascal ist mit Frau Schnatz in Kontakt.
- Stand design Entscheidungen? (Samuel)
	- steht soweit (Nicolas bleibt in Verantwortung, dies aktuell zu halten)

## Notizen
- Nächstes Meeting 1.5, 10:00
- Micha zieht um, weniger Verfügbarkeit diese Woche

## Fragerunde

## Ziele
- Landing page Inhalt (Pascal, Fabio)
- Issues von Iteration 4 abgeschlossen (Samuel, Michèle, Micha, Achille, Nicolas)

----
# Sitzungsprotokoll - Retrospektive Sprint 4/Planning Sprint 5
Datum: 1.5.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Pascal Küng
- Samuel Kreyenbühl

Abwesend:

## Agenda

- Iteration 4 Review (Achille)
- Stand Landingpage (Achille)
	- Text vorhanden, dem Team präsentiert (Pascal)
- kann sich jemand um einen schönen Datensatz an Rits und ratings kümmern? für testing und demo (Samuel)
	- ab nächster Woche umsetzen (Pascal)
- decision logs: haben wir security issues welche wir im MVP ignorieren? (Samuel)
	- nein
- aktuell ist das deployment auf k8s-cluster nicht möglich (Docker-Images können nicht gepullt werden, bei Support gemeldet). Bitte alle jeweils in das Issues #291 neue Merges erfassen, und was genau getestet werden muss, sobalds wieder live ist (Achille)
- Backlog Grooming/Festsetzung MVP was noch gemacht werden muss (Achille)
	- in Team besprochen
- Software-Guidebook: einplanen bei jemandem (Achille)
	- Änderungen sind mit "TODO" markiert
	- Issue erstellt
- Iteration 5 Planning (Achille)
	- in Team besprochen


## Notizen
### Retrospektive Sprint 4

Was wurde erreicht?
- Offene Tasks wurden umgesetzt
	- Löschen Rits und Ratings
	- Landingpage Text definiert
	- Backend Barcodes auf Rits hinzufügen

Was hat gut funktioniert?
- Deadlines gut gesetzt und eingehalten

Was kann verbessert werden?
- PR-Merge: Wir sollten Sqash-Merge verwenden, damit unsere Git-History übersichtlicher wird.
	- Featurebranches nur einmal in Stage mergebar

### Sonstiges
- Homepage ansprechender gestalten
	- Issue erstellt

## Fragerunde

## Ziele
- Decision Log: Password Reset notieren (Nicolas)
- Issues gemäss GitHub

---
# Sitzungsprotokoll - Weekly Sprint 5
Datum: 08.05.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Michèle Berger
- Nicolas Zillig
- Pascal Küng
- Samuel Kreyenbühl

Abwesend:
- Micha Mettler

## Agenda
- Sprach-Produkt Stand
	- Inhaltlich komplett
	- Graphiken noch zu erledigen (Fabio, Pascal)
	- Meet the Team Kapitel noch zu befüllen (Fabio, Pascal)
- Wie siehts aus mit den Tasks. Hat jeder noch Arbeit? Gibts Blocker? (Achille)
	- Arbeit zugewiesen, siehe Kanban Board (Samuel, Micha, Michèle, Nicolas)

## Notizen
- Abgaben klären (Samuel bei Retro)
- Stage läuft wieder

## Fragerunde
- Wie sieht die Demo aus?
	- Fabio und Pascal bereiten vor
	- Plan: alle stehen vorne

## Ziele
- Barcode für Retro abgeschlossen
- Homebildschirm Userflow verbessert
- Tagvorschläge implementiert

---
# Sitzungsprotokoll - Retrospektive Sprint 5/Planning Sprint 6
Datum: 15.05.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Nicolas Zillig
- Pascal Küng
- Samuel Kreyenbühl

Abwesend:
- Michèle Berger

## Agenda
- Kurzer Überblick Landing-Page/Präsentation (Pascal, Fabio)
- Unbedingt testen und Bugs reporten (Achille)
	- Jeder im Team nutzt App und reportet Bugs
- Planung Iteration 6 und danach (Achille)
	- Issues zugewiesen (Team, Zuweisung in Kanban Board)

## Notizen
### Retrospektive Sprint 5

Was wurde erreicht?
- Barcodescanning fertig
- Filter/Suchfunktionen fertig
- "Feature-ready" für Demo

Was hat gut funktioniert?
- Barcode Update/Create Rit gut strukturiert

Was kann verbessert werden?
- soweit gut

### Sonstiges

## Fragerunde

## Ziele
- Teammitglied Titel definieren (Pascal, Fabio)
- Fotos zur Verfügung stellen (Team)
- Applikation testen, Bugs erfassen (Team)

---
# Sitzungsprotokoll - Weekly Sprint 6
Datum: 22.05.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Micha Mettler
- Michèle Berger
- Nicolas Zillig
- Samuel Kreyenbühl

Abwesend:
- Pascal Küng

## Agenda
- Was ist bei NoTech noch offen? (Achille)
	- Abschlusspräsi in Arbeit (Pascal)
	- Landingpage in Arbeit (Fabio)
- Wie sollen wir mit Meetings weiterfahren? (Achille)
	- 29.5 Meeting durchführen, danach schauen
- Was wollen wir alles noch aufräumen? (Achille)
	- Refactorings (Micha)
- Micha: JavaDoc Ja/Nein (https://github.com/Rateit-PM4-Org/Rateit/issues/342) => in Decision Logs festhalten
	- Klassen dokumentieren (Micha)
	- public Methoden dokumentieren, ausser Getter (Micha)

## Notizen

## Fragerunde

## Ziele
- Abschlusspräsi fertig bis 25.5 (Pascal)
- Landingpage fertig bis 29.5 (Fabio)

---
# Sitzungsprotokoll - Retrospektive Sprint 6/Planning Sprint 7
Datum: 29.05.2025

Teilnehmer*innen:
- Achille Hünenberger
- Fabio Huber
- Michèle Berger
- Nicolas Zillig
- Pascal Küng
- Samuel Kreyenbühl

Abwesend:
- Micha Mettler

## Agenda

## Notizen
- Präsentation inhaltlich fertig

## Fragerunde

## Ziele
- Präsentierende haben ihre Folien bis 20.6 angepasst (Achille, Samuel, Pascal, Michèle, Nicolas)

