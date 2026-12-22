---
title: 'UniFi VLAN für Smart Home einrichten: IoT-Geräte vom Heimnetz trennen'
seoTitle: 'UniFi VLAN fürs Smart Home einrichten: Schritt für Schritt'
slug: unifi-vlan-iot-smart-home-einrichten
date: '2026-12-22'
lastmod: '2026-12-22'
description: 'UniFi VLAN für Smart Home einrichten: IoT-Netz anlegen, eigene SSID, Firewall-Regeln und was bei Home Assistant über VLAN-Grenzen hinweg nicht mehr von selbst klappt.'
summary: 'UniFi VLAN für Smart Home einrichten: IoT-Netz anlegen, eigene SSID, Firewall-Regeln und was bei Home Assistant über VLAN-Grenzen hinweg nicht mehr von selbst klappt.'
categories:
- Server und Netzwerk
tags:
- UniFi
- Home Assistant
- Sicherheit
alt: 'UniFi-Oberfläche mit den Netzwerken Standard, IoT und Gast'
showTableOfContents: true
cardImage: true
faq:
- q: 'Brauche ich für ein IoT-VLAN zwingend UniFi?'
  a: 'Nein. VLANs gehen auch mit anderen Routern und managebaren Switches, zum Beispiel mit OPNsense oder einer Fritz!Box mit Gastnetz als einfache Variante. UniFi macht es nur besonders bequem, weil Netzwerk, WLAN und Firewall in einer Oberfläche liegen.'
- q: 'Warum findet Home Assistant meine Geräte nach dem Umzug ins IoT-VLAN nicht mehr?'
  a: 'Viele Integrationen suchen per Broadcast oder mDNS im eigenen Netz. Beides endet an der VLAN-Grenze. Entweder aktivierst du mDNS-Weiterleitung für beide Netze, oder du trägst die Geräte mit ihrer festen IP-Adresse ein.'
- q: 'Verliere ich durch ein VLAN Geschwindigkeit?'
  a: 'Im Alltag nicht. Der Router trennt die Netze, aber der Datenverkehr zwischen Gerät und Internet bleibt gleich schnell. Nur der Verkehr zwischen zwei VLANs läuft über den Router, bei Smart-Home-Daten ist das unbedeutend.'
- q: 'Gehören Zigbee-Geräte ins IoT-VLAN?'
  a: 'Zigbee-Geräte hängen nicht im WLAN, sondern am Koordinator. Ins IoT-VLAN gehört nur der Stick oder die Bridge selbst, wenn sie per Netzwerk angebunden ist. Die einzelnen Sensoren sind davon nicht betroffen.'
---

Ein Smart Home besteht schnell aus 50 und mehr Geräten im WLAN: Steckdosen, Kameras, Saugroboter, Lampen. Viele davon bekommen kaum Updates und reden mit Servern, die du nicht kennst. Wenn so ein Gerät im selben Netz hängt wie dein NAS und die Familienrechner, ist ein einziges unsicheres Gerät ein Einfallstor.

Die Lösung ist ein eigenes Netz für diese Geräte. In diesem Artikel richte ich mit UniFi ein IoT-VLAN ein, lege ein eigenes WLAN dafür an und setze die Firewall-Regeln so, dass Home Assistant weiter alles steuern kann. Mein Gesamtsetup mit Dream Router und Access Points beschreibe ich im Artikel [UniFi Netzwerk fürs Smart Home](/posts/unifi-netzwerk-smart-home/). Hier geht es nur um die VLAN-Einrichtung.

## Was ein VLAN hier leistet

![VLAN-Schema: Standard-, IoT- und Gastnetz hinter einem UniFi-Gateway](vlan-schema.svg)

Ein VLAN teilt dein physisches Netz in getrennte logische Netze auf. Geräte in unterschiedlichen VLANs sehen sich nicht, solange der Router es nicht ausdrücklich erlaubt. Ich nutze drei Netze:

| VLAN | Zweck | Beispiele |
|------|-------|-----------|
| Standard (1) | Familie | Laptops, Handys, NAS, Home Assistant |
| IoT (20) | Smart Home | Shellys, Kameras, Saugroboter, WLAN-Steckdosen |
| Gast (30) | Besucher | Gäste-WLAN, nur Internet |

Wichtig zu wissen: Ein VLAN schützt nicht davor, dass ein Gerät ins Internet funkt. Es verhindert nur, dass es sich bei dir im Haus umsieht.

## Schritt 1: IoT-Netzwerk anlegen

Öffne die UniFi-Netzwerk-Anwendung, geh zu **Settings → Networks** und wähle **New Virtual Network**. Die Menüs ändern sich zwischen den Versionen etwas, der Ablauf bleibt gleich:

1. Name: `IoT`
2. VLAN-ID: `20`
3. Gateway-IP und Subnetz: zum Beispiel `192.168.20.1/24`
4. DHCP-Server aktiv lassen

Das Subnetz muss sich vom Standardnetz unterscheiden. Wenn dein Hauptnetz `192.168.1.0/24` ist, passt `192.168.20.0/24` gut, und die dritte Zahl entspricht der VLAN-ID. So erkennst du an der IP sofort, wo ein Gerät hängt.

Die Option "Isolate Network" lässt du zunächst aus. Sie würde den Zugriff von Home Assistant auf die Geräte gleich mit sperren. Die Trennung steuerst du im dritten Schritt gezielt über die Firewall.

## Schritt 2: Eigenes WLAN für das IoT-Netz

