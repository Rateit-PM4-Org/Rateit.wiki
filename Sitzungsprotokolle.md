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
- Pascal Küng
- Samuel Kreyenbühl

Abwesend:

## Agenda
### Retrospektive Sprint 1
- Was wurde erreicht?
- Was hat gut funktioniert?
- Was kann verbessert werden?
### Fragen Thematisch
- Wie gehen wir mit Übersetzungen/Sprachen um?
- Wie soll gereviewed werden?
- Sollen wir noch Story-Points für UserStories vergeben (dann kann man auch gut Sprint-Statistiken machen)
### Infrastruktur Infos (Achille)
- Hat das aufsetzen bei allen lokal funktioniert?
- Fertig aufgesetzt mit ArgoCD/persistente Datenbank/Backups abholen und halbwegs dokumentiert.
- Ich kann sonst kurz den Ablauf eines kleinen Merges zeigen.
- Ablauf grunds: neuer Branch aus stage -> implementieren -> pull-request zu stage -> review, mergen -> stage-umgebung überprüfen -> falls gut zu main
- möglichst kurzlebige Branches (was nicht schadet immer commiten), immer tests aber mitmergen
=> Bei Problemen komischen Dingen melden (es gibt Einschränkungen beim Mergen etc, kann ich oder Samuel überschreiben falls nötig)
### Fragen Technisch
- User Frontends minimalistisch ok bei Login/Usermgmt? Später Design von Rit Team übernehmen?
- Benutzerflow Frontend?
- Login state in Angular?
### Planning Sprint 2
- Was wird in diesem Sprint gemacht?

## Notizen

## Fragerunde


## Ziele
