# Administrator-Dokumentation

## Systemübersicht & Sicherheitshinweis

Midas ist eine interne Finanzverwaltungsanwendung zur Verwaltung von Gesellschafterstammdaten, Buchungen, Zinsberechnungen und jährlichen Abrechnungskonten.

> [!CAUTION]
> **Wichtiger Hinweis zur Sicherheitsarchitektur**
>
> **(Midas ist für den Betrieb in einem physisch isolierten/abgeschotteten System ("Air Gap") vorgesehen, da weder eine Benutzerauthentifizierung noch eine Verschlüsselung der Daten ("Data at Rest") implementiert ist.)**
>
> Jeder Client, der den HTTP-Port der Anwendung erreichen kann, besitzt uneingeschränkten Lese- und Schreibzugriff auf alle gespeicherten Finanz- und Gesellschafterdaten. Für den Produktivbetrieb müssen strikte Schutzmaßnahmen auf Netzwerkebene durchgesetzt werden (z. B. ausschließliche Bindung an `localhost`, VPN, Firewall-Beschränkungen oder eine vorgeschaltete Authentifizierung über einen Reverse Proxy).

---

## Technische Basis & Architektur

* **Laufzeitumgebung**: Java (OpenJDK empfohlen)
* **Anwendungs-Framework**: Spring Boot
* **UI-Engine**: Vaadin Flow (serverseitig gerendert mit modernen Web-Standards)
* **Eingebettete Datenbank**: SQLite
* **ORM & Persistenz**: Spring Data JPA / Hibernate Community SQLite Dialect
* **Datenbankmigration**: Liquibase (führt versionierte Changesets beim Anwendungsstart automatisch aus)
* **Paketierungsformate**:
  * `midas-vaadin.jar`: Standardmäßiges ausführbares Desktop-/Server-Paket inklusive Vaadin-Web-Oberfläche.
  * `midas-headless.jar`: Headless-Variante für API-gestützte Workflows ohne Vaadin-UI-Frontend.

---

## Installation & Bereitstellung

### Voraussetzungen

* **Java Runtime**: JRE oder JDK ab Version 21.
* **Betriebssystem**: Linux, macOS oder Windows.
* **Dateisystemberechtigungen**: Lese- und Schreibberechtigungen im Ausführungsverzeichnis, in dem die SQLite-Datenbankdatei (`midas.db`) und die Logdateien (`logs/`) abgelegt werden.

### Ausführung der Anwendung

Laden Sie das Release-JAR herunter und starten Sie es über den Standard-Java-Befehl:

```bash
java -jar midas-vaadin.jar
```

Standardverhalten:
* Die Anwendung bindet sich an Port **`8082`**.
* Die Weboberfläche ist erreichbar unter: `http://localhost:8082`
* Auf Desktop-Systemen mit aktiviertem Browser-Start öffnet sich beim Start automatisch der Standard-Webbrowser.
* Ist Port `8082` bereits durch eine laufende Midas-Instanz belegt, erkennt Midas dies und öffnet `http://localhost:8082` im Browser, anstatt mit einem Port-Fehler abzubrechen.

---

## Konfigurationsreferenz

Konfigurationseigenschaften können wie folgt definiert werden:
1. Über eine externe Datei `application.properties` im aktuellen Arbeitsverzeichnis.
2. Über Java-System-Properties (`-Dschlüssel=wert`).
3. Über Umgebungsvariablen (z. B. `SERVER_PORT=8082`).

### Zentrale Server- & Datenbankeinstellungen

| Eigenschaft                           | Standardwert                                     | Beschreibung                                                                  |
|:--------------------------------------|:-------------------------------------------------|:------------------------------------------------------------------------------|
| `server.port`                         | `8082`                                           | HTTP-Port, auf dem die Webanwendung lauscht.                                  |
| `spring.datasource.url`               | `jdbc:sqlite:midas.db`                           | JDBC-Verbindungszeichenfolge zur SQLite-Datenbankdatei.                       |
| `spring.datasource.driver-class-name` | `org.sqlite.JDBC`                                | Treiberklasse der SQLite-Datenbank.                                           |
| `spring.liquibase.change-log`         | `classpath:db/changelog/db.changelog-master.xml` | Pfad zum Master-Changelog für automatische Schemamigrationen.                 |
| `midas.db.sqlite.optimize.enabled`    | `true`                                           | Führt SQLite `PRAGMA optimize` beim Start und beim ordnungsgemäßen Beenden aus. |
| `logging.file.name`                   | `logs/midas-vaadin.log`                          | Zielpfad der Anwendungs-Logdatei.                                             |

