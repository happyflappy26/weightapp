# Weight App

**Version 0.11.17 · Offlinefähiges Ernährungs-, Gewichts- und Trainingstagebuch (PWA)**

Die Weight App funktioniert ohne Benutzerkonto. Persönliche Daten bleiben standardmäßig im lokalen Browser-Speicher (IndexedDB). Die Webseite kann beispielsweise über GitHub Pages bereitgestellt und auf dem Smartphone zum Startbildschirm hinzugefügt werden.

**Neu in 0.11.17:** Trainingsprogramm-Navigation korrigiert: Zurück/Übung abschließen führt zur laufenden Programmliste mit erhaltener Scrollposition; freie Bibliothek bleibt unverändert.
**Neu in 0.11.16:** Gewichtsverlauf: Messwert-Legendeneintrag entfernt, kompakte nebeneinander angeordnete Schalter für Glättung und Prognose, eigene Helligkeitsabstufungen für Messwerte und geglätteten Verlauf.

**Neu in 0.11.15:** Fünf einzelne Trainingsprogramme mit vorhandenen Übungen, individuelle Programmvarianten, ergänzende Übungen, kompakte Leiste für laufendes Training mit Pausen-Countdown, neutrale Akzentfarbe (weiß im Dark Mode, anthrazit im Light Mode) einschließlich neutraler Fortschrittsdiagramme. Keine neuen Übungen; Bird Dog mit zwei eigenen schematischen Illustrationen (keine Fotos).

**Neu in 0.11.10:** Dark-Mode-Flächen in Schwarz abgestuft, Geräte-Theme oder manuelle Auswahl in den Einstellungen, neues weißes Hantel-Icon auf Schwarz und stabilere Texteingaben bei mobiler Bildschirmtastatur.

**Neu in 0.11.9:** Kompakte Lebensmittel- und Getränkelisten (zunächst fünf Einträge, „Alle anzeigen“), neue Einträge oben, automatische Icon-Vorschläge, platzsparende Gerichtseingabe, vorläufig ausgeblendeter Barcode-Scanner und bereinigte Fortschrittsübersicht.

## 1. Installation und Update

1. In der laufenden App unter **Einstellungen** ein **JSON-Backup exportieren** und sicher aufbewahren.
2. Den **Inhalt** des Ordners `weight-app/` ins Wurzelverzeichnis des vorhandenen GitHub-Pages-Repositories kopieren; Dateien überschreiben und **entfernte Dateien ebenfalls löschen** (ab v0.11.5 insbesondere `sugar-catalog.js`).
3. Webseite öffnen beziehungsweise neu laden. Bei Offline-Nutzung kann ein erneutes Laden erforderlich sein, bis der neue Service Worker aktiv ist.
4. Ein Update der Webdateien verändert normalerweise nicht die lokal gespeicherten Ernährungs-, Gewichts- und Trainingsdaten.

**Wichtig:** Die Datenbank befindet sich im jeweiligen Browser und auf dem jeweiligen Gerät. Anderer Browser, Privatmodus oder Löschen der Websitedaten können zu einer leeren Datenbank führen. Ein **JSON-Import ersetzt** den aktuellen lokalen Datenbestand; vorher unbedingt exportieren.

### Neuinstallation

Beim ersten Start führt ein dreistufiger Assistent durch Gewichtsziel, Kalorienbedarf und Ernährungsziele. Stattdessen kann ein vorhandenes JSON-Backup importiert werden. Bestehende Installationen werden nicht erneut eingerichtet.

## 2. Funktionen

### Heute

- Tagesbilanz mit **Kalorien** und wahlweise **Eiweiß oder Zucker** (zweite Karte horizontal wischen; Position `1/2` beziehungsweise `2/2`).
- Gewichts- und Zielübersicht; schneller Zugriff auf Ernährung und Gewichtserfassung.
- Kalorienziel, Eiweißziel und Zucker-Richtwert sind in den Einstellungen anpassbar. Standard für Gesamtzucker: **90 g/Tag** als EU-Kennzeichnungsreferenz, **keine** gesundheitliche Obergrenze und kein Mindestziel.

### Ernährung

- Gemeinsame Suche über Lebensmittel und Gerichte, zusätzliche Filter, zuletzt/häufig verwendet. Zunächst fünf Einträge je Auswahl, danach auf Wunsch „Alle anzeigen“; analog für Getränke.
- Mahlzeiten aus mehreren Einträgen zusammenstellen; einheitliche Mengenauswahl für Lebensmittel und Gerichte, wo das Portionsgewicht bekannt ist.
- Getränke einschließlich Wasser erfassen; Kalorien, Eiweiß und Zucker für passende Portionsgrößen berechnen.
- Eigene Lebensmittel/Drinks und Gerichte mit Zutaten oder direkten Nährwerten anlegen und bearbeiten. Neue Einträge stehen direkt oben; passende Icons werden anhand des Namens vorgeschlagen und bleiben manuell auswählbar.
- Verlauf mit Kalorienbilanz sowie Eiweiß- oder Zuckeranzeige; heutiger Tag bleibt vorläufig. Nicht erfasste Tage sind keine dokumentierten Null-Tage.
- Werte sind Orientierungshilfen: insbesondere bei Rezepten sind Portionsgrößen und Nährwerte teils geschätzt.

