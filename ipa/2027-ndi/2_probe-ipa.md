# Probe IPA

## Grobbeschrieb

### Titel

Hitobito: Abgelaufene Rollen im Verlauf bearbeiten

### Beschreibung

In Hitobito können abgelaufene Rollen einer Person heute nicht mehr bearbeitet werden, da sie auf dem Personenprofil nicht
mehr ersichtlich sind. Mit dieser Probe-IPA sollen Rollen (aktive, zukünftige und abgelaufene) neu auch über die Ansicht
"Verlauf" einer Person bearbeitet werden können, z.B. um das Enddatum einer abgelaufenen Rolle wieder in die Zukunft zu verschieben.

## Detailbeschrieb

### Titel der Arbeit

Hitobito: Abgelaufene Rollen im Verlauf bearbeiten

### Ausgangslage

Hitobito ist eine Open Source Webapplikation zum Verwalten von Mitgliedern, Events und vielem mehr. Die Ruby on Rails Applikation
wurde 2012 von Puzzle ITC initiiert und wird stets weiterentwickelt. Der komplette Source-Code steht auf Github zur Verfügung:
https://github.com/hitobito

Die Mitgliedschaft einer Person in einer Gruppe wird über Rollen abgebildet. Rollen können ein Start- und ein Enddatum haben.
Auf dem Personenprofil werden nur aktive und zukünftige Rollen angezeigt und können dort bearbeitet bzw. beendet oder gelöscht werden.
Abgelaufene Rollen sind nur noch in der Ansicht "Verlauf" ersichtlich und können nicht mehr bearbeitet werden.

Als Administrator gibt es Usecases, bei welchen man eine abgelaufene Rolle eines Mitglieds noch bearbeiten möchte, z.B. weil die
Rolle nun doch noch/wieder aktiv ist und das Enddatum in die Zukunft verschoben werden soll, oder weil eine Bezeichnung geändert
werden soll.

### Detaillierte Aufgabenstellung

Mit dieser Probe-IPA soll es möglich werden, Rollen einer Person über die Ansicht "Verlauf" zu bearbeiten. Im Zentrum steht
der Hauptanwendungsfall: Ein Administrator verlängert eine abgelaufene Rolle einer Person, die keine aktiven Rollen mehr hat.

Die bestehende Implementation soll analysiert und dokumentiert werden. Für die Umsetzung der Anforderungen sollen, wo sinnvoll,
Umsetzungsvarianten erarbeitet, gegenüber gestellt und die gewählte Variante begründet werden.

#### Anforderungen

- In der Ansicht "Verlauf" einer Person können Rollen direkt bearbeitet werden:
  - **Aktuelle und zukünftige Rollen** können bearbeitet und beendet bzw. gelöscht werden, gleich wie auf dem Personenprofil.
  - **Abgelaufene Rollen** können bearbeitet werden. Dafür wird dieselbe Bearbeitungsmaske wie auf dem Personenprofil verwendet.
  - **Rollen in archivierten Gruppen** können nicht bearbeitet werden.
  - Aktionen werden nur angezeigt und sind nur möglich, wenn der Benutzer die entsprechende Berechtigung auf die Rolle hat.
  - Der bestehende "Austritt"-Link bleibt unverändert.
- Der Verlauf ist auch für Personen erreichbar, die keine aktiven Rollen mehr haben.
- Nach dem Bearbeiten, Beenden oder Löschen einer Rolle aus dem Verlauf gelangt der Benutzer wieder zurück auf den Verlauf.
  Ist das nicht möglich, z.B. weil die Person nicht mehr in der Gruppe ist, gelangt er auf das Personenprofil.
- Sämtliche Änderungen an Rollen, ob aktiv oder abgelaufen, sind korrekt im Log der Person ersichtlich.
- Beim Bearbeiten einer abgelaufenen Rolle gilt das bestehende Verhalten, auch beim Wechsel des Rollentyps oder der Gruppe.
- Die Anforderungen sind mit automatisierten Tests abgedeckt.

#### Out of Scope - wird nicht oder erst nach der Probe IPA umgesetzt

* Endgültiges Löschen (Entfernen des Datensatzes) von abgelaufenen Rollen und Rollen in archivierten Gruppen
* Anpassungen in den Wagons
* Überarbeitung Archivieren und Löschen von Gruppen
* Anpassung des Verhaltens beim Wechsel des Rollentyps oder der Gruppe einer abgelaufenen Rolle
* Anpassung der Benutzer-Dokumentation (https://hitobito.readthedocs.io)

### Individuelle Beurteilungskriterien

13. G04: Überprüfung der technischen Machbarkeit
14. G10: Einrichtung der Entwicklungs- und Laufzeitumgebung
15. Versionsverwaltung mit Git (Source Code)
16. Wartbarkeit des Codes
17. Automatisierte Tests mit rspec
18. Bewertung von Aussagen
19. G01: Dokumentation fachlicher und technischer Anforderungen
20. G08: Erarbeitung von Umsetzungsvarianten
21. G11: Konforme Implementierung und Versionierung
22. G16: Fehlerbehandlung und Protokollierung

### Mittel und Methoden

Technologie und Plattform:

* Ruby, Ruby on Rails
* HAML, Javascript, Hotwire
* Active Record, PostgreSQL
* CanCanCan (Abilities), PaperTrail

Entwicklungsumgebung:

* Intellij
* Git, Github
* Rake
* Rubocop

Textverarbeitung und Diagramme:

* Latex
* draw.io

Projektmethode:

* [Scrum IPA](https://github.com/puzzle-bbt/docs/blob/master/ipa/scrum-ipa.md)

Konventionen:

Es gilt die Rubocop Konfiguration des Projektes. Was nicht durch die Rubocop Konfiguration abgedeckt ist, soll gemäss Ruby Style Guide (https://github.com/rubocop-hq/ruby-style-guide) und der Rails Style Guide (https://github.com/rubocop-hq/rails-style-guide) gehandhabt werden.
* Git Commit Messages: https://docs.puzzle.ch/qm-guide/latest/source-code-management/index.html#_konvention_commit_message (eine Kopie im IPA Dokument ablegen da nicht öffentlich)

Code der während dieser Probe IPA entsteht soll auf ein privates Github Repo gepushed werden. Die VFs haben dabei stets Lese-Rechte

### Vorkenntnisse

Nevio arbeitet bereits seit einigen Monaten an Features von Hitobito. Ausserdem hat Nevio bereits seit dem 2. Lehrjahr Erfahrung auch in anderen Ruby on Rails Projekten gesammelt.

### Vorarbeiten

* Vorbereitung Dokumentvorlage
* Lebenszyklus von Rollen und Berechtigungen (Abilities) verstehen (siehe Vorbereitung Probe-IPA)

### Neue Lerninhalte

* Berechtigungskonzept (Abilities) von Hitobito

### Arbeiten in den letzten 6 Monaten

* Umsetzung diverser Features für Hitobito (Ruby on Rails)

### Bemerkungen