Lege unter **Settings → WiFi** eine neue SSID an, zum Beispiel `Haus-IoT`, und wähle als Netzwerk `IoT`. Zwei Einstellungen sind für die Praxis wichtig:

- Nur 2,4 GHz: Die meisten Smart-Home-Geräte unterstützen kein 5 GHz. Mit einem reinen 2,4-GHz-WLAN gibt es keine Verbindungsprobleme beim Einrichten.
- WPA2 statt WPA3-only: Günstige Steckdosen und Sensoren kommen mit WPA3 oft nicht zurecht.

Dazu bekommt das WLAN ein eigenes Passwort, damit du es ohne Bedenken in neue Geräte eintippen kannst.

Bestehende Geräte musst du in das neue WLAN umziehen. Bei Shelly und ähnlichen Geräten geht das über die Weboberfläche oder per Reset und erneutem Anlernen. Plane dafür einen Abend ein und gehe Gerät für Gerät vor.

Kabelgebundene Geräte hängst du am UniFi-Switch über das Port-Profil ins richtige VLAN. Ports zu Access Points und weiteren Switches müssen alle VLANs durchlassen. Ein einfacher Switch ohne VLAN-Unterstützung ignoriert die Tags und hebelt die Trennung aus.

## Schritt 3: Firewall-Regeln

Ohne Regeln bleibt die Trennung unvollständig. Eine eigene SSID allein isoliert nichts, solange das Gateway frei zwischen den Netzen vermittelt. Neuere UniFi-Versionen arbeiten mit einer zonenbasierten Firewall: Du ordnest Netzwerke Zonen zu und legst Richtlinien zwischen den Zonen an. Packe das IoT-Netz in eine eigene Zone und lege drei Richtlinien an:

1. Standard darf ins IoT-Netz. Damit steuert Home Assistant die Geräte.
2. IoT darf nicht ins Standard-Netz. Das ist der eigentliche Schutz.
3. Antworten bleiben erlaubt. Wenn Home Assistant ein Gerät anspricht, muss die Antwort zurückkommen. UniFi erlaubt dafür den Rückverkehr bestehender Verbindungen, solange du ihn nicht ausdrücklich sperrst.

Das Gäste-Netz bekommt eine Richtlinie, die nur Verkehr ins Internet erlaubt. UniFi bringt dafür bei Gästenetzen eigene Optionen wie die Isolation mit.

Prüfe nach dem Anlegen, ob alles stimmt: Schalte ein Gerät aus Home Assistant, und öffne dann von einem IoT-Gerät aus eine Verbindung ins Standardnetz. Das Erste muss gehen, das Zweite nicht.

## Schritt 4: Home Assistant über VLAN-Grenzen

Hier lauert der häufigste Stolperstein. Viele Integrationen suchen Geräte per Broadcast oder mDNS. Beides funktioniert nur innerhalb eines Netzes. Nach dem Umzug ins IoT-VLAN findet Home Assistant manche Geräte nicht mehr, obwohl sie online sind. Du hast zwei Möglichkeiten:

- Feste IP eintragen: Gib dem Gerät im UniFi-DHCP eine feste Adresse und trage diese in der Integration ein. Das ist der verlässlichste Weg.
- mDNS weiterleiten: UniFi bringt dafür einen mDNS-Proxy im Gateway mit. Du aktivierst ihn in den globalen Netzwerk-Einstellungen für die betroffenen Netze. Damit werden auch Geräte gefunden, die sich nur per mDNS melden, etwa Chromecast oder Apple-Geräte. Mit der zonenbasierten Firewall klappt die Erkennung nicht in jedem Fall zuverlässig. Zum Beispiel berichten Nutzer in der UniFi-Community von Problemen mit Android-Geräten.

Ich würde mit festen IPs anfangen und mDNS nur dort zuschalten, wo es wirklich nötig ist. Mehr zum Einstieg in Home Assistant findest du im Artikel zu den [Automatisierungen für Einsteiger](/posts/home-assistant-automatisierungen-einsteiger/).

## Kameras im IoT-Netz

Besonders sinnvoll ist die Trennung bei Kameras, weil sie oft ungefragt nach Hause telefonieren. Im IoT-VLAN kommen sie ins Internet, sehen aber dein NAS nicht. Wenn du die Aufnahmen lokal speicherst, zeigt der Artikel zu [AgentDVR als lokale Überwachung](/posts/ueberwachungskamera-lokal-home-assistant-agentdvr/), wie das ohne Cloud geht. Der Server darf dann wie Home Assistant auf die Kameras zugreifen, aber nicht umgekehrt.

## Typische Fehler

- **Zu früh alles umziehen.** Beginne mit einem einzelnen Gerät und prüfe die Steuerung aus Home Assistant, bevor du den Rest verschiebst.
- **Regeln in falscher Reihenfolge.** Die erste passende Regel gewinnt. Eine Sperrregel vor der Erlaubnisregel macht die Erlaubnis wirkungslos.
- **Subnetz doppelt vergeben.** Zwei Netze mit demselben Bereich führen zu schwer zu findenden Fehlern.
- **Gäste im IoT-Netz.** Das Gäste-WLAN gehört in ein eigenes Netz, nicht in das der Geräte.

## Fazit

Das IoT-VLAN selbst ist in einer Stunde eingerichtet, der Umzug der Geräte dauert einen Abend. Danach gilt: Ein kompromittiertes Gerät kommt nicht mehr an deine Daten, und du siehst im UniFi-Controller, welches Gerät wohin spricht. Der einzige Preis ist, dass Home Assistant manche Geräte nur noch per fester IP oder mit mDNS-Weiterleitung findet.