### Fortschritt

- Gewicht, Wochenmittel, 7-Tage-Trend und optional geglätteter Verlauf.
- Optionale Zielprognose anhand verfügbarer Daten; keine Garantie für eine bestimmte Entwicklung.
- Körpermaße nach individueller Datenverfügbarkeit.

### Training

- 30 kuratierte Übungen und lokale Übungsbilder/Illustration, Vollbildansicht für Bilder.
- Laufende Trainingssitzung mit Trainingsdauer, markierten Übungen und Pausentimer.
- Abschließen einer Übung führt zurück zur Liste, der Pausentimer bleibt in der Liste sichtbar.
- Nach erfolgreicher Speicherung wird die Trainingssitzung samt Timern beendet.

### Einstellungen und Daten

- Start-/Zielgewicht, Kalorien- und Nährwertziele, Anzeigepräferenz sowie Theme verwalten.
- Lebensmittel, Getränke und Gerichte bearbeiten oder ausblenden.
- **JSON exportieren**, **JSON importieren** sowie separat bestätigtes **Alle Daten löschen**.
- Offline-Cache mit Service Worker; alle vorgesehenen Übungsbilder liegen lokal.

**Barcode-Funktion:** Der Scanner und seine Eingabefelder sind vorläufig aus der Oberfläche ausgeblendet, da die Produktabfrage nicht zuverlässig funktioniert. Bereits gespeicherte Barcodes bleiben in Datensätzen erhalten.

## 3. Datenmodell und technische Struktur

| Datei | Aufgabe |
|---|---|
| `index.html` | Einstiegspunkt, bindet CSS und JavaScript ein |
| `styles.css` | Darstellung, inklusive responsiver Ansichten |
| `catalog.js` | **Einzige Standarddatenquelle** für Lebensmittel, Getränke und Gerichte, einschließlich kcal, Eiweiß, Zucker, Icons und Quellenhinweisen |
| `app.js` | UI, Berechnungen, Eintragserfassung, IndexedDB-Zugriff, Migrationen |
| `sw.js` | Offline-Cache und Update-Kennung |
| `manifest.webmanifest` | PWA-Metadaten |
| `exercise-images/` | Lokal bereitgestellte Übungsbilder |
| `EXERCISE-IMAGE-LICENSE.txt` | Bildnachweis und Lizenzangaben |

`sugar-catalog.js` wurde in **v0.11.5 entfernt**. Zuckerwerte stehen bereits unmittelbar an den Datensätzen in `catalog.js`. Einträge haben stabile IDs. Die App ergänzt ältere lokal gespeicherte Einträge behutsam und verwendet die Standardwerte als Rückfalloption für historische Tagebuch-Snapshots ohne Zuckerangabe. Individuelle Nährwerte, bisherige Tagebuch-Einträge und Backups bleiben erhalten.

Die lokale IndexedDB heißt `aufbau-db`; sie enthält u. a. Einstellungen, Gewicht, Lebensmittel, Gerichte, Mahlzeiten, Getränke, Training und Metadaten. Der aktive Trainingszustand wird zusätzlich lokal zwischengespeichert. Historische Mahlzeiten verwenden Nährwert-Snapshots, damit spätere Änderungen an Vorlagen die alten kcal-/Eiweißwerte nicht rückwirkend ändern.

**Achtung bei Änderungen am Katalog:** Einträge nicht einfach anhand des Namens zusammenführen oder umbenennen. Die IDs werden auch für frühere Aufzeichnungen, nutzerspezifische Anpassungen und Migrationen verwendet. Datenmigrationen müssen alte, individuell geänderte Werte erhalten.

## 4. Bekannte Grenzen

- Nährwerte aus Nutzereingaben, Produktangaben und Schätzungen sind nicht als laborgenau anzusehen.
- Die angezeigte Größe `Zucker` meint **Gesamtzucker („davon Zucker“)**, nicht speziell freie oder zugesetzte Zucker.
- Eine Prognose benötigt genügend zeitlich verteilte Gewichtsdaten. Lückenhafte Ernährungseinträge begrenzen die Aussagekraft der kombinierten Auswertung.
- Die Daten werden nicht automatisch zwischen Geräten synchronisiert; dafür ist ein manueller JSON-Export/-Import vorgesehen.
- Änderungen wurden per Syntax- und gezielten Logikprüfungen überprüft; vollständige Interaktion auf jedem mobilen Browser ist damit nicht garantiert.

