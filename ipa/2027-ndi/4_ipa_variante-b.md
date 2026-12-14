# IPA - Variante B

## Grobbeschrieb

### Titel

Hitobito: Passkeys als zweiter Faktor

### Beschreibung

Für die Zwei-Faktor-Authentifizierung (2FA) unterstützt Hitobito aktuell nur Einmalkennwörter (TOTP) aus einer
Authenticator-App. Moderne Verfahren wie Passkeys (WebAuthn/FIDO2), welche z.B. mit Face ID, Touch ID, Windows Hello
oder einem Sicherheitsschlüssel funktionieren, werden nicht angeboten.
Mit dieser IPA wird ein Passkey als zusätzliche Methode für den zweiten Faktor eingeführt. Benutzer:innen können einen
Passkey registrieren und sich anschliessend nach der Eingabe des Passworts mit dem Passkey bestätigen, anstatt ein
TOTP-Einmalkennwort einzugeben.

## Detailbeschrieb

### Titel der Arbeit

Hitobito: Passkeys als zweiter Faktor

### Ausgangslage

Hitobito ist eine Open Source Webapplikation zum Verwalten von Mitgliedern, Events und vielem mehr. Die Ruby on Rails
Applikation wurde 2012 von Puzzle ITC initiiert und wird stets weiterentwickelt. Der komplette Source-Code steht auf
Github zur Verfügung: https://github.com/hitobito

Die Authentifizierung in Hitobito basiert auf Devise. Als zweiter Faktor wird heute ausschliesslich TOTP unterstützt.
Die 2FA ist so aufgebaut, dass weitere Faktoren ergänzt werden können: Die Basisklasse `Authenticatable::TwoFactor`
definiert die Schnittstelle eines Faktors, `Authenticatable::TwoFactors::Totp` implementiert TOTP. Auf der Person wird
im Attribut `two_factor_authentication` gespeichert, welcher Faktor aktiv ist. Benutzer:innen können 2FA freiwillig
aktivieren, für gewisse Rollen ist 2FA erzwungen. Berechtigte Personen können die 2FA einer anderen Person
zurücksetzen oder deaktivieren.

Passkeys basieren auf dem Standard WebAuthn (FIDO2). Dabei wird pro Benutzer:in und Webseite ein Schlüsselpaar erzeugt.
Der private Schlüssel verbleibt auf dem Gerät bzw. Sicherheitsschlüssel, der Server speichert nur den öffentlichen
Schlüssel. Bei der Anmeldung signiert das Gerät eine vom Server erzeugte Challenge, welche der Server verifiziert.

### Detaillierte Aufgabenstellung

Mit dieser IPA wird ein Passkey als zusätzliche Methode für den zweiten Faktor neben TOTP implementiert. Im Zentrum
steht der Hauptanwendungsfall: Eine Person registriert einen Passkey als zweiten Faktor und bestätigt bei der Anmeldung
nach Eingabe von E-Mail und Passwort ihre Identität mit dem Passkey.

Für die Umsetzung der Anforderungen sollen, wo sinnvoll, Umsetzungsvarianten erarbeitet, gegenübergestellt und die
gewählte Variante begründet werden. Dies gilt insbesondere für die Wahl der Library für die serverseitige
Verifizierung sowie für die Ablage der Passkeys im Datenmodell. Bei der Wahl der Library ist die Integration als eigener
Faktor mit dem Gem `webauthn` einer fertigen Devise-Erweiterung (z.B. `devise-webauthn`) gegenüberzustellen.

#### Anforderungen

Funktionale Anforderungen:

* **Aktivieren:** Eine Person ohne aktive 2FA kann an derselben Stelle wie heute TOTP neu auch einen Passkey als
  zweiten Faktor einrichten. Bei der Registrierung vergibt die Person dem Passkey eine Bezeichnung (z.B. "MacBook").
* **Anmelden:** Hat eine Person den Passkey als zweiten Faktor aktiviert, wird sie nach der Eingabe von E-Mail und
  Passwort aufgefordert, sich mit dem Passkey zu bestätigen. Nach erfolgreicher Verifizierung ist die Person
  angemeldet. Die Funktion "Angemeldet bleiben" funktioniert gleich wie bei TOTP.
* **Fehlgeschlagene Anmeldung:** Schlägt die Verifizierung fehl oder bricht die Person den Vorgang ab, wird eine
  Fehlermeldung angezeigt, welche zwischen fehlgeschlagener Verifizierung und Abbruch durch die Person unterscheidet,
  und die Person kann es erneut versuchen. Der bestehende Schutz vor
  Brute-Force-Angriffen (Sperrung nach zu vielen Fehlversuchen) gilt auch für Passkeys.
* **Erzwungene 2FA:** Ist für eine Person die 2FA durch eine ihrer Rollen erzwungen und sie hat noch keinen zweiten
  Faktor eingerichtet, kann sie bei der Anmeldung wählen, ob sie TOTP oder einen Passkey einrichten will.
* **Deaktivieren und Zurücksetzen:** Die bestehenden Funktionen zum Deaktivieren bzw. Zurücksetzen der 2FA
  funktionieren mit unveränderten Berechtigungen auch für Passkeys. Beim Deaktivieren werden die gespeicherten
  Passkeys der Person gelöscht.
* **Anzeige:** In der Ansicht "Sicherheit" einer Person ist ersichtlich, ob und mit welcher Methode (TOTP oder Passkey)
  die 2FA aktiviert ist, inkl. der Bezeichnung des registrierten Passkeys.
