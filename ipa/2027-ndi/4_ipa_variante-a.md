# IPA - Variante A

## Grobbeschrieb

### Titel

Hitobito: Feature Gates in der Applikation verwalten

### Beschreibung

In Hitobito werden Einstellungen und Feature Gates zentral in der Datei `config/settings.yml`
verwaltet. Jede Änderung erfordert ein neues Deployment, und bei einer Multi-Tenancy-Installation gelten die
Einstellungen für alle Tenants gleichermassen.
Mit dieser IPA wird ermöglicht, ausgewählte Feature Gates in der Datenbank zu übersteuern. Dafür wird ein neues
Web-Interface im Bereich "Einstellungen" erstellt, welches vorläufig nur dem Root-User ("Super-Admin") zugänglich ist.
Darin sieht der Root-User alle übersteuerbaren Feature Gates und kann pro Feature Gate festlegen, ob es aktiviert,
deaktiviert oder gemäss globaler Einstellung gesetzt ist (entspricht dem Wert in der `settings.yml`). Die Änderung ist
sofort und ohne Neustart der Applikation wirksam.

## Detailbeschrieb

### Titel der Arbeit

Hitobito: Feature Gates in der Applikation verwalten

### Ausgangslage

Hitobito ist eine Open Source Webapplikation zum Verwalten von Mitgliedern, Events und vielem mehr. Die Ruby on Rails
Applikation wurde 2012 von Puzzle ITC initiiert und wird stets weiterentwickelt. Der komplette Source-Code steht auf
Github zur Verfügung: https://github.com/hitobito

Die meisten Einstellungen von Hitobito werden über das Gem `config` (ehemals RailsConfig) in der Datei
`config/settings.yml` verwaltet. Wagons können eigene `settings.yml` Dateien ergänzen. Viele Funktionen können über
sogenannte Feature Gates aktiviert bzw. deaktiviert werden, z.B. über den Schlüssel
`custom_dashboard_page.enabled`. Die Einstellungen werden beim Start der Applikation geladen, eine Änderung erfordert
ein neues Deployment.

Ein wichtiger Anwendungsfall für das Übersteuern von Feature Gates ist der Betrieb von Hitobito als
Multi-Tenancy-Installation mit dem Tenants-Wagon. Dabei erhält jeder Tenant eine eigene Subdomain und ein eigenes
Datenbankschema, die Einstellungen aus der `settings.yml` gelten jedoch für alle Tenants gleichermassen. Werden Feature
Gates in der Datenbank übersteuert, können sie in Zukunft pro Tenant unterschiedlich gesetzt werden.

Ein zentraler Knackpunkt ist dabei, dass sich die Werte der Feature Gates während der Laufzeit der Applikation ändern
können. Feature Gates dürfen deshalb nicht auf Klassenebene, in Initializern oder in Routen ausgewertet werden, sondern
müssen zur Laufzeit (auf Instanzebene) ausgewertet werden. Trotzdem muss sichergestellt werden, dass nicht bei jeder 
Feature Gate Auswertung Datenbankabfragen gemacht werden.

### Detaillierte Aufgabenstellung

Mit dieser IPA wird die Möglichkeit geschaffen, ausgewählte Feature Gates über eine Ansicht in der Applikation zu
verwalten. Die übersteuerten Werte werden in der Datenbank gespeichert und haben Vorrang vor den Werten aus der
`settings.yml`.

Für die Umsetzung der Anforderungen sollen, wo sinnvoll, Umsetzungsvarianten erarbeitet, gegenübergestellt und die
gewählte Variante begründet werden. Dies gilt insbesondere für:

* das Datenmodell für die übersteuerten Feature Gates
* das Caching der übersteuerten Werte und deren Aktualisierung nach einer Änderung. Die in Frage kommenden
  Caching-Strategien werden beurteilt (Lebensdauer der Werte, Aktualisierung nach einer Änderung, Threadsafety,
  Verhalten mit mehreren Prozessen bzw. Pods). Dabei wird auch aufgezeigt, wie und wann die Delayed Job Worker,
  welche in OpenShift in einem separaten Pod laufen, mit der jeweiligen Strategie eine Änderung sehen würden.

#### Anforderungen

Funktionale Anforderungen:

