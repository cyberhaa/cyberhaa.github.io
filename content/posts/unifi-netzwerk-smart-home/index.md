---
title: 'UniFi Netzwerk fürs Smart Home: Mein Setup mit Dream Router und U6+'
seoTitle: 'UniFi VLANs fürs Smart Home: IoT-Netz einrichten'
slug: unifi-netzwerk-smart-home
date: '2026-05-24'
lastmod: '2026-05-28'
description: 'UniFi im Smart Home: IoT-Geräte per VLAN vom Heimnetz trennen, mit Dream Router, U6+ und Flex Mini. Mein Setup, die Einstellungen und die Kosten.'
summary: 'UniFi im Smart Home: IoT-Geräte per VLAN vom Heimnetz trennen, mit Dream Router, U6+ und Flex Mini. Mein Setup, die Einstellungen und die Kosten.'
categories:
- Server und Netzwerk
tags:
- UniFi
- Home Assistant
- Sicherheit
alt: UniFi Dream Router und Netzwerkkomponenten im Einsatz
featureimagecaption: Mein UniFi-Setup im Flur
showTableOfContents: true
---

Wer 50+ Smart-Home-Geräte im Netzwerk hat, merkt irgendwann: Die Fritz!Box stößt an ihre Grenzen. Nicht unbedingt bei der Geschwindigkeit, sondern bei der Kontrolle. Welches Gerät funkt wohin? Warum hängt sich der Zigbee-Hub auf, wenn die Kids Netflix streamen? Und warum sieht die billige China-Kamera mein ganzes Netzwerk?

Ich bin vor einer Weile auf **Ubiquiti UniFi** umgestiegen und bereue nichts. Hier ist mein Setup und warum es für ein Smart Home so viel besser funktioniert als eine Consumer-Box.

## Warum UniFi?

UniFi ist ein System aus einzelnen Komponenten, kein einzelner Router. Du kaufst dir die Komponenten, die du brauchst, und steuerst alles über eine zentrale Software (den UniFi Controller). Der läuft bei mir als Docker-Container auf meinem [Unraid-Server](/posts/mini-pc-vs-pi-unraid-switch/).

Die wichtigsten Features für Smart Homes:
- **VLANs:** Du kannst dein Netzwerk in getrennte Bereiche aufteilen. IoT-Geräte kommen in ein eigenes VLAN und sehen deine PCs und NAS nicht.
- **Mehrere SSIDs:** Ein WLAN für die Familie, eins für Gäste, eins für IoT, alles über die gleichen Access Points.
- **Zentrale Verwaltung:** Alle Geräte, Firewall-Regeln und Traffic-Statistiken an einem Ort.
- **PoE:** Access Points werden über das Netzwerkkabel mit Strom versorgt. Kein extra Netzteil nötig.

## Mein Setup

### Der Kern: UniFi Dream Router
Der [UniFi Dream Router *](https://amzn.to/4dLfN0m) ist mein Einstiegspunkt ins Netzwerk. Er vereint Router, Switch, WiFi 6 Access Point und den UniFi Controller in einem Gerät. Für die meisten Wohnungen reicht der alleine schon aus.

Bei mir steht er im Flur und versorgt Erdgeschoss und Keller. Für den ersten Stock und den Garten habe ich zusätzliche Access Points.

### Access Points: U6+ für drinnen, U6 Mesh für draußen
Im Obergeschoss hängt ein [UniFi U6+ *](https://amzn.to/3S3r593) an der Decke. Der versorgt Schlafzimmer, Bad und Kinderzimmer mit stabilem WiFi 6. Für den Garten (Landroid, Outdoor-Kameras) habe ich einen [U6 Mesh *](https://amzn.to/43BT1mZ) unter dem Dachüberstand montiert.

### Switch: Flex Mini wo nötig
Am Schreibtisch und im Netzwerkschrank stecken [UniFi Flex Mini Switches *](https://amzn.to/4tUm5kn). Die sind winzig, lautlos und werden per USB-C mit Strom versorgt. Praktisch für Stellen, wo man mehrere Geräte per Kabel anbinden will.

## VLANs: IoT-Geräte einsperren

Das ist der eigentliche Grund, warum ich UniFi nutze. Mein Netzwerk ist in drei VLANs aufgeteilt:

| VLAN | Zweck | Geräte |
|------|-------|--------|
| Standard (1) | Familie | Laptops, Handys, NAS |
| IoT (20) | Smart Home | Zigbee-Bridge, Shellys, Kameras, Saugroboter |
| Gast (30) | Besucher | Gäste-WLAN, kein Zugriff auf lokale Geräte |

Die Firewall-Regeln sind simpel:
- IoT-Geräte dürfen **nicht** ins Standard-Netzwerk (können also nicht auf mein NAS oder meine PCs zugreifen)
- Home Assistant (im Standard-VLAN) darf **ins** IoT-VLAN (um die Geräte zu steuern)
- Gäste dürfen nur ins Internet, sonst nichts

So kann die billige China-Kamera zwar ins Internet (für Firmware-Updates), aber sie sieht mein NAS mit den Familienfotos nicht. Und wenn ein IoT-Gerät gehackt wird, ist der Schaden begrenzt. Die Einrichtung Schritt für Schritt steht im Artikel [UniFi VLAN fürs Smart Home einrichten](/posts/unifi-vlan-iot-smart-home-einrichten/).

## UniFi + Home Assistant

Home Assistant erkennt UniFi-Geräte automatisch über die eingebaute **UniFi Network Integration**. Damit bekommst du:
- **Anwesenheitserkennung:** HA weiß, welche Handys im WLAN sind → wer ist zu Hause?
- **Geräte-Tracking:** Wann hat sich welches Gerät zuletzt verbunden?
- **Bandbreiten-Monitoring:** Welches Gerät frisst gerade das meiste Internet?

Die Anwesenheitserkennung nutze ich für Automatisierungen: Licht aus wenn niemand da ist, Heizung runter, [Landroid starten](/posts/worx-landroid-tuning-3d-druck-home-assistant/).

## Was kostet der Spaß?

UniFi ist nicht billig, aber auch nicht so teuer wie viele denken:
- Dream Router: ~200€
- U6+ Access Point: ~100€
- Flex Mini Switch: ~30€

Für ein Einfamilienhaus mit gutem WLAN überall (inkl. Garten) landest du bei ca. 400-500€. Das klingt nach viel, aber eine Fritz!Box 7590 AX kostet auch schon 250€, kann aber kein VLAN.

## Fazit

Wenn du mehr als eine Handvoll Smart-Home-Geräte hast und dir Sicherheit wichtig ist, führt an einem vernünftigen Netzwerk kein Weg vorbei. UniFi gibt dir die Kontrolle, die eine Consumer-Box einfach nicht bieten kann. Und das zentrale Management über den Controller (der bei mir auf [Unraid als Docker](/posts/mini-pc-vs-pi-unraid-switch/) läuft) macht das Ganze erstaunlich pflegeleicht.

*Für werbefreies Internet im ganzen Netzwerk schau dir meinen Artikel zu [AdGuard Home auf Unraid](/posts/adguard-unbound/) an. Das ergänzt sich gut mit den UniFi VLANs.*