## 5. Versionsverlauf (neueste zuerst)

| Version | Änderungen |
|---|---|
| **0.11.11** | Ernährung: kompakter Abstand unter Zeitraumüberschrift, Durchschnitt neutral direkt unter der Kalorienbilanz; Erfassungstage-Hinweis und orange Zusatzzeile entfernt. |
| **0.11.10** | Kontrastreicher Dark Mode, Theme-Auswahl System/Dunkel/Hell, neues PWA-Icon und verbesserte Tastatur-Sichtbarkeit insbesondere auf kleinen iPhones. |
| **0.11.9** | Kompaktere Lebensmittelauswahl und Getränkeauswahl, direkte Sortierung neuer Einträge, automatische Icon-Vorschläge, platzsparende Gerichtseingabe, Barcode-Scanner vorläufig ausgeblendet und Fortschrittsübersicht gekürzt. |
| **0.11.8** | Drei Panini-Gerichte, sichere Dublettenbereinigung, Fortschritts-Vergleichskarte entfernt, einheitlichere Kennzahlenausrichtung und Farbsemantik. |
| **0.11.7** | Süßkartoffelstampf mit Marshmallows auf 400 g Süßkartoffeln skaliert; übrige Zutaten proportional und Nährwerte angepasst. Bestehende unveränderte Standardrezepte werden aktualisiert. |
| **0.11.6** | Die vier Thanksgiving-Rezepte auf 1 Portion = gesamtes Rezept umgestellt; 0,5 Portion = halbes Rezept. Bestehende unveränderte Vorlagen werden aktualisiert. |
| **0.11.5** | Zuckerzusatzkatalog mit Hauptkatalog zusammengeführt; veraltete Referenzen entfernt; README neu geordnet. |
| **0.11.4** | Vier Thanksgiving-Gerichte auf zwei Portionen pro Gesamtrezept umgestellt, Bohnen mit Bacon neu berechnet. |
| **0.11.3** | Zwei Gerichte umbenannt. |
| **0.11.2** | Vier Gerichte als bearbeitbare Vorlagen ergänzt. |
| **0.11.1** | Zucker in Hellblau, kleine `1/2`-/`2/2`-Anzeige; Datenlöschen linksbündig. |
| **0.11.0** | Zuckeranzeige und Richtwert, überarbeitete Prognose und Vergleichsansicht, dreistufiger Erststart. |
| **0.10.1** | Zuckerwerte und Icon-Korrekturen, einheitlicher Icon-Katalog. |
| **0.10.0** | Gemeinsame Lebensmittelsuche und Gerichteverwaltung; Trainingsabschluss und Timerabläufe verbessert. |
| **0.9.2** | Kompaktere Mahlzeitenerfassung, Abschlussansicht, Listenposition und Kombinationsvorschläge. |
| **0.9.x** | Gewichtstrend, Energiebilanz und gemeinsame Fortschrittskarte erweitert. |
| **0.8.x** | Trainingsmodus mit Übungsbildern; Gerichte mit direkter Nährwerteingabe. |
| **0.7.x** | Lebensmittelverwaltung, verfeinerte Ernährungsdiagramme, Maße und Prognosegrundlagen. |

### Lizenzhinweis für Übungsbilder

Die lokalen Übungsbilder stammen überwiegend aus [Free Exercise DB](https://github.com/yuhonas/free-exercise-db) (Unlicense). Einzelne Übungen besitzen nur eine Illustration beziehungsweise eine verwandte Bildvariante. Details stehen in `EXERCISE-IMAGE-LICENSE.txt`.


### v0.11.12
- Einstellungen: Ziele ausklappbar, ohne Änderung an bestehenden Zielwerten.
- Schnelle Kalorienerfassung: Datum, Mahlzeit, kcal sowie optional Eiweiß und Zucker ohne Katalogeintrag; im Tagebuch bearbeitbar/löschbar.

### v0.11.14
- Schnelle Kalorienerfassung zusätzlich direkt in „Mahlzeit hinzufügen“ verfügbar; bleibt auch in den Einstellungen erhalten.
- Schnellerfassung verwendet aus der Mahlzeitenansicht heraus Datum und Kategorie der aktuellen Erfassung; beim Abbrechen zurück zur Auswahl.
- In „Gericht eintragen“ die redundante Kennzeichnung „optional“ beim Portionsgewicht entfernt; die Eingabe bleibt freiwillig.

### v0.11.13
- Fortschritt: „Seit Phasenstart“, Gewichtsdifferenz und Kalorienbilanz platzsparend in einer Zeile, mit sicherem Umbruch auf schmalen Displays.