* Ein Feature Gate ist übersteuerbar, wenn dafür ein Eintrag in der Datenbank existiert. Die Einträge werden per
  Seeding angelegt, welches beim Deployment automatisch ausgeführt wird. Das Seeding überschreibt bereits übersteuerte
  Werte nicht. Folgende Feature Gates werden im Rahmen der IPA per Seeding übersteuerbar gemacht:
  * `custom_dashboard_page`
  * `people.search_by_id`
  * `event.qualifications.comments`
* Im Bereich "Einstellungen" gibt es eine neue Ansicht "Feature Gates", welche alle übersteuerbaren Feature Gates
  auflistet. Pro Feature Gate wird angezeigt:
  * eine übersetzte Bezeichnung und eine übersetzte Kurzbeschreibung der Funktion, welche das Feature Gate steuert
  * der globale Wert aus der `settings.yml`
  * der aktuell wirksame Wert und ob dieser übersteuert ist
* In der Ansicht kann pro Feature Gate einer von drei Zuständen gewählt werden: "aktiviert", "deaktiviert" oder
  "Standard" (globaler Wert aus der `settings.yml` gilt). Ist "Standard" gewählt, wird in der Ansicht der Wert aus der
  `settings.yml` angezeigt (z.B. "Standard (aktiviert)"). Die Änderung wird ohne Neuladen der ganzen Seite gespeichert
  und die Anzeige aktualisiert.
* Ist ein Feature Gate übersteuert, wird bei jeder Abfrage über `FeatureGate` der Wert aus der Datenbank verwendet.
  Andernfalls gilt der Wert aus der `settings.yml`. Bestehende Aufrufe von `FeatureGate` müssen dazu nicht angepasst
  werden.
* Eine Änderung ist in der Webapplikation ohne Neustart wirksam, auch wenn diese mit mehreren Prozessen bzw. Pods
  betrieben wird.
* Die Ansicht und das Ändern von Feature Gates ist vorläufig ausschliesslich für den Root-User möglich. Für alle anderen
  Benutzer ist die Ansicht weder in der Navigation sichtbar noch aufrufbar.
* Alle Stellen im Core und im Generic Wagon, an welchen die oben genannten Feature Gates ausgewertet werden, sind
  analysiert und dokumentiert. Wo diese nicht zur Laufzeit ausgewertet werden (z.B. auf Klassenebene, in Initializern
  oder Routen), wird der Code so angepasst, dass die Auswertung zur Laufzeit erfolgt.

Fehlerbehandlung und Protokollierung:

* Änderungen an Feature Gates werden mit PaperTrail nachvollziehbar protokolliert (wer, wann, alter und neuer Wert).
* Enthält die Datenbank Einträge für Feature Gates, welche in der `settings.yml` nicht (mehr) existieren oder keinen
  Schlüssel `enabled` haben, werden diese ignoriert und es wird eine Warnung ins Log geschrieben.

Nicht-funktionale Anforderungen:

* Das Feature wird im Core implementiert und muss mit dem Generic Wagon zusammen funktionieren.
* Die übersteuerten Werte werden nicht bei jeder Abfrage eines Feature Gates einzeln aus der Datenbank gelesen.
  Es entstehen keine N+1 Queries.
* Ein weiteres Feature Gate wird ausschliesslich durch einen Seed-Eintrag und die zugehörigen Übersetzungen
  übersteuerbar, ohne weitere Code-Anpassungen. In der Entwicklerdokumentation von
  Hitobito ist beschrieben, wie ein Feature Gate per Seeding übersteuerbar gemacht wird und welche Feature Gates sich
  dafür nicht eignen (z.B. weil sie auf Klassenebene oder in Initializern ausgewertet werden). Dies wird nicht
  technisch verhindert.
* Die Einschränkung auf den Root-User ist an einer zentralen Stelle (Ability) umgesetzt. Controller und Views prüfen
  die Berechtigung ausschliesslich über diese Ability und nicht direkt auf den Root-User, sodass ein späteres
  Berechtigungskonzept nur die Ability anpassen muss.
* Die Ansicht wird mit Hotwire (Turbo und/oder Stimulus) umgesetzt und verwendet die bestehenden Layout-, Tabellen-
  und Formular-Komponenten (Helpers) von Hitobito.
