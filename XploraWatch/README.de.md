# Xplora Watch

Zeigt Standort, Adresse, Sicherheitszone, Akku und Ladezustand einer Xplora-Uhr – als Instanz-Kachel für die Kachel-Visualisierung, optional mit Statuskachel und Verlauf.

[English version](README.md)

### Inhaltsverzeichnis

1. [Funktionsumfang](#1-funktionsumfang)
2. [Voraussetzungen](#2-voraussetzungen)
3. [Kompatibilität](#3-kompatibilität)
4. [Installation](#4-installation)
5. [Konfiguration](#5-konfiguration)
6. [Kacheln und Verlauf](#6-kacheln-und-verlauf)
7. [Statusvariablen und Profile](#7-statusvariablen-und-profile)
8. [PHP-Befehlsreferenz](#8-php-befehlsreferenz)

### 1. Funktionsumfang

* Liest die letzte Ortung der Uhr in einstellbarem Intervall
* Akkustand und Ladezustand
* Adresse, Genauigkeit, Ortungsart (GPS/WLAN/…) und Ortungszeit
* Sicherheitszone der Xplora-App, in der sich die Uhr befindet
* Optional: Abstand zu Zuhause und „Zu Hause“ (Radius plus Genauigkeit der Ortung, max. 200 m Zuschlag)
* Optional: **zweiter Ort** (z. B. Schule, Arbeit, 2. Heim) mit eigenem Namen, Standort und Radius – Variablen
  „`<Name>`“ (anwesend/abwesend) und „Abstand zu `<Name>`“; Statuskachel und Verlauf zeigen den Ort mit an
* **Schulmodus:** Zeiten aus der Xplora-App und „Schulmodus aktiv“ (z. B. für die Anwesenheitserkennung)
* Optional: fordert eine neue Ortung an, wenn die letzte zu alt ist (kostet etwas Akku der Uhr)
* **Instanz-Kachel** (HTML-SDK): die Instanz selbst als Kachel – interaktive Karte (Esri, Leaflet von cdnjs), Infos,
  Tagesroute mit Datum und Wiedergabe, Knopf „Ortung anfordern“
* Optional: **Statuskachel** für die Kachel-Visualisierung (zu Hause / unterwegs, Abstand, Akku, Ortungszeit),
  mit heller bzw. dunkler Karte des Standorts als Hintergrund (Esri „Gray Canvas“ – Esri, HERE, Garmin, © OpenStreetMap;
  lädt der Browser des Betrachters)
* Optional: Karte als HTML-Box (Leaflet von cdnjs) mit Umschalter Karte (OpenStreetMap-Einbettung) / Satellit (Esri World Imagery, ohne Schlüssel) und „Zentrieren“
* Optional: **Verlauf** (1–60 Tage) – Karte je Tag mit Datumsauswahl, Wiedergabe, farbiger Spur, Strecke,
  Zeit außer Haus und Aufenthalten; in der Instanz gespeichert, Seite über WebHook `/hook/XploraWatch<InstanzID>`
  mit zufälligem Token (Leaflet von cdnjs, OpenStreetMap / Esri World Imagery)

### 2. Voraussetzungen

- Symcon 7.1 oder neuer
- aktive Instanz „Xplora Cloud“

### 3. Kompatibilität

Uhren, die mit der Xplora-Eltern-App genutzt werden können (getestet mit Xplora X6).

### 4. Installation

Am besten über den Xplora Configurator. Manuell: „Instanz hinzufügen“ → „Xplora Watch“ und die Uhren-ID eintragen.

Tipp: Die Instanz „Xplora `<Name>`“ nennen, z. B. „Xplora Lena“ – Kachel und Verlauf zeigen dann „Lena“.

### 5. Konfiguration

| Name | Beschreibung |
| --- | --- |
| Uhren-ID | ID der Uhr in der Xplora-Cloud (setzt der Konfigurator) |
| Abfrageintervall | Sekunden zwischen zwei Abfragen (mindestens 60, Standard 300) |
| Neue Ortung anfordern nach | Minuten, nach denen die Uhr um eine neue Ortung gebeten wird; 0 = nie (Standard) |
| Standort von Symcon übernehmen | nutzt den Standort des Location Control als Zuhause (Standard an) |
| Eigener Standort Zuhause | wenn der Standort von Symcon nicht übernommen wird |
| Adresse + „Finden“ | sucht die Adresse (OpenStreetMap Nominatim) und trägt die Koordinaten (7 Nachkommastellen) in das Standortfeld darüber ein; danach „Änderungen übernehmen“. Gibt es beim zweiten Ort ebenso |
| Radius Zuhause | Meter um Zuhause, die als „zu Hause“ gelten (Standard 150) |
| Zweiter Ort: Name | z. B. Schule, Arbeit, 2. Heim (leer = „Zweiter Ort“) |
| Zweiter Ort: Standort | Standort des zweiten Orts; leer = kein zweiter Ort |
| Zweiter Ort: Radius | Meter um den zweiten Ort (Standard 150, plus Genauigkeit der Ortung, max. 200 m Zuschlag) |
| Satellitenbild in der Status-Karte | Satellitenbild (Esri) des aktuellen Orts als Hintergrund der Status-Karte, auch zu Hause (Standard an). Achtung bei Screenshots: zeigt dann den Wohnort |
| Dritter Ort: Name, Standort, Radius | wie der zweite Ort, z. B. Arbeit oder Schule (Status türkis) |
| Ansicht der Instanz-Kachel | Karten (Bento-Raster, Standard), Karte als Hintergrund (nur Status, Akku, Schulmodus, Adresse über der Karte) oder Kompakt (ohne Karte). Auch über das Zahnrad in der Kachel umschaltbar – dort zusätzlich Design Wie Visu / Hell / Dunkel; gespeichert in der Instanz (gilt auf allen Geräten) |
| Knöpfe „Neu starten“ und „Ausschalten“ | Ein/Aus-Knopf oben rechts in der Instanz-Kachel: Auswahl Neu starten / Ausschalten, danach Sicherheitsabfrage (Standard aus). Im Formular gibt es die beiden Befehle immer, ebenfalls mit Rückfrage |
| Schulmodus-Zeiten lesen | liest die Schulmodus-Zeiten aus der Xplora-App: Variablen „Schulmodus aktiv“ und „Schulmodus-Zeiten“ (Standard an) |
| Statuskachel anlegen | HTML-Box „Statuskachel“ (Standard an) |
| Instanz als Kachel | Die Instanz selbst kann als Kachel in die Kachel-Visualisierung gezogen werden (HTML-SDK): Karte über die ganze Fläche (Zoom, Karte/Satellit, Zentrieren, Spur von heute), Akku-Ring, Status mit „unterwegs seit“, Abstand zu Hause und zum zweiten Ort, Ortungszeit und -alter, Ortungsart, Genauigkeit, Sicherheitszone, Weg und Zeit außer Haus heute, Adresse, Tagesroute (mit „Verlauf aufzeichnen“) und Knopf „Ortung anfordern“ (fordert eine Ortung an, nach 60 s wird neu abgefragt); passt sich der Kachelgröße an (Standard an) |
| Tagesroute in der Instanz-Kachel | zeigt die Tagesroute in der Instanz-Kachel (Feld bzw. Bild-in-Bild); aus = nur Knopf „Signalverfolgung“, der den Verlauf in der ganzen Kachel öffnet (Standard an; braucht „Verlauf aufzeichnen“) |
| Ort statt „Unterwegs“ anzeigen | zeigt in Status- und Mini-Kachel unterwegs den Ort (Dorf/Stadt) der Ortung statt „Unterwegs“: von Xplora geliefert, sonst über OpenStreetMap Nominatim ermittelt (zwischengespeichert, neue Abfrage erst nach mehr als 300 m) (Standard an) |
| Mini-Kachel anlegen | kleine HTML-Box „Mini-Kachel“ für eine kleine Kachel: Status bzw. Ort (farbig, bis zu zwei Zeilen, Schrift passt sich langen Namen an), Akku als Ring mit Prozentwert, Abstand von zu Hause, Alter der Ortung („15 Min.“, aktualisiert sich im Browser; Abstand ohne Nachkommastellen, z. B. „12 km“) (Standard aus) |
| Karte als Hintergrund | Karte des Standorts hinter der Statuskachel (Standard an) |
| Design der Statuskachel | Automatisch (Design der Kachel-Visualisierung; Verlauf: Hell/Dunkel des Geräts), Dunkel, Hell – gilt auch für den Verlauf |
| Punktfarbe in der Übersichtskachel | Farbe des Punkts dieser Uhr in der Übersichtskachel der Cloud-Instanz (transparent = automatisch) |
| Kartenvariable anlegen | HTML-Box mit OpenStreetMap-Karte der letzten Ortung |
| Verlauf aufzeichnen | speichert die Ortungen und legt die HTML-Box „Verlauf“ an (Standard aus) |
| Verlauf aufbewahren | Tage (1–60, Standard 15) |
| Jetzt abfragen | liest die letzte Ortung sofort |
| Ortung bei der Uhr anfordern | bittet die Uhr, jetzt ihren Standort zu bestimmen |

Xplora begrenzt die Zahl der Anfragen. Kurze Intervalle und häufige Ortungsanforderungen für mehrere Uhren können zur
Drosselung führen (siehe Xplora Cloud).

### 6. Kacheln und Verlauf

![Instanz-Kachel (Beispieldaten)](../docs/instanzkachel-demo.jpg)

* **Instanz-Kachel:** Statt der Variable die Instanz „Xplora `<Name>`“ selbst in die Kachel-Visualisierung ziehen – Karte über die ganze Kachel,
  mehr Werte als die Statuskachel und Knopf „Ortung anfordern“; aktualisiert sich ohne Neuladen.
  Karte mit Zoom, Karte/Satellit, Zentrieren und der Spur von heute; „unterwegs seit“/„zu Hause seit“, Weg und Zeit außer Haus heute.
  Mit „Verlauf aufzeichnen“ zeigt die Kachel die **Tagesroute** – auf großen Kacheln als Feld neben den Infos mit Datum und
  Wiedergabe, sonst rechts unten als Bild-in-Bild. ⤢ bzw. ein Klick öffnet den Verlauf (Datum, Wiedergabe, Statistik) in der
  ganzen Kachel, „← Zurück zur Liveansicht“ führt zurück.
  Auf ausreichend großen Kacheln zusätzlich (ab 1.35):
  * **Tagesbalken** in der Status-Karte: heute zu Hause (grün) bzw. unterwegs (orange), ein Abschnitt je Zustand
  * **Akku-Analyse** neben dem Akku-Ring: Verlauf der letzten 24 h (Ladezeiten grün hinterlegt), Verbrauch bzw. Laden in % pro Stunde und
    Restlaufzeit bzw. Zeit bis voll – erscheint, sobald genug Werte vorliegen
  * **Wochenplan** in der Schulmodus-Karte: Zeiten Montag bis Sonntag, der heutige Tag ist hervorgehoben

  ![Statuskachel (verpixelt)](../docs/statuskachel.png)

* **Statuskachel:** Variable „Statuskachel“ in die Kachel-Visualisierung ziehen. Grün = zu Hause, orange = unterwegs
  (mit Abstand), violett = am zweiten Ort (zeigt dessen Namen), blau = geortet (ohne Zuhause). Darunter Akkubalken (⚡ beim Laden) und Ortungszeit.
* **Verlauf:** Variable „Verlauf“ in die Visualisierung ziehen (eigene Seite oder große Kachel). Datum wählen,
  „Wiedergabe“ zeigt den Weg des Tages; lange Lücken werden dabei verkürzt. Der zweite Ort ist mit 📍 markiert,
  Aufenthalte dort werden mit seinem Namen aufgeführt.
  Alten Verlauf übernehmen: siehe `XPLW_ImportHistory`.

  ![Verlauf eines Tages (Karte und Orte verpixelt)](../docs/verlauf.png)

### 7. Statusvariablen und Profile

| Ident | Name | Typ | Profil |
| --- | --- | --- | --- |
| Tile | Statuskachel | String | ~HTMLBox |
| MiniTile | Mini-Kachel | String | ~HTMLBox |
| Battery | Akku | Integer | ~Battery.100 |
| Charging | Lädt | Boolean | |
| AtHome | Zu Hause | Boolean | ~Presence |
| Distance | Abstand zu Hause | Float | XPL.Kilometer |
| AtPlace2 | <Name des zweiten Orts> | Boolean | ~Presence |
| DistancePlace2 | Abstand zu `<Name>` | Float | XPL.Kilometer |
| AtPlace3 | <Name des dritten Orts> | Boolean | ~Presence |
| DistancePlace3 | Abstand zu `<Name>` | Float | XPL.Kilometer |
| InSafeZone | In Sicherheitszone | Boolean | |
| SafeZone | Sicherheitszone | String | |
| Address | Adresse | String | |
| Latitude | Breitengrad | Float | XPL.Degree |
| Longitude | Längengrad | Float | XPL.Degree |
| Accuracy | Genauigkeit | Integer | XPL.Meter |
| LocateType | Ortungsart | String | |
| LocateTime | Ortungszeit | Integer | ~UnixTimestamp |
| Map | Karte | String | ~HTMLBox |
| History | Verlauf | String | ~HTMLBox |
| SchoolMode | Schulmodus aktiv | Boolean | |
| SchoolModeTimes | Schulmodus-Zeiten | String | |

„Zu Hause“ und „Abstand zu Hause“ gibt es nur mit Standort Zuhause, die beiden Variablen des zweiten Orts nur mit
dessen Standort (sie werden beim Ändern des Namens umbenannt), „Karte“, „Verlauf“ und die Schulmodus-Variablen nur, wenn aktiviert.

**Schulmodus (ab 1.35):** Die in der Xplora-App eingestellten Schulmodus-Zeiten werden mit der regulären Abfrage
höchstens stündlich gelesen. „Schulmodus-Zeiten“ zeigt sie lesbar an (z. B. „Mo–Do 07:30–13:00, Fr 07:30–11:15“),
„Schulmodus aktiv“ schaltet genau zu Beginn und Ende um (eigener Timer). In dieser Zeit sind viele Uhren nicht im WLAN.

Mit aktiviertem Verlauf registriert das Modul den WebHook `/hook/XploraWatch<InstanzID>` (wird beim Löschen der Instanz
entfernt). Die Seite antwortet nur mit dem zufälligen Token aus der HTML-Box.

Profile des Moduls: `XPL.Kilometer`, `XPL.Degree`, `XPL.Meter`.

### 8. PHP-Befehlsreferenz

`bool XPLW_Update(int $InstanzID);`
Liest die letzte Ortung und aktualisiert die Variablen.

`bool XPLW_RequestLocation(int $InstanzID);`
Bittet die Uhr, ihren Standort zu bestimmen. Die neue Ortung kommt mit einer der nächsten Abfragen.

Beispiel: `XPLW_RequestLocation(12345);`

`int XPLW_ImportHistory(int $InstanzID, string $Punkte);`
Importiert Verlaufspunkte, z. B. aus einem früheren Skript. `$Punkte` ist eine JSON-Liste aus
`[Zeitstempel, Breitengrad, Längengrad, Genauigkeit, Art]` (Genauigkeit und Art optional). Die Punkte werden mit dem
gespeicherten Verlauf zusammengeführt, doppelte Zeitstempel nur einmal übernommen, Punkte älter als die Aufbewahrung
verworfen. Rückgabe: Anzahl gespeicherter Punkte, -1 bei ungültigem JSON.

Beispiel: `XPLW_ImportHistory(12345, '[[1763370000, 48.1, 13.5, 20, "GPS"]]');`

`string XPLW_GetAnnouncement(int $InstanzID, string $Context);` (ab 1.31)
Durchsage-Schnittstelle v1 für Durchsage-Module (z. B. „Infodurchsagen“). Liefert JSON
`{"version":1,"source":"Emil","items":[{"topic":"location","text":"Emil ist zu Hause.","severity":0,"reason":""}]}`:
Aufenthaltsort (Info; bei Ortung älter als 1 h mit Alter) und Akku unter 20 % ohne Laden (1 = Hinweis, unter 10 % 2 = auffällig).
`$Context` (morning, noon, evening, now) wird nicht ausgewertet. Ob der Ort angesagt wird, entscheidet das Durchsage-Modul.

`bool XPLW_IsSchoolMode(int $InstanzID, int $Zeitstempel);` (ab 1.35)
Liefert, ob der Schulmodus der Uhr zum Zeitpunkt aktiv ist (0 = jetzt) – z. B. um in einer Anwesenheitslogik eine
fehlende WLAN-Verbindung der Uhr in dieser Zeit nicht als „weg“ zu werten.

`string XPLW_GetSchoolModeTimes(int $InstanzID);` (ab 1.35)
Schulmodus-Zeiten als JSON, z. B. `[{"start":"07:30","end":"13:00","days":[1,2,3,4],"enabled":true}]` (1 = Montag … 7 = Sonntag).

`bool XPLW_Reboot(int $InstanzID);` / `bool XPLW_Shutdown(int $InstanzID);` (ab 1.35)
Startet die Uhr neu bzw. schaltet sie aus (ohne Rückfrage – die Sicherheitsabfrage gibt es nur in Kachel und
Formular). `true`, wenn die Uhr den Befehl angenommen hat. Einschalten geht nur an der Uhr selbst.

`bool XPLW_UpdateSchoolMode(int $InstanzID);` (ab 1.35)
Setzt „Schulmodus aktiv“ aus den gespeicherten Zeiten neu (läuft automatisch bei jedem Beginn/Ende).