* **Unterstützte Authenticators:** Der Passkey wird im Passwortmanager des Browsers bzw. des Betriebssystems (z.B.
  Google Passwortmanager) gespeichert.

Fehlerbehandlung und Protokollierung:

* Fehlgeschlagene Verifizierungen (z.B. ungültige Signatur, abgelaufene Challenge, falscher Origin) werden mit dem
  Grund ins Log geschrieben, ohne sensible Daten (Schlüssel, Challenges) zu protokollieren.
* Unterstützt der Browser kein WebAuthn, wird ein entsprechender Hinweis angezeigt.

Nicht-funktionale Anforderungen:

* Die serverseitige Verifizierung erfolgt mit einer etablierten Library (z.B. Gem `webauthn`). Kryptografische
  Prüfungen werden nicht selbst implementiert.
* Die Challenges werden serverseitig erzeugt, sind nur einmal verwendbar und werden bei der Verifizierung geprüft.
  Origin und Relying Party ID werden geprüft.
* Der Passkey wird als weiterer Faktor in die bestehende Struktur (`Authenticatable::TwoFactor`) integriert.
* Die Registrierung schränkt die Art des Authenticators nicht auf im Browser bzw. Betriebssystem gespeicherte Passkeys
  ein, sodass nach der IPA Hardware-Sicherheitsschlüssel (FIDO2) ohne Anpassung des Datenmodells unterstützt werden
  können.
* Das Datenmodell erlaubt es, später mehrere Passkeys pro Person zu speichern, auch wenn im Rahmen der IPA nur ein
  Passkey pro Person registriert werden kann.
* Die Browser-Interaktion wird mit einem Stimulus Controller umgesetzt.
* Die Funktion ist in einem aktuellen Browser (Google Chrome oder Mozilla Firefox) sichergestellt und auf dem lokalen
  Entwicklersystem mit einem Passkey im Passwortmanager des Browsers bzw. des Betriebssystems manuell getestet. Die
  Testfälle und Resultate sind dokumentiert.
* Das Feature wird im Core implementiert und muss mit dem Generic Wagon zusammen funktionieren.
* Hinterlegte Texte sind mit I18n internationalisiert.
* Die Anforderungen sind mit automatisierten Tests abgedeckt.

#### Out of Scope - wird nicht oder erst nach der IPA umgesetzt

* Passwortlose Anmeldung mit Passkey (Passkey als Ersatz für das Passwort), inkl. Autofill (Conditional UI)
* Verwaltung mehrerer Passkeys pro Person (weitere hinzufügen, umbenennen, einzeln löschen)
* Direkter Wechsel zwischen TOTP und Passkey ohne vorheriges Deaktivieren der 2FA
* Sicherstellen der Funktion mit Hardware-Sicherheitsschlüsseln (FIDO2), wird nach der IPA umgesetzt
* Sicherstellen der Funktion in weiteren Browsern als dem gewählten
* Tests auf mobilen Geräten (z.B. Chrome for Android)
* Passkeys im Zusammenhang mit OAuth/OIDC (Hitobito als Identity Provider) und der API
* Betrieb mit dem Tenants-Wagon (Relying Party ID pro Subdomain)
* Anpassungen in anderen Wagons abgesehen von Generic
* Anpassung der Benutzer-Dokumentation (https://hitobito.readthedocs.io)

#### Lieferobjekte

* Source Code: Implementierung des Features im Core, bereitgestellt als Pull Request in einem privaten Github
  Repository. Der Code ist mit dem Generic Wagon lauffähig.
* Dokumentierte manuelle Testfälle inkl. Resultate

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
* HAML, Javascript, Hotwire (Stimulus)
* Active Record, PostgreSQL
* Devise, WebAuthn (z.B. Gem `webauthn`)
* Google Chrome oder Mozilla Firefox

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
* Grundlagen WebAuthn/Passkeys anlesen
* Optional: Kleiner Prototyp ausserhalb von Hitobito (z.B. minimale Rails-Applikation mit dem Gem `webauthn`), um
  Registrierung und Anmeldung mit einem Passkey kennenzulernen
* Analyse und Dokumentation der bestehenden Implementation der 2FA, insbesondere:
  * Ablauf der Anmeldung mit Devise inkl. zweitem Faktor (Session-Handling zwischen Passwort und zweitem Faktor)
  * Struktur der Faktoren (`Authenticatable::TwoFactor`, `Authenticatable::TwoFactors::Totp`) und Ablage auf der Person
  * Aktivieren der 2FA sowie Erzwingen der 2FA über Rollen
  * Zurücksetzen und Deaktivieren der 2FA inkl. Berechtigungen
  * Schutz vor Brute-Force-Angriffen

### Neue Lerninhalte

* Eigenständiges Projektmanagement während der IPA
* WebAuthn / FIDO2 und Public-Key-Kryptografie in der Authentifizierung
* Browser-APIs (Web Authentication API)
* Authentifizierung mit Devise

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
   Basis-Controller, Helpers, Abilities, `Authenticatable::TwoFactor`).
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

* **G14: Berücksichtigung sicherer Programmierpraktiken** (HKB G): Passt zum Security-Schwerpunkt der Arbeit
  (Challenge-Handling, Prüfung von Origin und Relying Party ID, kein Logging sensibler Daten, Tests für
  Sicherheitsfunktionen).

Zu beachten: Katalog-Kriterien können nur aus den Bereichen gewählt werden, welche bei der PA-Planung gewählt wurden.