### Midas Anwendungseinstellungen (`midas.*`)

#### Titel- & Theme-Konfiguration
* `midas.title.name` *(Standard: `Midas`)*: Globaler Anwendungsname, der in der Kopfleiste angezeigt wird.
* `midas.theme.default-theme` *(Standard: `""`)*: Standardmäßiges Farbschema (`"dark"` oder leer für helles Design).

#### Benutzeroberfläche & Sprache (`midas.ui.*` & `midas.i18n.*`)
* `midas.ui.currency-symbol` *(Standard: `€`)*: Währungssymbol für Tabellen, Summen und Dialoge.
* `midas.ui.hide-theme-toggle` *(Standard: `false`)*: Blendet bei `true` den Theme-Umschalter auf der Einstellungsseite aus.
* `midas.ui.hide-language-selector` *(Standard: `false`)*: Blendet bei `true` die Sprachauswahl auf der Einstellungsseite aus.
* `midas.ui.default-add-another-checkbox-state` *(Standard: `false`)*: Standardzustand des Kontrollkästchens "Weitere hinzufügen" im Buchungsdialog.
* `midas.i18n.default-locale` *(Standard: `en`)*: Standardsprache des Systems (`en` oder `de`).
* `midas.i18n.force-default-language` *(Standard: `false`)*: Verhindert bei `true`, dass Benutzer die Sprache über die Oberfläche ändern.

#### Geschäftslogik & Gesellschafterverwaltung (`midas.shareholder.*`)
* `midas.shareholder.delete-mode` *(Standard: `CASCADE`)*:
  * `CASCADE`: Das Löschen eines Gesellschafters entfernt kaskadierend alle zugeordneten Buchungen, Anfangssalden, Sperren und Abrechnungseinträge.
  * `RESTRICT`: Deaktiviert die Löschschaltfläche in der Benutzeroberfläche, wenn noch verknüpfte Datensätze existieren, und verlangt vorheriges manuelles Bereinigen.

#### Desktop-Lebenszyklus & Auto-Shutdown (`midas.desktop.*`)
* `midas.desktop.launch-browser` *(Standard: `true`)*: Öffnet beim Start automatisch den Standardbrowser mit der Anwendungs-URL.
* `midas.desktop.auto-shutdown-enabled` *(Standard: `true`)*: Aktiviert den automatischen Shutdown im Desktop-Betrieb. Sobald alle offenen Browser-Tabs/Sitzungen geschlossen werden, beendet sich die Anwendung nach Ablauf der Nachlaufzeit geordnet. Für dauerhaften Serverbetrieb auf `false` setzen.
* `midas.desktop.grace-period` *(Standard: `PT60S` / 60 Sekunden)*: Nachlaufzeit bis zum Beenden des Prozesses, nachdem die letzte Verbindung getrennt wurde.

#### Datenbereinigung (`midas.cleanup.*`)
* `midas.cleanup.enabled` *(Standard: `true`)*: Aktiviert geplante Bereinigungsaufgaben im Hintergrund.
* `midas.cleanup.cutoff` *(Standard: `P10Y` / 10 Jahre)*: Aufbewahrungszeitraum für historische Daten.
* `midas.cleanup.delay-between-cleanups` *(Standard: `PT1H` / 1 Stunde)*: Zeitspanne zwischen Ausführungen des Bereinigungstasks.
* `midas.cleanup.limit` *(Standard: `1000`)*: Maximale Datensatzanzahl pro Bereinigungsdurchlauf.

---

## Datenbankverwaltung & Migrationen

Midas speichert alle Daten in einer lokalen SQLite-Datei (`midas.db` standardmäßig) im Ausführungsverzeichnis.

### Schemamigrationen (Liquibase)
* Das Datenbankschema wird über versionierte Liquibase-Changelogs in `midas-persistence-sqlite` verwaltet.
* Changesets werden beim Anwendungsstart sequentiell und transaktionssicher abgearbeitet.
* Von Liquibase verwaltete Metadaten-Tabellen:
  * `DATABASECHANGELOG`
  * `DATABASECHANGELOGLOCK`
