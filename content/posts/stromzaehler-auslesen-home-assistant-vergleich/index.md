---
title: 'Stromzähler in Home Assistant auslesen: IR-Lesekopf, IOmeter und Shelly im Vergleich'
seoTitle: 'Stromzähler auslesen in Home Assistant: Lösungen im Vergleich'
slug: stromzaehler-auslesen-home-assistant-vergleich
date: '2026-12-22'
lastmod: '2026-12-22'
description: 'Stromzähler in Home Assistant auslesen: IR-Lesekopf (USB oder WLAN), IOmeter, Shelly und Ferraris-Sensor im Vergleich. Was passt zu welchem Zähler, was kostet Aufwand.'
summary: 'Stromzähler in Home Assistant auslesen: IR-Lesekopf (USB oder WLAN), IOmeter, Shelly und Ferraris-Sensor im Vergleich. Was passt zu welchem Zähler, was kostet Aufwand.'
categories:
- Smart Home
tags:
- Home Assistant
- Smart Meter
- Solar
alt: 'Digitaler Stromzähler mit Infrarot-Schnittstelle, daneben ein Lesekopf und Home Assistant Energiedashboard'
showTableOfContents: true
cardImage: true
faq:
- q: 'Kann ich jeden Stromzähler in Home Assistant auslesen?'
  a: 'Nein. Digitale Zähler mit Infrarot-Schnittstelle (moderne Messeinrichtung) lassen sich per Lesekopf oder IOmeter auslesen. Ältere Ferraris-Zähler mit Drehscheibe brauchen einen Reflexionssensor, der die Umdrehungen zählt. Als Ausweg bleibt eine Strommessung mit Klemmen im Zählerschrank, etwa mit dem Shelly 3EM.'
- q: 'Brauche ich die PIN vom Netzbetreiber?'
  a: 'Bei den meisten digitalen Zählern ja, wenn du den momentanen Verbrauch sehen willst. Ohne PIN liefert der Zähler nur den Zählerstand in vollen Kilowattstunden. Die PIN bekommst du beim Netzbetreiber, meist kostenlos.'
- q: 'Sind die Werte so genau wie beim Netzbetreiber?'
  a: 'Beim Auslesen der Infrarot-Schnittstelle bekommst du die Werte des Zählers selbst. Eine Klemmenmessung wie beim Shelly 3EM ist dagegen eine eigene Messung und weicht leicht ab. Für die Abrechnung zählt immer der Zähler des Messstellenbetreibers.'
- q: 'Muss ein Elektriker die Lösung einbauen?'
  a: 'Ein Lesekopf oder IOmeter wird nur auf die Schnittstelle geklebt oder aufgesetzt, dafür brauchst du keinen Elektriker. Eine Klemmenmessung greift im Zählerschrank in die Installation ein. Das gehört in die Hände einer Elektrofachkraft.'
---

Ohne den Verbrauch am Hauptzähler bleibt jedes Energie-Dashboard unvollständig. Du siehst, was die Solaranlage liefert, aber nicht, was das Haus gerade zieht und was ins Netz fließt. Dafür gibt es mehrere Wege. Sie unterscheiden sich vor allem darin, wie viel Aufwand sie machen, welchen Zähler sie brauchen und ob sie lokal laufen.

Ich lese meinen Zähler mit einem USB-Lesekopf aus. Die Schritte dafür stehen im Artikel [Stromzähler smart machen mit Hichi](/posts/smartmeter-hichi-in-homeassistant/). Die anderen Lösungen habe ich nicht selbst im Einsatz. Ich beschreibe sie nach den Angaben der Hersteller und der Home-Assistant-Dokumentation, damit du die Unterschiede vor dem Kauf siehst.

## Kurzvergleich

| Lösung | Passt zu | Einbau | Anbindung | Kosten |
|--------|----------|--------|-----------|--------|
| IR-Lesekopf USB | Digitaler Zähler mit IR-Schnittstelle | aufkleben, kein Elektriker | Kabel zum Server (EDL21) | niedrig |
| IR-Lesekopf WLAN (ESP) | Digitaler Zähler mit IR-Schnittstelle | aufkleben, kein Elektriker | WLAN, MQTT oder ESPHome | niedrig |
| IOmeter | Digitaler Zähler, den der Hersteller listet | aufsetzen, kein Elektriker | Funk zur Bridge, lokal per HTTP | höher |
| Shelly 3EM (Klemmen) | jeder Zähler | im Zählerschrank, Elektriker | WLAN | mittel |
| Reflexionssensor | Ferraris-Zähler mit Drehscheibe | aufkleben | ESP, MQTT | niedrig |

Die Kosten sind grob eingeordnet, aktuelle Preise findest du beim Händler.

## IR-Lesekopf mit USB

