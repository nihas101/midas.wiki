# Benutzerdokumentation

## Hauptseite (Main Page)

Die Hauptseite dient als zentraler Hub der Anwendung. Sie ist erreichbar unter:

`<base-url>/` oder `<base-url>/main`

Um die Seite zu öffnen, wählen Sie **Hauptansicht** in der Seitennavigation oder rufen Sie das Stammverzeichnis der Anwendung auf.

![Hauptansicht](https://github.com/nihas101/midas/blob/main/documentation/main/de/main.png?raw=true)

Auf der Seite befinden sich Hub-Karten, die direkten Zugriff und eine Kurzbeschreibung für alle wesentlichen Bereiche bieten:

* **Gesellschafter verwalten**: Verwaltung der Stammdaten von Gesellschaftern.
* **Buchungen verwalten**: Erfassung und Bearbeitung von Finanzbuchungen und Zusammenfassungen.
* **Abrechnungskonto**: Ansicht, Anpassung, Sortierung und Export jährlicher Abrechnungskonten.
* **Zinsrechnung**: Monatliche und jährliche Zinsberechnung auf Basis der Salden.
* **Export**: Sammel- und Einzelexporte für Gesellschafter über verschiedene Ansichten im PDF- und Excel-Format.
* **Backup**: Erstellung und Download von Datensicherungen.

Ein Klick auf eine der Karten führt direkt zur entsprechenden Seite.

---

## Gesellschafter (Shareholders)

Die Gesellschafter-Seite bietet eine Übersicht aller in der Anwendung verwalteten Gesellschafter. Sie ist erreichbar unter:

`<base-url>/shareholders`

Um die Seite zu öffnen, wählen Sie den Eintrag **Gesellschafter** in der Navigation.

![Shareholders](https://github.com/nihas101/midas/blob/main/documentation/shareholders/de/shareholder.png?raw=true)

Die Seite enthält eine Tabelle mit den aktuellen Gesellschaftern.

### Neue Gesellschafter anlegen

Ein neuer Gesellschafter kann durch Klick auf die Schaltfläche **Gesellschafter hinzufügen** angelegt werden. Daraufhin werden Eingabefelder angezeigt für:

* Eine optionale ID, die in PDF- und XLSX-Exporten angezeigt wird
* Den Vornamen des Gesellschafters
* Den Nachnamen des Gesellschafters

![Shareholders - Adding a new shareholder](https://github.com/nihas101/midas/blob/main/documentation/shareholders/de/shareholder_add.png?raw=true)

Nach Eingabe der Daten klicken Sie auf **Speichern**, um den Gesellschafter anzulegen. Über **Abbrechen** verwerfen Sie die eingegebenen Daten.

### Bestehende Gesellschafter bearbeiten und löschen

Jede Gesellschafterzeile enthält Aktionsschaltflächen, mit denen der jeweilige Gesellschafter bearbeitet oder gelöscht werden kann.

Ein Klick auf **Bearbeiten** macht ID, Vorname und Nachname editierbar. Klicken Sie auf **Speichern**, um die Änderungen zu sichern, oder auf **Abbrechen**, um die Änderungen zu verwerfen und die bisherigen Werte wiederherzustellen.

Ein Klick auf **Löschen** öffnet einen Bestätigungsdialog mit der Frage, ob der Gesellschafter einschließlich aller zugehörigen Daten gelöscht werden soll. Klicken Sie im Dialog auf **Löschen**, um den Vorgang zu bestätigen. Ein Klick auf **Abbrechen** schließt den Dialog, ohne den Gesellschafter zu löschen.

![Shareholders - Deleting a shareholder](https://github.com/nihas101/midas/blob/main/documentation/shareholders/de/shareholder_delete.png?raw=true)

### Löschen im Restrict-Modus

Die Schaltfläche zum Löschen kann abhängig vom konfigurierten Löschmodus deaktiviert sein. Wenn der Löschmodus auf `RESTRICT` gesetzt ist, kann ein Gesellschafter nicht gelöscht werden, solange ihm noch Buchungen oder andere Daten zugeordnet sind. In diesem Fall müssen zuerst die zugehörigen Daten gelöscht werden, bevor der Gesellschafter entfernt werden kann. Dies dient dem Schutz vor versehentlichem Datenverlust.

Standardmäßig ist der Modus auf `CASCADE` eingestellt, wodurch der Gesellschafter zusammen mit allen verknüpften Daten gelöscht wird.

---

## Buchungen (Bookings)

Die Buchungsseite dient der Verwaltung aller Buchungen eines ausgewählten Gesellschafters und Jahres, der Erfassung von Anfangssalden sowie der Pflege wiederverwendbarer Buchungstext-Vorlagen. Sie ist erreichbar unter:

`<base-url>/bookings`

Um die Seite zu öffnen, wählen Sie **Buchungen** in der Navigation.

![Bookings](https://github.com/nihas101/midas/blob/main/documentation/bookings/de/bookings.png?raw=true)

Die Seite ist in zwei Reiter unterteilt:
1. **Buchungen**: Zeigt die Buchungstabelle, den Anfangssaldo und die Aktionsleiste für den ausgewählten Gesellschafter und das gewählte Jahr.
2. **Textvorlagen**: Verwaltung wiederverwendbarer Vorlagen, die beim Hinzufügen oder Bearbeiten von Buchungen vorgeschlagen werden.

### Gesellschafter und Jahr auswählen

Bevor Buchungen angezeigt oder bearbeitet werden können, wählen Sie:
* Einen **Gesellschafter** (suchbar nach Name oder ID)
* Ein **Jahr**

Nutzen Sie dazu die Auswahlelemente in der Kopfzeile der Seite. Nach der Auswahl werden die URL-Abfrageparameter (`?shareholder=<id>&year=<year>`) automatisch aktualisiert, sodass die Auswahl beim Seitenwechsel oder Neuladen erhalten bleibt.

![Bookings - Selected Shareholder](https://github.com/nihas101/midas/blob/main/documentation/bookings/de/bookings_selection.png?raw=true)

### Anfangssaldo

Das Eingabefeld **Anfangssaldo** ermöglicht das Festlegen des Startbetrags für das gewählte Jahr. Die Eingabe eines gültigen Betrags speichert diesen sofort als benutzerdefinierten Anfangssaldo. Ein ungültiger oder nicht-numerischer Betrag markiert das Feld optisch als fehlerhaft und wird nicht gespeichert.

![Opening Balance Field](https://github.com/nihas101/midas/blob/main/documentation/bookings/de/bookings_selection_opening_balance.png?raw=true)

### Anfangssaldo des Folgejahres automatisch aktualisieren

Das Kontrollkästchen **Anfangssaldo dieses Gesellschafters für das nächste Jahr automatisch aktualisieren** steuert, ob der errechnete Endsaldo des gewählten Jahres automatisch als Anfangssaldo in das Folgejahr übernommen wird.

* Wenn aktiviert, aktualisiert oder erstellt jede Neuberechnung des Saldos im aktuellen Jahr automatisch den systemgenerierten Anfangssaldo des nächsten Jahres (und nur für das nächste Jahr, nicht die darauffolgenden Jahre).
* Wurde für das Folgejahr bereits manuell ein Anfangssaldo eingegeben, erscheint beim Aktivieren ein Warndialog mit der Bitte um Bestätigung, bevor der bestehende Wert überschrieben wird.
* Ist das Folgejahr gesperrt, ist dieses Kontrollkästchen deaktiviert.

![Update Opening Balance Automatically](https://github.com/nihas101/midas/blob/main/documentation/bookings/de/bookings_selection_opening_balance_warning.png?raw=true)

### Buchung hinzufügen

Klicken Sie in der Kopfleiste auf die Schaltfläche **Buchung hinzufügen**, um das Dialogfenster zum Anlegen einer Buchung zu öffnen.

![Bookings - Add Booking](https://github.com/nihas101/midas/blob/main/documentation/bookings/de/bookings_add.png?raw=true)

Der Dialog enthält folgende Felder:
* **Gesellschafter**: Auswahl des Gesellschafters für die Buchung.
* **Datum**: Datum der Buchung. Ist das ausgewählte Jahr für diesen Gesellschafter gesperrt, verhindert die Validierung das Speichern.
* **Typ**: Buchungstyp (z. B. *Entnahmen*, *Steuern Vorjahre*, *Steuergutschrift*, *Zinsen*, *Vergütung*).
* **Kommentar**: Freitext oder Auswahl aus hinterlegten Textvorlagen.
* **Betrag**: Buchungsbetrag. Der Betrag darf nicht null sein und muss dem Format der eingestellten Währung entsprechen.
* **Weitere hinzufügen**: Bei Aktivierung bleibt der Dialog nach dem Speichern geöffnet und setzt die Felder für eine zügige Folgebuchung zurück, während Gesellschafter und Datum erhalten bleiben.

Klicken Sie auf **Speichern**, um die Buchung anzulegen, oder auf **Abbrechen**, um den Vorgang zu verwerfen. Existiert bereits eine identische Buchung (mit übereinstimmendem Gesellschafter, Typ, Datum und Kommentar), wird ein Warnhinweis für Doppelbuchungen angezeigt, um versehentliche Doppeleingaben zu vermeiden.

![Bookings - Doublebook Warning](https://github.com/nihas101/midas/blob/main/documentation/bookings/de/bookings_doublebook.png?raw=true)

### Buchungen bearbeiten und löschen

Jede Zeile in der Buchungstabelle enthält Aktionsschaltflächen:
* **Bearbeiten**: Öffnet das Dialogfenster zum Bearbeiten der Buchungsdetails. Hinweis: Handelt es sich um eine automatisch generierte Zinsbuchung, führt der Klick direkt zur Seite Zinsrechnung, um den Wert dort anzupassen.
* **Löschen**: Öffnet einen Bestätigungsdialog mit Angabe von Typ, Datum und Betrag. Nach Bestätigung wird die Buchung gelöscht und alle Summen sowie Salden werden neu berechnet.

### Übersicht der Buchungstabelle

Die Buchungstabelle listet alle Buchungen des Jahres auf und umfasst:
* **Buchungsnummer (ID)**: Fortlaufende Identifikationsnummer der Buchung.
* **Datum**: Buchungsdatum.
* **Kommentar**: Buchungstext.
* **Gesamt**: Gesamter Buchungsbetrag der Zeile.
* **Spalten nach Buchungstyp**: Getrennte Spalten je nach Kategorie (*Entnahmen*, *Steuern Vorjahre*, *Steuergutschrift*, *Zinsen*, *Vergütung*).
* **Saldo**: Der fortlaufende Saldo nach Ausführung der Buchung.
* **Monats- und Gesamtsummen**: Separate Summenzeilen für monatliche Zwischensummen und kumulierte Jahressummen.

### Jahr sperren und entsperren

Über das Schloss-Symbol in der Kopfleiste kann das gewählte Jahr für den Gesellschafter gesperrt werden:
* Im gesperrten Zustand wird das Feld für den Anfangssaldo schreibgeschützt, die Schaltfläche zum Hinzufügen von Buchungen wird deaktiviert, bestehende Buchungen können weder bearbeitet noch gelöscht werden, und automatische Saldoaktualisierungen können das Jahr nicht verändern.
* Ein Klick auf das Schloss öffnet einen Bestätigungsdialog.
* Nach erneuter Bestätigung kann ein gesperrtes Jahr jederzeit wieder entsperrt werden.

![Bookings - Locked](https://github.com/nihas101/midas/blob/main/documentation/bookings/de/bookings_locked.png?raw=true)

### Buchungen als PDF exportieren

Klicken Sie auf das Drucken-/PDF-Symbol in der Kopfzeile, um umgehend einen formatierten PDF-Bericht der Buchungen des aktuellen Jahres für den ausgewählten Gesellschafter herunterzuladen.

### Reiter: Textvorlagen

Über den Reiter **Textvorlagen** können wiederverwendbare Buchungstexte verwaltet werden.

![Bookings - Comment Templates](https://github.com/nihas101/midas/blob/main/documentation/bookings/de/bookings_comment_templates.png?raw=true)

* **Vorlage hinzufügen**: Öffnet einen Dialog zur Eingabe des Vorlagentextes und zur Zuordnung von Buchungstypen (oder leer lassen, um die Vorlage für alle Buchungstypen freizugeben).
* **Bearbeiten**: Ermöglicht das Ändern des Textes oder der zugeordneten Buchungstypen.
* **Löschen**: Entfernt die Vorlage nach Bestätigung im Dialog.

Hier hinterlegte Vorlagen erscheinen automatisch als Vorschläge bei der Eingabe von Buchungen mit passendem Typ.

---

## Abrechnungskonto (Account Statements)

Die Seite Abrechnungskonto stellt die Jahresübersicht des Abrechnungskontos für einen ausgewählten Gesellschafter und ein Jahr dar. Sie zeigt Anfangssalden, automatisiert zusammengefasste Buchungssummen und manuelle Anpassungen. Sie ist erreichbar unter:

`<base-url>/account-statements`

Um die Seite zu öffnen, wählen Sie **Abrechnungskonto** in der Navigation.

![Account Statements](https://github.com/nihas101/midas/blob/main/documentation/accountstatements/de/account_statements.png?raw=true)

### Gesellschafter und Jahr auswählen

Verwenden Sie die Auswahlelemente in der Kopfzeile, um Gesellschafter und Jahr auszuwählen.

![Account Statements](https://github.com/nihas101/midas/blob/main/documentation/accountstatements/de/account_statements_selection.png?raw=true)

### Tabellenstruktur des Abrechnungskontos

Die Haupttabelle bietet eine Übersicht aller Abrechnungspositionen des Jahres:
* **Buchung**: Buchungsreferenz bzw. Zeilennummer.
* **Datum**: Datum der Buchung bzw. des Anfangssaldos.
* **Typ**: Eingegebener Beschreibungstext bzw. Buchungsbezeichnung.
* **Soll (Debit)**: Ausgehende Beträge.
* **Haben (Credit)**: Eingehende Beträge.
* **Saldo**: Kumulierter Saldo nach der jeweiligen Position.
* **Aktionen**: Kontextbezogene Aktionsschaltflächen je Zeile.

Unterhalb der Haupttabelle weist die Tabelle **Abschluss** den finalen Schlusssaldo zum 31. Dezember des gewählten Jahres aus.

### Zeilen per Drag-and-Drop neu anordnen

Einträge in der Abrechnungstabelle können per Drag-and-Drop verschoben werden:
* Klicken und ziehen Sie das Griff-Symbol (`≡`) ganz links an einer Zeile (außer beim Anfangssaldo).
* Platzieren Sie die Zeile an der gewünschten Position in der Tabelle.
* Die benutzerdefinierte Reihenfolge wird automatisch für diesen Gesellschafter und dieses Jahr gespeichert.
* Ist das Jahr gesperrt, ist das Verschieben deaktiviert.

### Einträge ausschließen und einbeziehen

Einzelne Zeilen können aus dem finalen Abrechnungskonto ausgeblendet werden:
* Klicken Sie auf das Symbol **Ausschließen** (durchgestrichenes Auge) an einer Zeile, um sie aus der aktiven Abrechnung zu entfernen.
* Um ausgeschlossene Zeilen einzusehen, aktivieren Sie das Kontrollkästchen **Ausgeschlossene Einträge anzeigen** in der oberen Aktionsleiste.
* Sichtbare ausgeschlossene Einträge können über das Symbol **Einbeziehen** (offenes Auge) wieder in die aktive Berechnung aufgenommen werden.

### Manuelle Einträge hinzufügen und verwalten

Ergänzend zu den automatisch übernommenen Buchungen können manuelle Zusatzbuchungen hinterlegt werden:
* Klicken Sie auf die Schaltfläche **Eintrag hinzufügen** in der Kopfleiste.
* Geben Sie eine individuelle **Bezeichnung** und den **Betrag** ein.
* Klicken Sie auf **Speichern**.
* Manuelle Einträge erhalten eine **Bearbeiten**-Schaltfläche (zur Anpassung von Text und Betrag) sowie eine **Löschen**-Schaltfläche (Papierkorb) zum dauerhaften Entfernen.

![Account Statements - Add Manual Entry](https://github.com/nihas101/midas/blob/main/documentation/accountstatements/de/account_statements_add.png?raw=true)

### Warnhinweis bei Abweichungen (Diskrepanzen)

Weicht die Summe der Buchungen von der Summe der nicht-vortragsbezogenen Zeilen des Abrechnungskontos ab (beispielsweise durch ausgeschlossene Zeilen, geänderte Beträge oder manuelle Zusatzbuchungen ohne Gegenstück), erscheint unterhalb der Kopfleiste ein auffälliger Warnbalken:
* Der Warnbalken weist auf die genaue Differenz hin und stellt den Gesamtwert des Abrechnungskontos dem Gesamtwert der Buchungen gegenüber.
* Sobald die Werte wieder übereinstimmen, verschwindet der Hinweis automatisch.

### Sperren und PDF-Export

* **Sperren / Entsperren**: Verwendet dieselbe einheitliche Sperrfunktion wie die Buchungsansicht. Das Sperren verhindert Neuanordnungen, das Hinzufügen manueller Einträge, Betragsänderungen und das Umschalten von Ausschlüssen.
* **PDF-Export**: Klicken Sie auf das Drucken-/PDF-Symbol in der Kopfzeile, um das offizielle Abrechnungskonto als PDF für den ausgewählten Gesellschafter und das Jahr herunterzuladen.

![Account Statements](https://github.com/nihas101/midas/blob/main/documentation/accountstatements/de/account_locked.png?raw=true)

---

## Zinsrechnung (Interest Calculation)

Die Seite Zinsrechnung berechnet automatisiert die Zinsen für einen ausgewählten Gesellschafter und ein gewähltes Jahr. Sie ist erreichbar unter:

`<base-url>/interest-calculation`

Um die Seite zu öffnen, wählen Sie **Zinsrechnung** in der Navigation.

![Interest](https://github.com/nihas101/midas/blob/main/documentation/interest/de/interest.png?raw=true)

Die Seite zeigt die Zinsberechnung auf Basis der Buchungen des Gesellschafters im ausgewählten Jahr an.

### Gesellschafter und Jahr auswählen

Bevor eine Berechnung dargestellt werden kann, wählen Sie:
* Einen Gesellschafter
* Ein Jahr

Nutzen Sie dazu die Auswahlelemente in der Kopfzeile. Sobald beide Werte gewählt sind, lädt die Seite die Buchungen und stellt die Zinsrechnung dar. Fehlt eine Auswahl, bleibt die Tabelle leer und Aktionen sind nicht verfügbar.

![Interest](https://github.com/nihas101/midas/blob/main/documentation/interest/de/interest_selection.png?raw=true)

### Zinssatz eingeben

Das Feld **Zinssatz** bestimmt den für die Berechnung herangezogenen Prozentsatz.

![Interest Rate Field](https://github.com/nihas101/midas/blob/main/documentation/interest/de/interest_selection_interest_rate.png?raw=true)

Wird der Zinssatz geändert, erfolgt die Neuberechnung automatisch. Es können nur gültige Prozentwerte eingegeben werden. Bei ungültigen Werten wird das Feld als fehlerhaft markiert und ein Hinweis ausgegeben.

### Zinsbuchung automatisch aktualisieren

Das Kontrollkästchen **Zinsen für diesen Gesellschafter in diesem Jahr automatisch buchen** bestimmt, ob der berechnete Zinsbetrag direkt als Buchung in der Buchungsansicht geführt wird.

![Update Interest Automatically](https://github.com/nihas101/midas/blob/main/documentation/interest/de/interest_selection_update_interest_automatically.png?raw=true)

Wenn aktiviert:
* Eine bestehende systemgenerierte Zinsbuchung für das gewählte Jahr und den Gesellschafter wird mit dem neu errechneten Betrag aktualisiert.
* Existiert noch keine Zinsbuchung, wird eine neue Zinsbuchung angelegt.
* Die generierte Buchung wird auf Ende Dezember des gewählten Jahres datiert.

![Update Interest Booking](https://github.com/nihas101/midas/blob/main/documentation/bookings/de/bookings_automated_interest.png?raw=true)

Wenn deaktiviert, wird die Berechnung zwar angezeigt, die Buchung wird jedoch nicht automatisch erzeugt oder aktualisiert.

### Zinsberechnungstabelle

Die Tabelle zeigt das Ergebnis aufgeschlüsselt nach Monaten an.

Die Tabelle enthält folgende Spalten:

| Spalte           | Beschreibung                                              |
| :--------------- | :-------------------------------------------------------- |
| **Monat**        | Der durch die Zeile abgedeckte Monat                      |
| **Umsätze**      | Gesamtwert der Umsätze im Monat                           |
| **S/H (Umsatz)** | Kennzeichnung Soll/Haben des Monatsumsatzes               |
| **Saldo**        | Saldo am Ende des Monats                                  |
| **S/H (Saldo)**  | Kennzeichnung Soll/Haben des Monatssaldos                 |
| **Zinstage**     | Anzahl der für die Zinsrechnung berücksichtigten Zinstage |
| **Zinszahl**     | Errechnete Zinszahl für den Monat                         |

Liegen für den gewählten Gesellschafter und das Jahr keine zinsrelevanten Buchungen vor, bleibt die Tabelle leer.

### Berechnung sperren

Die Berechnung für den gewählten Gesellschafter und das Jahr kann über das Schloss-Symbol in der Kopfzeile gesperrt werden. Ein Klick öffnet einen Bestätigungsdialog.

Im gesperrten Zustand:
* Wird das Zinssatz-Feld schreibgeschützt.
* Wird das Kontrollkästchen zur automatischen Verbuchung deaktiviert.
* Kann die Berechnung über die Steuerelemente nicht mehr verändert werden.

Entsperren Sie das Jahr für den Gesellschafter, um den Zinssatz oder die Verbuchungseinstellung wieder zu bearbeiten.

![Interest - Locked](https://github.com/nihas101/midas/blob/main/documentation/interest/de/interest_locked.png?raw=true)

### Zinsrechnung exportieren

Die Zinsberechnung kann über das Drucken-/Export-Symbol in der Kopfzeile als PDF exportiert werden.

---

## Export

Die Exportseite ermöglicht das Erstellen umfassender Berichte für mehrere Gesellschafter und Ansichten über frei wählbare Zeiträume im Excel- (XLSX) und PDF-Format. Sie ist erreichbar unter:

`<base-url>/export`

Um die Seite zu öffnen, wählen Sie **Export** in der Navigation.

![Export](https://github.com/nihas101/midas/blob/main/documentation/export/de/export.png?raw=true)

### Konfigurationsoptionen

Das Exportformular bietet folgende Einstellungsmöglichkeiten:

1. **Gesellschafterauswahl**:
   * **Gesellschafter-Dropdown**: Mehrfachauswahl aller registrierten Gesellschafter mit Namen und ID.
   * **Alle auswählen**: Schnellfunktion zum Auswählen oder Abwählen aller Gesellschafter.
2. **Ansichten**:
   * Auswahl einer oder mehrerer einzuschließender Ansichten:
     * **Buchungen**
     * **Zinsrechnung**
     * **Abrechnungskonto**
3. **Zeitraum**:
   * **Von (Startdatum)**: Standardmäßig der 1. Januar des aktuellen Jahres.
   * **Bis (Enddatum)**: Standardmäßig der 31. Dezember des aktuellen Jahres.
   * Die Validierung stellt sicher, dass das Enddatum nicht vor dem Startdatum liegt.
4. **Formate**:
   * **Excel (XLSX)**: Erzeugt strukturierte Tabellenkalkulationsdateien.
   * **PDF**: Erzeugt formatierte Druckdokumente.
   * Beide Formate können gleichzeitig ausgewählt werden.

### Export durchführen

* Die Schaltfläche **Export ausführen** ist erst aktiv, wenn mindestens ein Gesellschafter, eine Ansicht, ein Format sowie ein gültiger Zeitraum gewählt wurden.
* Ein Klick auf **Export ausführen** startet die Erstellung und lädt die Dateien direkt im Browser herunter.
* Eine Benachrichtigung informiert Sie, falls beim Export ein unerwarteter Fehler aufgetreten ist.

---

## Datensicherung (Backup)

Die Backup-Seite ermöglicht es Benutzern, vollständige Datensicherungen der Datenbank und der Systemdaten zu erstellen und herunterzuladen. Sie ist erreichbar unter:

`<base-url>/backup`

Um die Seite zu öffnen, wählen Sie **Backup** in der Navigation.

![Backup](https://github.com/nihas101/midas/blob/main/documentation/backup/de/backup.png?raw=true)

### Statusübersicht

Die Seite zeigt den Zeitstempel des letzten erfolgreichen Backups an (formatiertes Datum und Uhrzeit, oder **nie**, falls noch keine Sicherung vorgenommen wurde).

### Vollständiges Backup erstellen

* Klicken Sie auf **Vollständiges Backup erstellen**, um den Sicherungsvorgang zu starten. Dieser Vorgang kann einen Moment dauern.
* Sobald die Vorbereitung abgeschlossen ist, startet der Download eines `.zip`-Archivs mit dem Datenbank-Snapshot und den Sicherungsdateien automatisch.
* Eine Erfolgsmeldung bestätigt das Backup, und der Zeitstempel des letzten Backups wird aktualisiert.

---

## Einstellungen (Settings)

Die Einstellungsseite erlaubt es Benutzern, persönliche Darstellungs- und Anwendungseinstellungen vorzunehmen. Sie ist erreichbar unter:

`<base-url>/settings`

Um die Seite zu öffnen, wählen Sie **Einstellungen** in der Navigation.

![Settings](https://github.com/nihas101/midas/blob/main/documentation/settings/de/settings.png?raw=true)

Die Einstellungstabelle bietet folgende Optionen:

* Eine Schaltfläche zum Umschalten des Farbschemas (Theme), mit der Sie jederzeit zwischen hellem und dunklem Design wechseln können. Die gewählte Einstellung wird sitzungsübergreifend gespeichert.
* Ein Sprachauswahl-Menü, über das Sie Ihre bevorzugte Sprache auswählen können. Alle Bezeichnungen, Dialoge, Meldungen und Tabellen passen sich umgehend an.
* *Hinweis*: Einzelne oder alle dieser Einstellungen können ausgeblendet sein, sofern dies durch die Systemadministration so konfiguriert wurde.