* Wesentliche Fachtabellen:
  * `midas_shareholders`: Gesellschafterstammdaten (`id`, `display_id`, `first_name`, `last_name`).
  * `midas_bookings`: Finanzbuchungen (`date`, `amount`, `comment`, `type`, `source`, `shareholder_id`).
  * `midas_opening_balances`: Anfangssalden je Gesellschafter und Jahr (`year`, `amount`, `source`).
  * `midas_interest_rates`: Hinterlegte Zinssätze je Gesellschafter und Jahr.
  * `midas_locked_years`: Gesperrte Geschäftsjahre je Gesellschafter.
  * `midas_account_statement_overrides`: Manuelle Positionen und Ausschlüsse im Abrechnungskonto.
  * `midas_account_statement_orders`: Benutzerdefinierte Zeilenreihenfolgen der Abrechnungskonten.
  * `midas_comment_templates`: Vordefinierte Buchungstext-Vorlagen mit Typzuordnung.
  * `midas_user_config`: Benutzerpräferenzen (Theme, Sprachauswahl).
  * `midas_backup_status`: Status und Zeitstempel der letzten erfolgreichen Sicherung.

> [!WARNING]
> Bestehende Liquibase-Migrationsskripte dürfen nicht nachträglich verändert werden. Direkte manuelle Schemaänderungen über externe SQLite-Werkzeuge können die Liquibase-Prüfsummen ungültig machen und den Anwendungsstart verhindern.

---

## Datensicherung, Wiederherstellung & Desaster Recovery

### Integrierte Sicherung (In-App Backup)
* Die Anwendung bietet eine integrierte Backup-Funktion über die Weboberfläche unter `<base-url>/backup` sowie über den internen Backup-Service.
* Beim Erstellen eines Backups wird ein Snapshot der SQLite-Datenbank erzeugt und als herunterladbare `.zip`-Datei bereitgestellt.
* Der Sicherungszeitpunkt wird in `midas_backup_status` protokolliert.

### Manuelle Sicherung auf Dateiebene
Da SQLite alle Daten in einer einzigen Datei (`midas.db`) speichert, können externe Sicherungsstrategien über Dateisystem-Snapshots oder Skripte realisiert werden:

```bash
# Kaltes Backup bei gestoppter Anwendung:
cp midas.db backups/midas_$(date +%Y%m%d_%H%M%S).db

# Live-Backup über das sqlite3-Kommandozeilenwerkzeug:
sqlite3 midas.db ".backup 'backups/midas_$(date +%Y%m%d_%H%M%S).db'"
```

### Wiederherstellung (Recovery)
Um eine Datensicherung wiederherzustellen:
1. Beenden Sie den Midas-Prozess.
2. Ersetzen Sie die aktive Datei `midas.db` durch die gewünschte Sicherungsdatei.
3. Starten Sie Midas neu. Liquibase prüft das Schema und setzt den Betrieb regulär fort.

---

## Protokollierung & Fehlerbehebung

### Speicherorte der Protokolle
* Die Ausgabe erfolgt standardmäßig sowohl auf der Konsole als auch in einer Logdatei.
* Der standardmäßige Pfad der Logdatei lautet `logs/midas-vaadin.log`.
* Historische Logdateien werden automatisch rotiert und komprimiert (z. B. `midas-vaadin.log.YYYY-MM-DD.0.gz`).

### Häufige Probleme & Lösungen

* **Port-Konflikt (`java.net.BindException: Address already in use`)**:
  * Ein anderer Dienst oder eine andere Midas-Instanz belegt Port `8082`.
  * Vergeben Sie einen abweichenden Port mit `--server.port=9090` oder beenden Sie den blockierenden Prozess.
* **Unerwartetes Beenden nach Schließen des Browsers**:
  * Dies ist das beabsichtigte Verhalten bei aktiver Einstellung `midas.desktop.auto-shutdown-enabled=true`.
  * Für den Dauerbetrieb als Server konfigurieren Sie `midas.desktop.auto-shutdown-enabled=false`.
* **Datenbanksperre (`org.sqlite.SQLiteException: [SQLITE_BUSY] database is locked`)**:
  * Stellen Sie sicher, dass nicht mehrere Prozesse parallel auf dieselbe Datei `midas.db` zugreifen.