* Hinterlegte Texte sind mit I18n internationalisiert.
* Die Anforderungen sind mit automatisierten Tests abgedeckt.

#### Out of Scope - wird nicht oder erst nach der IPA umgesetzt

* Berechtigungskonzept für die Verwaltung der Feature Gates (Zugriff für andere Benutzer als den Root-User)
* Hinzufügen und Entfernen übersteuerbarer Feature Gates über die Oberfläche
* Anzeige der letzten Änderung (wer, wann) in der Ansicht
* Anpassungen und Tests für den Betrieb mit dem Tenants-Wagon
* Übersteuern von Einstellungen, welche nicht über `FeatureGate` abgefragt werden (direkter Zugriff via `Settings.…`)
* Übersteuerbarmachen weiterer Feature Gates als den oben genannten
* Wirksamkeit von Änderungen in Background-Jobs (Integration in Delayed Job). 
* Abhängigkeiten zwischen Feature Gates (z.B. ein untergeordnetes Feature Gate nur aktivierbar, wenn das übergeordnete
  aktiviert ist)
* Anpassungen in anderen Wagons abgesehen von Generic
* Anpassung der Benutzer-Dokumentation (https://hitobito.readthedocs.io)

#### Lieferobjekte

* Source Code: Implementierung des Features im Core, bereitgestellt als Pull Request in einem privaten Github
  Repository. Der Code ist mit dem Generic Wagon lauffähig.
* Ergänzte Entwicklerdokumentation im Hitobito Repository (`doc/developer`)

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
* Active Record, PostgreSQL, Seed-Fu
* CanCanCan (Abilities), PaperTrail
* Gem `config` (Settings)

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

Code der während dieser IPA entsteht soll auf ein privates Github Repo gepushed werden. Die VFs haben dabei stets Lese-Rechte

### Vorkenntnisse

Nevio arbeitet bereits seit einigen Monaten an Features von Hitobito. Ausserdem hat Nevio bereits seit dem 2. Lehrjahr Erfahrung auch in anderen Ruby on Rails Projekten gesammelt.

### Vorarbeiten

* Vorbereitung Dokumentvorlage
* Probe-IPA: Abgelaufene Rollen im Verlauf bearbeiten
* Analyse und Dokumentation der bestehenden Implementation, insbesondere:
  * Laden der Settings: Wann und wie wird die `settings.yml` (inkl. Wagon-Settings) geladen und wie lange bleiben die
    Werte im Speicher gültig?
  * Funktionsweise von `FeatureGate`: Wie wird ein Feature Gate ausgewertet und welche Lebensdauer haben die dabei
    verwendeten Objekte (Klasse, Instanz pro Aufruf)?
  * Laufzeitumgebung: Ausführung von Web-Requests und Background-Jobs (Delayed Job, `BaseJob`) in mehreren Threads,
    Prozessen und separaten Pods (OpenShift) sowie die Konfiguration des Rails-Caches in Entwicklung, Test und
    Produktion
* Einarbeitung in mögliche Caching-Strategien und deren Funktionsweise, insbesondere:
  * Rails-Cache mit Redis (bzw. Memcached)
  * Klassenvariablen (z.B. wie in `FeatureGate` bereits verwendet)
  * `ActiveSupport::CurrentAttributes`

### Neue Lerninhalte

* Eigenständiges Projektmanagement während der IPA
* Konfigurationsmanagement einer Rails Applikation
* Caching und Threadsafety in einer Webapplikation mit mehreren Prozessen

### Arbeiten in den letzten 6 Monaten

* Umsetzung diverser Features und Bugfixes für Hitobito (Ruby on Rails)
* Probe-IPA: Abgelaufene Rollen im Verlauf bearbeiten

### Bemerkungen

Offene Fragen:

* Erster Besuch der Prüfungsexperten: online oder vor Ort? Ein Wunsch für einen Besuch vor Ort muss hier vermerkt
  werden.

---

# Anhang: Vorschläge Beurteilungskriterien (Entwurf, nicht Teil der Eingabe)

Die eigenen Kriterien "Versionsverwaltung mit Git (Source Code)" und "Wartbarkeit des Codes" überschneiden sich mit dem
Katalog-Kriterium G11 "Konforme Implementierung und Versionierung":

| G11 | Eigenes Kriterium heute |
|---|---|
| 3. Einhaltung von Coderichtlinien überprüft | Wartbarkeit des Codes, Punkt 1: Firmeninterne Style Guidelines |
| 4. Änderungen übersichtlich im Softwareverwaltungssystem, firmeninterne Richtlinien beachtet | Versionsverwaltung mit Git, Punkte 1-3: Commit-Messages, Commit-Inhalte, Firmenguidelines |

G11 bleibt der Massstab für "konform umgesetzt und eingecheckt". Die eigenen Kriterien bewerten, was G11 nicht abdeckt.

## Vorschlag 1: Wartbarkeit und Erweiterbarkeit des Codes

Ersetzt "Wartbarkeit des Codes".

### Definition (Leitfrage)

Ist der Code so strukturiert, dass er nach der IPA ohne Umbau ins Basissystem integriert und von anderen Entwicklern
erweitert werden kann?

### Gütestufe 3

1. Die Verantwortlichkeiten sind sinnvoll auf die Schichten der Applikation verteilt (Model, Domain, Controller, View).
   Views und Templates enthalten keine Geschäftslogik.
2. Bestehende Konzepte und Erweiterungspunkte von Hitobito werden wiederverwendet statt nachgebaut (z.B.
   Basis-Controller, Helpers, Abilities, `FeatureGate`).
3. Klassen und Methoden haben eine klar abgegrenzte Aufgabe und sprechende Namen. Die Komplexität ist gering und es gibt
   keine duplizierte Logik.
4. Nicht offensichtliche Entscheide sind im Code oder in der Entwicklerdokumentation begründet.

### Gütestufe 2

Drei Punkte sind erfüllt.

### Gütestufe 1

Zwei Punkte sind erfüllt.

### Gütestufe 0

Weniger als zwei Punkte sind erfüllt.

Abgrenzung zu G11: Style Guidelines bzw. Rubocop sind in G11 (Punkt 3) enthalten. Bewertet werden Entwurf und
Struktur des Codes.

## Vorschlag 2: Pull Request und Commit-Historie

Ersetzt "Versionsverwaltung mit Git (Source Code)".

### Definition (Leitfrage)

Ist die Umsetzung so übergeben, dass ein Reviewer sie ohne Rückfragen nachvollziehen, prüfen und übernehmen kann?

### Gütestufe 3

1. Die Beschreibung des Pull Requests erläutert Ziel, Lösungsansatz, Testvorgehen sowie offene Punkte bzw. bekannte
   Einschränkungen.
2. Die Commit-Historie bildet die Umsetzung in logischen, in sich abgeschlossenen Schritten ab. Der finale Pull
   Request enthält keine Zwischen-Commits (z.B. "WIP", "fix typo").
3. Die Änderungen beschränken sich auf den Auftrag und enthalten keine fachfremden Anpassungen (z.B. unnötige
   Formatierungen, auskommentierter Code).
4. Die automatisierten Prüfungen des Projekts (Tests, Rubocop) laufen im Pull Request erfolgreich durch.

### Gütestufe 2

Drei Punkte sind erfüllt.

### Gütestufe 1

Zwei Punkte sind erfüllt.

### Gütestufe 0

Weniger als zwei Punkte sind erfüllt.

Abgrenzung zu G11: Commit-Messages und firmeninterne Richtlinien sind in G11 (Punkt 4) enthalten. Bewertet wird die
Reviewbarkeit des Pull Requests.

## Alternative: Kriterium durch Katalog-Kriterium ersetzen

Statt Vorschlag 2 wird "Versionsverwaltung mit Git (Source Code)" gestrichen und durch ein Katalog-Kriterium ersetzt.
Damit wird zusätzlich ein weiterer Handlungskompetenzbereich abgedeckt (Ausführungsbestimmungen Z-1.2):

* **C03: Datenmodell implementieren** (HKB C): Die Feature-Gate-Übersteuerungen werden in einer neuen
  Tabelle inkl. Migration, Model, Validierungen und Seeding umgesetzt.

Zu beachten: Katalog-Kriterien können nur aus den Bereichen gewählt werden, welche bei der PA-Planung gewählt wurden.
