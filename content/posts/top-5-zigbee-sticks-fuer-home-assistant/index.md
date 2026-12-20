---
title: 'Zigbee-Sticks für Home Assistant: Mein Wechsel vom ConBee zum Sonoff'
seoTitle: Zigbee-Sticks für Home Assistant im Test
slug: top-5-zigbee-sticks-fuer-home-assistant
date: '2025-02-19'
lastmod: '2026-12-19'
description: ConBee II, Sonoff ZBDongle-P oder SkyConnect? Mein ehrlicher Vergleich der besten Zigbee-Sticks für Home Assistant und Zigbee2MQTT – mit Kauftipps.
summary: ConBee II, Sonoff ZBDongle-P oder SkyConnect? Mein ehrlicher Vergleich der besten Zigbee-Sticks für Home Assistant und Zigbee2MQTT – mit Kauftipps.
categories:
- Smart Home
tags:
- Zigbee
- Home Assistant
- Zigbee2MQTT
showTableOfContents: true
faq:
- q: Welcher Zigbee-Stick ist der beste für Zigbee2MQTT?
  a: Für mich der Sonoff ZBDongle-P mit CC2652P-Chip. Er lief mit Zigbee2MQTT seit Tag 1 absolut stabil und hat dank externer Antenne eine super Reichweite – selbst durch zwei Wände.
- q: Reicht der ConBee II für Home Assistant?
  a: Für deCONZ oder ZHA ja, da ist er ein solider Klassiker. In Kombination mit Zigbee2MQTT hatte ich dagegen immer wieder mit Verbindungsabbrüchen zu kämpfen.
- q: Brauche ich ein USB-Verlängerungskabel für den Zigbee-Stick?
  a: Unbedingt. USB-3.0-Ports stören das 2,4-GHz-Signal teils massiv. Ein rund 1 Meter langes USB-Verlängerungskabel zwischen Server und Stick löst das Problem meist sofort.
- q: Was ist der Unterschied zwischen Sonoff ZBDongle-P und -E?
  a: Der P nutzt den CC2652P, der E den EFR32MG21. Für Zigbee2MQTT nimmst du die P-Version; der E lässt sich später gut als Router oder für Thread nutzen.
- q: Kann ich mehrere Zigbee-Netze parallel betreiben?
  a: Ja, Home Assistant verwaltet auch mehrere Koordinatoren. Achte darauf, dass die Netze unterschiedliche Zigbee-Kanäle nutzen, damit sie sich nicht gegenseitig stören.
cardImage: true
---
Wer sein Smart Home ernst nimmt, wirft die ganzen proprietären Hubs von Philips Hue, IKEA oder Aqara früher oder später genervt raus. Das Ziel ist klar: **Ein einziger Zigbee-Stick am Home-Assistant-Server**, der alle Geräte zentral und lokal steuert. Das spart nicht nur Strom und Steckdosen, sondern reduziert auch die Verzögerung beim Schalten extrem.

Aber welchen Stick soll man nehmen? Diese Frage hat mich am Anfang auch beschäftigt – und mich erstmal Geld und Nerven gekostet. Hier sind meine Erfahrungen mit den gängigsten Zigbee-Koordinatoren.

## Die Kandidaten im Überblick

| Stick | Chip | Gute Wahl für | Mein Urteil |
|-------|------|---------------|-------------|
| ConBee II | CC2531 (deCONZ) | deCONZ, ZHA | Klassiker, bei mir mit Z2M zu instabil |
| Sonoff ZBDongle-P | CC2652P | Zigbee2MQTT, ZHA | Meine klare Empfehlung für Z2M |
| Home Assistant SkyConnect | EFR32MG21 | ZHA, Zigbee + Thread | Plug-and-Play, für Z2M weniger meine Wahl |
| Sonoff ZBDongle-E | EFR32MG21 | ZHA, Thread | Günstiger SkyConnect-Bruder, gut als Router |

