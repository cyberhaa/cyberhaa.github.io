---
title: 'Elegoo Neptune 4 Einsteiger-Guide: Vom Auspacken zum ersten Druck in 30 Minuten'
seoTitle: 'Elegoo Neptune 4: Einsteiger-Guide'
slug: elegoo-neptune-4-einsteiger-guide
date: '2025-11-02'
lastmod: '2026-12-19'
description: 'Elegoo Neptune 4 einrichten: Vom Auspacken über Auto-Leveling, Z-Offset und Slicer bis zum ersten erfolgreichen 3D-Druck – Schritt für Schritt erklärt.'
summary: 'Elegoo Neptune 4 einrichten: Vom Auspacken über Auto-Leveling, Z-Offset und Slicer bis zum ersten erfolgreichen 3D-Druck – Schritt für Schritt erklärt.'
alt: 'Elegoo Neptune 4 3D-Drucker beim ersten Druck'
categories:
- 3D-Druck
tags:
- 3D-Druck
- Neptune 4
- Klipper
showTableOfContents: true
faq:
- q: Wie lange dauert die Einrichtung des Elegoo Neptune 4?
  a: Vom Auspacken bis zum ersten Benchy schaffst du es in etwa 30 Minuten, wenn du die Schritte der Reihe nach durchgehst und nicht an den Werkseinstellungen drehst.
- q: Welchen Slicer nutze ich für den Neptune 4?
  a: 'Ich empfehle OrcaSlicer: kostenlos, Open Source und mit fertigen Profilen für den Neptune 4. Cura funktioniert auch, erfordert aber mehr Einrichtung.'
- q: Warum haftet der erste Layer nicht?
  a: Meistens ist der Z-Offset zu hoch, das Bett nicht fettfrei oder die Betttemperatur zu niedrig. Geh in 0,05-mm-Schritten näher ans Bett und reinige die Platte mit Isopropanol.
- q: Kann ich mit dem Neptune 4 PETG drucken?
  a: Ja, das beheizte Bett reicht dafür aus. Für Outdoor-Projekte würde ich statt PLA zu PETG oder ASA greifen – mehr dazu in meinem Filament-Vergleich.
- q: Brauche ich Klipper-Erfahrung für den Neptune 4?
  a: Nein. Klipper ist ab Werk installiert und über den Touchscreen bedienbar. Mit der Konfiguration im Webinterface beschäftigst du dich erst, wenn du den Drucker tunen willst.
