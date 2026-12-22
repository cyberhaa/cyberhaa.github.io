---
title: 'Stromzähler smart machen: Live-Verbrauch & Solar-Einspeisung in Home Assistant'
seoTitle: 'Stromzähler auslesen mit IR-Lesekopf in Home Assistant'
slug: smartmeter-hichi-in-homeassistant
date: '2025-08-11'
lastmod: '2026-12-20'
description: 'Stromzähler mit dem Hichi-IR-Lesekopf auslesen: PIN freischalten, USB-Passthrough in Unraid und Live-Verbrauch samt Einspeisung im Energiedashboard.'
summary: 'Stromzähler mit dem Hichi-IR-Lesekopf auslesen: PIN freischalten, USB-Passthrough in Unraid und Live-Verbrauch samt Einspeisung im Energiedashboard.'
categories:
- Smart Home
tags:
- Home Assistant
- Solar
- Smart Meter
alt: Home Assistant Energy Dashboard mit Solar-Einspeisung und Stromverbrauch
featureimagecaption: Energie Übersicht in Home Assistant
showTableOfContents: true
---

Wer eine Solaranlage auf dem Dach (oder ein Balkonkraftwerk am Geländer) hat, kennt das Problem: Die App des Wechselrichters zeigt zwar an, was *produziert* wird. Aber wie viel Strom zieht das Haus gerade wirklich? Und wie viel von meinem kostbaren Solarstrom verschenke ich gerade an den Netzbetreiber? Reale Winterwerte zum Vergleich findest du im Artikel [Balkonkraftwerk im Winter](/posts/balkonkraftwerk-im-winter/).

Um das herauszufinden, müssen wir direkt an die Quelle: Unseren Hauptstromzähler im Keller. 

In diesem Artikel zeige ich dir, wie ich meinen digitalen Stromzähler (Smart Meter) mit einem winzigen Lesekopf auslese und die Live-Daten direkt in Home Assistant hole. 

## Die Hardware: Hichi USB IR Lesekopf

<div class="img-right" markdown="1">
![Hichi USB IR Lesekopf am digitalen Stromzähler befestigt](smartmeter.jpg)
_USB Smartmeter am Zähler_
</div>

Moderne digitale Stromzähler haben auf der Vorderseite zwei kleine optische Dioden. Darüber funken sie im Sekundentakt per Infrarot den aktuellen Zählerstand und den Live-Verbrauch in die Welt hinaus. Man sieht das Blinken nicht mit dem bloßen Auge (halt mal die Handykamera davor!), aber man kann es auslesen.

Dafür habe ich mir den **[SmartMeterReader USB, IR Lesekopf (Optokopf - UART) *](https://amzn.to/4cnVF5N)** gekauft. 
Er kostet nicht viel, hat einen integrierten Magneten und "klebt" damit von ganz alleine exakt über der Infrarot-Schnittstelle des Zählers. 

*Hinweis: Es gibt den Hichi auch als WLAN-Version (mit ESP8266). Da mein [Unraid-Server](/posts/mini-pc-vs-pi-unraid-switch/) aber ohnehin direkt im Keller neben dem Zählerschrank steht, habe ich mich für die stabile USB-Variante entschieden. Kein WLAN-Abbruch, keine Verzögerung.*

Wenn dein Zähler weit vom Server entfernt hängt oder du eine andere Lösung suchst, hilft der [Vergleich der Möglichkeiten, einen Stromzähler in Home Assistant auszulesen](/posts/stromzaehler-auslesen-home-assistant-vergleich/).

## Schritt 1: Den Zähler freischalten (WICHTIG!)
Standardmäßig senden die Stromzähler in Deutschland aus Datenschutzgründen nur volle Kilowattstunden (kWh) und verstecken den genauen Live-Verbrauch. 

Damit der Zähler im Detail mit dir redet, brauchst du die **PIN deines Stromzählers**. 
1. Ruf bei deinem Netzbetreiber an (nicht dem Stromanbieter, sondern dem Betreiber der Leitungen vor Ort, z.B. Stadtwerke).
2. Sag, dass du die PIN für deinen Zähler (Zählernummer bereithalten) brauchst. Die schicken das meistens kostenlos per Post.
3. Wenn die PIN da ist, musst du sie mit einer Taschenlampe (!) in den Zähler blinken. Das genaue Vorgehen steht in der Anleitung deines Zählers. Aktivier dabei zwingend den Menüpunkt **"INFO"** oder **"InF"** auf "ON". Erst dann funkt der Zähler die Nachkommastellen und den Live-Verbrauch!

## Schritt 2: USB Passthrough in Unraid
Den USB-Stecker des Hichi stecken wir nun in unseren Server. Weil ich [Home Assistant als VM in Unraid](/posts/install-ha-vm/) laufen lasse, ist die Einbindung ein Kinderspiel:
Ich gehe in Unraid auf meine Home Assistant VM, klicke auf *Edit*, scrolle nach unten zu den USB-Geräten und setze den Haken bei dem Hichi-Stick (wird oft als *Silicon Labs CP2102* oder *CH340* erkannt). VM neu starten, fertig. 

## Schritt 3: Die Einbindung in Home Assistant
Die meisten Stromzähler in Deutschland sprechen die Sprache "SML" (Smart Message Language). Home Assistant hat dafür bereits eine fertige, offizielle Integration an Bord!

1. Geh in Home Assistant auf **Einstellungen -> Geräte & Dienste**.
2. Klick unten rechts auf **Integration hinzufügen** und such nach **EDL21**.
3. Als Pfad gibst du den USB-Port ein. Meistens ist das `/dev/ttyUSB0` oder `/dev/ttyUSB1`. 
4. Klick auf Absenden.

Das war's! Home Assistant legt nun automatisch die Sensoren an. Die wichtigsten für unser Energy Dashboard sind:
* **Zählerstand Bezug (meist 1.8.0):** Das ist der Strom, den du aus dem Netz kaufst.
* **Zählerstand Einspeisung (meist 2.8.0):** Das ist der Solarstrom, den du ins Netz fließen lässt.
* **Aktuelle Leistung (W):** Dein Live-Verbrauch im Haus (wird bei Überschuss durch Solar negativ!).

Wie du die drei Sensoren im Energy Dashboard richtig zuordnest und Kosten hinterlegst, steht in meiner Anleitung zum [Home Assistant Energiedashboard](/posts/home-assistant-energiedashboard-einrichten/).

## Fazit
Für rund 20 Euro und ein bisschen Taschenlampen-Geblinke im Keller hat man sein Energie-Management komplett im Griff. Mit diesen Sensoren im Home Assistant Energy Dashboard sehe ich jetzt auf den Cent genau, wann sich das Waschen lohnt und wie viel meiner Solar-Energie wirklich im Haus bleibt.

*Du willst auch deinen Netzwerk-Traffic im Griff haben? Dann schau dir an, wie du mit [AdGuard Home dein ganzes Netzwerk werbefrei machst](/posts/adguard-unbound/).*