## Mein holpriger Start: Der Phoscon ConBee II
Ich hatte anfangs den [ConBee II *](https://amzn.to/3OmtdHn) von Dresden Elektronik im Einsatz. Das ist eigentlich ein echter Klassiker und läuft mit der hauseigenen "deCONZ"-Software auch ziemlich einsteigerfreundlich. 

Mein Problem fing aber an, als ich tiefer in die Materie einsteigen und zu **Zigbee2MQTT (Z2M)** wechseln wollte. Z2M ist für mich die absolute Pflicht-Software, weil sie gefühlt jedes noch so exotische China-Gadget sofort unterstützt – warum ich [Z2M klar vor ZHA](/posts/zigbee2mqtt-vs-zha-vergleich/) sehe, habe ich separat aufgeschrieben. Leider hat der ConBee in Kombination mit Z2M bei mir immer wieder rumgezickt. Es gab Verbindungsabbrüche und das Netzwerk lief einfach nicht rund. Er kocht da leider hardwareseitig etwas sein eigenes Süppchen.

## Die Erlösung: Sonoff ZBDongle-P
Nach etlichen Frust-Momenten habe ich den ConBee in Rente geschickt und mir den [Sonoff Zigbee 3.0 USB Dongle Plus (P-Version) *](https://amzn.to/40opU4Z) gekauft. Das "P" steht hier für den verbauten Texas Instruments Chip (CC2652P).

Was soll ich sagen? Das war die beste Entscheidung für mein Setup. 
Der Stick ist quasi die inoffizielle Referenz-Hardware für Zigbee2MQTT. Ich habe ihn eingesteckt, das Backup eingespielt und seit Tag 1 läuft das Netzwerk absolut fehlerfrei. Durch die externe Antenne ist die Reichweite zudem gigantisch – selbst Sensoren durch zwei Wände hindurch haben einen super Empfang. Und das Beste: Er kostet meistens nur die Hälfte von dem, was man für einen ConBee hinblättert.

*Tipp: Wie du den Sonoff-Stick per USB Passthrough in eine Unraid-VM durchreichst, zeige ich dir in meinem [Tutorial zur Home Assistant VM](/posts/install-ha-vm/).*

## Was ist mit dem offiziellen SkyConnect?
Oft wird auch der [Home Assistant SkyConnect *](https://amzn.to/4rub4WP) empfohlen, der direkt von den Home-Assistant-Machern kommt. 

Der Stick ist cool, weil er "Multiprotokoll-fähig" ist, also neben Zigbee auch das neue Matter/Thread sprechen kann. Wer die Standard-Integration **ZHA** in Home Assistant nutzt, bekommt hier echtes Plug-and-Play. Wenn du aber (wie ich) auf Zigbee2MQTT setzt, fährst du mit dem Sonoff-Stick aktuell noch stabiler.

## Es gibt noch einen "Sonoff E" – aufpassen!
Kleiner Hinweis beim Kauf: Es gibt vom Platzhirsch auch noch eine E-Version, den [Sonoff ZBDongle-E *](https://amzn.to/4tLjdrd). Der sieht fast identisch aus, hat aber den gleichen Chip wie der SkyConnect verbaut. Er ist oft ein paar Euro günstiger, aber mein Rat bleibt: Greif für Z2M zur **P-Version**. Den "E" kann man sich später super als Repeater (Router) ins Haus legen, um das Signal zu verstärken.

---

## Mein Fazit & Ein wichtiger Setup-Tipp
Wenn du dein Smart Home aufbaust und Home Assistant mit Zigbee2MQTT nutzen willst, mach nicht den gleichen Fehler wie ich am Anfang. Kauf dir direkt den **[Sonoff Dongle-P *](https://amzn.to/40opU4Z)**.

**Ganz wichtig:** Bestell dir unbedingt ein [kurzes USB-Verlängerungskabel *](https://amzn.to/3OmtkCN) (ca. 1 Meter) dazu! Steck den Stick niemals direkt in den USB-Port deines Raspberry Pi oder Mini-PCs. Die USB 3.0 Anschlüsse strahlen extrem stark ab und stören das 2,4 GHz Zigbee-Signal massiv. Mit dem Kabel dazwischen hast du sofort ein bombenfestes Netzwerk.

## Häufige Fragen

{{< faq >}}