cardImage: true
---
Du hast dir einen [Elegoo Neptune 4 *](https://amzn.to/4uA3fjG) bestellt und der Karton steht vor dir. Und jetzt? YouTube-Videos zum Thema sind entweder 45 Minuten lang oder setzen voraus, dass du schon weißt was "Z-Offset" und "Flow Rate" bedeuten.

Hier ist die Kurzversion: Vom Auspacken bis zum ersten fertigen Druck in 30 Minuten. Ohne Vorwissen, ohne Frust.

## Schritt 1: Zusammenbauen (10 Minuten)

Der Neptune 4 kommt zu 90% vormontiert. Du musst nur:
1. **Oberen Rahmen** (mit dem Druckkopf) auf den unteren schrauben (4 Schrauben)
2. **Bildschirm** anschrauben (2 Schrauben)
3. **Kabel verbinden** (3 Stecker, alle unterschiedlich groß, kann man nicht falsch machen)
4. **Filament-Halter** oben draufstecken

Werkzeug liegt bei. Das Ganze dauert nur 10 Minuten, wenn man nicht jeden Schritt dreimal in der Anleitung nachliest.

## Schritt 2: Erster Start und Auto-Leveling

Strom rein, einschalten. Der Neptune 4 hat Klipper vorinstalliert. Das ist die schnelle Firmware, die auch teure Drucker nutzen. Du musst dich damit aber erstmal nicht beschäftigen.

**Auto-Leveling starten:**
1. Am Touchscreen: **Vorbereiten → Auto-Leveling**
2. Der Drucker fährt 25-36 Punkte auf dem Bett ab und misst den Abstand
3. Dauert 2-3 Minuten, danach ist das Bett kalibriert

Das musst du nur einmal machen (und nach jedem Umstellen des Druckers wiederholen).

## Schritt 3: Z-Offset einstellen

Das ist der einzige Schritt, der etwas Fingerspitzengefühl braucht. Der Z-Offset bestimmt, wie nah die Düse am Bett ist beim ersten Layer.

1. **Vorbereiten → Z-Offset**
2. Der Druckkopf fährt in die Mitte
3. Schieb ein Blatt Papier zwischen Düse und Bett
4. Dreh am Rad (am Bildschirm) bis das Papier gerade noch so durchziehbar ist, mit leichtem Widerstand
5. Speichern

**Zu weit weg:** Filament haftet nicht, erster Layer löst sich
**Zu nah:** Düse kratzt übers Bett, Filament wird plattgedrückt

Im Zweifel lieber etwas zu nah als zu weit weg. Du kannst den Wert jederzeit in 0.05mm-Schritten anpassen.

## Schritt 4: Filament einlegen

1. [PLA Filament *](https://amzn.to/4e5fuim) auf den Halter stecken
2. Ende des Filaments schräg abschneiden (damit es besser in den Einzug gleitet)
3. Am Touchscreen: **Vorbereiten → Filament → Laden**
4. Filament in den Einzug schieben bis der Motor es greift
5. Warten bis sauberes Filament aus der Düse kommt

Wenn es nicht sofort kommt: Düse muss erst aufheizen (190-200°C für PLA). Der Drucker macht das automatisch.

## Schritt 5: Erste Datei drucken

Auf der mitgelieferten SD-Karte sind Test-Dateien. Steck sie ein und wähle am Bildschirm eine aus. Ich empfehle den **Benchy** (das kleine Boot). Das ist der Standard-Testdruck der Welt.

1. SD-Karte einstecken
2. **Drucken → SD-Karte → benchy.gcode** auswählen
3. Start drücken
4. Zuschauen wie der Drucker loslegt

Der Benchy dauert je nach Einstellung 15-25 Minuten auf dem Neptune 4 (der ist schnell dank Klipper). Wenn der erste Layer sauber haftet und nicht abblättert, ist alles richtig eingestellt.

## Schritt 6: Eigene Modelle drucken (Slicer einrichten)

Für eigene Modelle brauchst du einen **Slicer**. Das ist die Software, die 3D-Modelle (STL-Dateien) in Druckanweisungen (G-Code) umwandelt.

**Meine Empfehlung: OrcaSlicer** (kostenlos, Open Source)
1. [OrcaSlicer herunterladen](https://github.com/SoftFever/OrcaSlicer/releases)
2. Beim ersten Start: Drucker auswählen → Elegoo Neptune 4 (ist voreingestellt)
3. STL-Datei reinziehen → "Slice" klicken → auf SD-Karte speichern → drucken

Die Standard-Profile von OrcaSlicer für den Neptune 4 funktionieren sofort gut. Feintuning kommt später. Wenn du die Datei lieber direkt per WLAN an den Drucker schickst, statt jedes Mal die SD-Karte hin und her zu tragen, zeige ich dir das in [Direkt drucken mit OrcaSlicer](/posts/orcaslicer-neptune-4-direkt-drucken/).

## Häufige Probleme am Anfang

**Erster Layer haftet nicht:**
- Z-Offset zu hoch → näher ans Bett (0.05mm Schritte)
- Bett nicht sauber → mit [Isopropanol *](https://link.amazon/B09cUgiEr) abwischen
- Bett-Temperatur zu niedrig → 60°C für PLA

**Filament kommt nicht aus der Düse:**
- Düse nicht heiß genug → mindestens 200°C für PLA
- Verstopfung → "Filament entladen" und neu laden
- Bowden-Schlauch nicht richtig eingesteckt

**Druck löst sich nach ein paar Layern:**
- Bett-Haftung verbessern: Brim aktivieren im Slicer
- Zugluft vermeiden (Fenster zu, keine Klimaanlage auf den Drucker richten)

## Was kommt danach?

Wenn der erste Benchy sauber aussieht, bist du bereit für echte Projekte:
- [USB-Kamera montieren](/posts/neptune-4-usb-kamera/) um Drucke remote zu überwachen
- [PETG für Outdoor-Projekte](/posts/petg-pla-asa-filament-vergleich-outdoor/) ausprobieren
- [Upgrades die sich lohnen](/posts/3d-drucker-upgrades-die-sich-lohnen/) (PEI-Platte, Capricorn-Schlauch)
- [Landroid-Räder drucken](/posts/worx-landroid-tuning-3d-druck-home-assistant/) als erstes "echtes" Projekt
- [Kaffeemaschinen-Teile reparieren](/posts/siemens-eq6-3d-druck-ersatzteile/) statt neu kaufen

## Fazit

Der Neptune 4 ist ein verdammt guter Einsteiger-Drucker. Klipper ab Werk, schnell, und die Druckqualität stimmt ohne stundenlange Kalibrierung. Die 30 Minuten vom Auspacken bis zum ersten Druck sind realistisch, wenn du nicht anfängst, an Einstellungen rumzudrehen, die du noch nicht verstehst.

Mein Rat: Druck erstmal 5-10 Sachen mit den Standard-Settings. Lern den Drucker kennen. Und dann fang an zu optimieren.

## Häufige Fragen

{{< faq >}}
