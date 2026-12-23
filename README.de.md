# Xplora

Einbindung von Xplora-Kinder-Smartwatches über die Xplora-Cloud (derselbe Dienst, den die Xplora-Eltern-App nutzt):
Standort, Adresse, Sicherheitszone, Akku und Ladezustand, Abstand und „Zu Hause“ bzw. an einem zweiten Ort,
Instanz-Kachel für die Kachel-Visualisierung (Karte, Infos, Tagesroute), Übersichtskachel aller Uhren, Statuskachel, Karte und Positionsverlauf.

[English version](README.md)

Die Xplora-Schnittstelle ist nicht offiziell dokumentiert. Die Bibliothek verwendet dieselben Anfragen wie die
Open-Source-Projekte [pyxplora_api](https://github.com/Ludy87/pyxplora_api) und
[ha-xplora-watch](https://github.com/acdcnow/ha-xplora-watch). Xplora kann die Schnittstelle jederzeit ändern.

> Die Bilder sind Schemabilder: Sie zeigen Felder und Reihenfolge, das Aussehen in Symcon weicht etwas ab.
> Namen, IDs und Adressen darin sind Beispiele.

## Module

| Modul | Aufgabe |
| --- | --- |
| [Xplora Cloud](XploraCloud/README.de.md) | Anmeldung am Xplora-Elternkonto, Verbindung zur Cloud (eine Instanz je Konto), optional Übersichtskachel aller Uhren |
| [Xplora Configurator](XploraConfigurator/README.de.md) | listet die Uhren des Kontos und legt die Uhren-Instanzen an |
| [Xplora Watch](XploraWatch/README.de.md) | eine Uhr: Standort, Adresse, Sicherheitszone, Akku, Ladezustand, Instanz-Kachel, Statuskachel, Karte, Verlauf |

## Voraussetzungen

* Symcon 7.1 oder neuer
* Xplora-Elternkonto (E-Mail-Adresse oder Telefonnummer + Passwort der Eltern-App) mit mindestens einer Uhr
* Internetzugang zu `api.prod.myxplora.com`

## Einrichtung im Überblick

![Einrichtung im Überblick](docs/ablauf.de.png)

## Einrichtung Schritt für Schritt

### 1. Modul installieren

Verwaltungskonsole → **Module Store** (Korb-Symbol oben rechts) → „Xplora“ suchen → **Installieren**.

Alternativ Kern Instanzen → Modules (Module Control) → **+** → `https://github.com/cbeham1/SymconXplora`.
Nicht beides gleichzeitig – der Store meldet sonst einen Konflikt. Fragt der Store nach der Installation, ob der
Konfigurator angelegt werden soll, kann man das mit **Ja** gleich erledigen (weiter mit Schritt 3).

### 2. Konfigurator anlegen

Objektbaum → **Instanz hinzufügen** → **Xplora Configurator** → **OK**. IP-Symcon legt dabei die Instanz
**Xplora Cloud** unter den I/O-Instanzen mit an.

### 3. Anmeldung in „Xplora Cloud“

![Instanz Xplora Cloud](docs/cloud.de.png)

1. Die Instanz „Xplora Cloud“ öffnen (I/O Instanzen bzw. im Konfigurator über „Gateway konfigurieren“).
2. **Entweder** die E-Mail-Adresse **oder** Ländervorwahl (ohne „+“, z. B. 43 oder 49) und Telefonnummer ohne führende 0
   eintragen – genau so, wie man sich in der Eltern-App anmeldet.
3. Passwort der Eltern-App und die Sprache für Adressen eintragen → **Übernehmen**.
4. **Verbindung testen**: Es erscheint „Anmeldung erfolgreich“ mit den Namen der Uhren. Der Status wird aktiv.

### 4. Uhren anlegen

![Xplora Configurator](docs/konfigurator.de.png)

Den Konfigurator öffnen. Er listet alle Uhren des Kontos. Uhr markieren → **Erstellen**. Die Instanz heißt
„Xplora `<Name>`“; Kachel und Verlauf zeigen den Namen ohne „Xplora“.

### 5. Uhr einstellen

![Instanz Xplora Watch](docs/uhr.de.png)

| Bereich | Empfehlung |
| --- | --- |
| Abfrageintervall | 300 s (Standard). Kürzer = aktueller, aber mehr Anfragen bei Xplora (Drosselung möglich) |
| Neue Ortung anfordern | 0 = nie. Sonst bittet das Modul die Uhr um eine neue Ortung, wenn die letzte älter ist – kostet Akku |
| Zuhause | „Standort von Symcon übernehmen“ (Location Control) oder eigene Adresse → **Finden**; Radius z. B. 150 m |
| Zweiter Ort | Name (z. B. Schule), Adresse → **Finden**, Radius – erzeugt „`<Name>`“ und „Abstand zu `<Name>`“ |
| Instanz als Kachel | die Instanz selbst als Kachel (Karte, Infos, Tagesroute, „Ortung anfordern“) – Standard an |
| Statuskachel / Mini-Kachel | HTML-Variablen für die Kachel-Visualisierung; Design „Automatisch“ folgt dem Design der Visualisierung |
| Kartenvariable | Karte mit Umschalter Karte/Satellit und „Zentrieren“ |
| Verlauf | Orte je Tag mit Wiedergabe, Strecke und Aufenthalten (1–60 Tage) |

Nach **Übernehmen** legt die Instanz die Variablen an und liest sofort die erste Ortung.

So sieht die Verlaufsseite aus (Karte und Orte für die Doku verpixelt):

![Verlauf eines Tages](docs/verlauf.png)

### 6. In die Kachel-Visualisierung

Die **Instanz „Xplora `<Name>`“ selbst** in die Kachel-Visualisierung ziehen (empfohlen, Einstellung „Instanz als Kachel“):
Karte über die ganze Kachel (Zoom, Karte/Satellit, Zentrieren, Spur von heute), Akku-Ring, Status mit „unterwegs seit“ bzw.
„zu Hause seit“, Werte-Kacheln (Abstände, Ortungszeit, Ortungsart, Genauigkeit, Sicherheitszone, Weg und Zeit außer Haus heute,
Adresse), Knopf **„Ortung anfordern“** und – mit „Verlauf aufzeichnen“ – die **Tagesroute** mit Datumsauswahl und Wiedergabe.
Die Kachel passt sich der Größe an: auf großen Kacheln steht die Tagesroute als Feld neben den Infos, sonst als Bild-in-Bild;
⤢ öffnet den Verlauf in der ganzen Kachel, „← Zurück zur Liveansicht“ führt zurück.

Auf ausreichend großen Kacheln zeigt sie außerdem (ab 1.35) den **Tagesbalken** (zu Hause / unterwegs), die **Akku-Analyse** (Verlauf 24 h,
Verbrauch pro Stunde, Restlaufzeit) und den **Wochenplan** des Schulmodus.

Instanz-Kachel (Beispieldaten):

![Instanz-Kachel](docs/instanzkachel-demo.jpg)

Alternativ die Variable **Statuskachel** (bzw. **Mini-Kachel** oder **Karte**) in die Kachel-Visualisierung ziehen und die
Kachelgröße im Bearbeiten-Modus anpassen.

Statuskachel (Ort, Karte und Name für die Doku verpixelt):

![Statuskachel](docs/statuskachel.png)

Beispiel einer Seite mit Statuskachel, einzelnen Variablen und Kartenvariable (verpixelt):

![Seite in der Kachel-Visualisierung](docs/visualisierung.png)

### 7. Übersichtskachel aller Uhren

Alle Uhren eines Kontos auf einer Karte: in der Instanz **„Xplora Cloud“** unter **„Übersichtskachel“** die Option
**„Instanz als Übersichtskachel aller Uhren“** einschalten (Design: Automatisch/Dunkel/Hell) und die Cloud-Instanz in die
Kachel-Visualisierung ziehen. Beim Einschalten holen die Uhren ihre Daten sofort, danach kommen sie mit jeder Aktualisierung
der Uhren – ohne zusätzliche Anfragen an Xplora.

* Karte (Karte/Satellit, „Alle zeigen“) mit je einem farbigen Punkt pro Uhr (Anfangsbuchstabe, Genauigkeitskreis) und dem Zuhause
* Legende unten: Name, Ort in der Statusfarbe (Zu Hause grün, zweiter Ort lila, unterwegs orange), Abstand, Ortungszeit und Alter, Akku-Ring
* Klick auf einen Punkt oder Legenden-Eintrag zoomt auf die Uhr, noch ein Klick zeigt wieder alle
* Punktfarbe je Uhr in der Uhren-Instanz: **„Punktfarbe in der Übersichtskachel“** (transparent = automatisch)

Übersichtskachel (Beispieldaten):

![Übersichtskachel](docs/uebersichtskachel.png)

## Fehlersuche

| Meldung | Ursache und Abhilfe |
| --- | --- |
| Anmeldung abgelehnt | E-Mail bzw. Telefonnummer (ohne führende 0, Vorwahl ohne +) und Passwort wie in der Eltern-App prüfen |
| Von Xplora gedrosselt | zu viele Anfragen; das Modul pausiert eine Stunde. Abfrageintervall verlängern |
| Konfigurator leer | Cloud-Instanz nicht aktiv – Schritt 3 |
| Standort veraltet | Uhr ohne Netz bzw. aus; „Ortung bei der Uhr anfordern“ oder „Neue Ortung anfordern“ einstellen |
| „Zu Hause“ stimmt nicht | Zuhause-Standort bzw. Radius prüfen; bei ungenauer Ortung (WLAN/Funkzelle) Radius vergrößern |

Details je Modul: [Xplora Cloud](XploraCloud/README.de.md), [Xplora Configurator](XploraConfigurator/README.de.md),
[Xplora Watch](XploraWatch/README.de.md).

## Spenden

Falls dir das Modul gefällt und du dich bedanken möchtest, freue ich mich über eine kleine Spende – völlig freiwillig, ohne Anspruch auf Gegenleistung oder Support.

[☕ Spenden via PayPal](https://www.paypal.com/donate/?hosted_button_id=ZKZCWLUTWKTCQ)

## Lizenz

Kostenlos für die private, nicht kommerzielle Nutzung: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Namensnennung, nicht kommerziell, Weitergabe unter gleichen Bedingungen). Gewerbliche Nutzung nur nach Absprache. Bereits veröffentlichte ältere Versionen bleiben unter der MIT-Lizenz.