Das ist meine Lösung. Der Lesekopf sitzt per Magnet auf der Infrarot-Schnittstelle und liefert die Daten im SML-Format. Home Assistant versteht sie über die Integration EDL21. Das Gerät kostet wenig und läuft stabil, solange der Server in Kabelreichweite zum Zähler steht. Bei mir steht Unraid neben dem Zählerschrank, deshalb war das einfach. Die Voraussetzung ist ein Home Assistant mit USB-Zugriff, wie bei der [VM auf Unraid](/posts/install-ha-vm/).

Wenn der Zähler weit vom Server entfernt hängt, kannst du den Lesekopf an einen kleinen Rechner in der Nähe stecken und die serielle Verbindung per `ser2net` über das Netzwerk weiterreichen. Home Assistant nimmt dann statt des USB-Pfads eine Adresse wie `socket://<IP>:2001`. Die EDL21-Dokumentation beschreibt das mit Beispielkonfiguration. Ein langes USB-Kabel geht natürlich auch.

Vorab brauchst du bei den meisten Zählern die PIN vom Netzbetreiber, um den Modus "InF" einzuschalten. Erst dann liefert der Zähler den aktuellen Verbrauch. Die Schritte stehen im [Artikel zum Hichi-Lesekopf](/posts/smartmeter-hichi-in-homeassistant/) und in der [EDL21-Dokumentation](https://www.home-assistant.io/integrations/edl21/), die auch eine Liste getesteter Zähler enthält.

## IR-Lesekopf mit WLAN

Es gibt den gleichen Lesekopf mit ESP-Chip. Er funkt die Daten per WLAN, zum Beispiel über Tasmota oder ESPHome. Damit liegt der Zähler beliebig weit vom Server entfernt. Dafür hängt die Verbindung am WLAN, und du musst die Firmware einrichten. Wenn du ESPHome schon nutzt, kennst du den Ablauf aus dem Artikel [ESPHome für Einsteiger](/posts/esphome-sensoren-einsteiger/).

## IOmeter

Der IOmeter besteht aus einem Core, den du auf die Schnittstelle setzt, und einer Bridge, die ins WLAN kommt. Der Core sendet seine Daten per Funk an die Bridge. Home Assistant liest die Bridge über die lokale HTTP-Schnittstelle. Dafür gibt es seit Home Assistant 2025.3 eine eigene [IOmeter-Integration](https://www.home-assistant.io/integrations/iometer/). Sie fragt die Bridge alle zehn Sekunden ab und liefert unter anderem Leistung, Bezug, Einspeisung und den Akkustand des Cores. Die Dokumentation empfiehlt USB-C-Strom für den Core statt Batterien.

Das spart die Bastelarbeit und das Kabel zum Server. Er kostet mehr als ein Lesekopf, und er läuft nur an Zählern, die der Hersteller als kompatibel listet. Prüfe die Liste vor dem Kauf. Core und Bridge brauchen außerdem eine ausreichend neue Firmware, damit Home Assistant sie nutzen kann.

## Shelly 3EM mit Klemmen

Hier misst der Shelly den Strom mit Klemmen an den Leitungen im Zählerschrank. Er funktioniert mit jedem Zähler, auch mit alten Ferraris-Zählern, und braucht keine PIN. Die Werte sind aber eine eigene Messung und nicht die des Netzbetreibers. Wer Solar hat, muss Bezug und Einspeisung in Home Assistant oft zusätzlich verrechnen, damit das Energiedashboard stimmt. Der Einbau gehört wegen der Arbeit am Zählerschrank zu einer Elektrofachkraft.

## Reflexionssensor für Ferraris-Zähler

Alte Zähler mit Drehscheibe haben keine Schnittstelle. Ein Reflexionssensor zählt die Umdrehungen der roten Markierung, daraus berechnest du den Verbrauch. Das funktioniert, braucht aber eine saubere Einstellung der Impulse pro kWh. Es ist die Lösung für den, der noch keinen digitalen Zähler hat.

## Welche Lösung passt zu dir?

![Entscheidungshilfe: Welche Lösung zu welchem Stromzähler passt](entscheidungshilfe.svg)

- Digitaler Zähler und Server in der Nähe: der USB-Lesekopf. Günstig und stabil.
- Digitaler Zähler, aber weit weg vom Server: der Lesekopf mit `ser2net` oder mit WLAN (Tasmota, ESPHome).
- Ohne Bastelei und ohne Kabel: der IOmeter, wenn dein Zähler kompatibel ist.
- Alter Zähler oder einzelne Stromkreise messen: der Shelly 3EM, eingebaut von einer Elektrofachkraft.
- Ferraris-Zähler mit Drehscheibe: der Reflexionssensor.

Bei allen Lösungen musst du die Werte danach im Energiedashboard zuordnen. Das erkläre ich im Artikel [Home Assistant Energiedashboard einrichten](/posts/home-assistant-energiedashboard-einrichten/). Wie du mit den Daten Strom sparst, steht in [Strom sparen mit Home Assistant](/posts/strom-sparen-home-assistant/).
