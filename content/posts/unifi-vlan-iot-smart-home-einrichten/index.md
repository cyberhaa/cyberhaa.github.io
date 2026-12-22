---
title: 'UniFi VLAN für Smart Home einrichten: IoT-Geräte vom Heimnetz trennen'
seoTitle: 'UniFi VLAN fürs Smart Home einrichten: Schritt für Schritt'
slug: unifi-vlan-iot-smart-home-einrichten
date: '2026-12-22'
lastmod: '2026-12-22'
draft: true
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

Ein VLAN teilt dein physisches Netz in getrennte logische Netze auf. Geräte in unterschiedlichen VLANs sehen sich nicht, solange der Router es nicht ausdrücklich erlaubt. Ich nutze drei Netze:

| VLAN | Zweck | Beispiele |
|------|-------|-----------|
| Standard (1) | Familie | Laptops, Handys, NAS, Home Assistant |
| IoT (20) | Smart Home | Shellys, Kameras, Saugroboter, WLAN-Steckdosen |
| Gast (30) | Besucher | Gäste-WLAN, nur Internet |

Wichtig zu wissen: Ein VLAN schützt nicht davor, dass ein Gerät ins Internet funkt. Es verhindert nur, dass es sich bei dir im Haus umsieht.

## Schritt 1: IoT-Netzwerk anlegen

Öffne die UniFi-Netzwerk-Anwendung und lege unter den Netzwerk-Einstellungen ein neues Netzwerk an. Die Menüs heißen je nach Version etwas anders, der Ablauf bleibt gleich:

1. Name: `IoT`
2. VLAN-ID: `20`
3. Gateway-IP und Subnetz: zum Beispiel `192.168.20.1/24`
4. DHCP-Server aktiv lassen

Das Subnetz muss sich vom Standardnetz unterscheiden. Wenn dein Hauptnetz `192.168.1.0/24` ist, passt `192.168.20.0/24` gut, und die dritte Zahl entspricht der VLAN-ID. So erkennst du an der IP sofort, wo ein Gerät hängt.

## Schritt 2: Eigenes WLAN für das IoT-Netz

Lege unter den WLAN-Einstellungen eine neue SSID an, zum Beispiel `Haus-IoT`, und weise ihr das Netzwerk `IoT` zu. Zwei Einstellungen sind für die Praxis wichtig:

- **Nur 2,4 GHz:** Die meisten Smart-Home-Geräte unterstützen kein 5 GHz. Mit einem reinen 2,4-GHz-WLAN gibt es keine Verbindungsprobleme beim Einrichten.
- **Eigenes Passwort:** Es soll sich vom Familien-WLAN unterscheiden, damit du es ohne Bedenken in neue Geräte eintippen kannst.

Bestehende Geräte musst du in das neue WLAN umziehen. Bei Shelly und ähnlichen Geräten geht das über die Weboberfläche oder per Reset und erneutem Anlernen. Plane dafür einen Abend ein und gehe Gerät für Gerät vor.

## Schritt 3: Firewall-Regeln

Ohne Regeln darf der Router zwischen den Netzen vermitteln. Du brauchst drei Regeln:

1. **Standard darf ins IoT-Netz.** Damit steuert Home Assistant die Geräte.
2. **IoT darf nicht ins Standard-Netz.** Das ist der eigentliche Schutz.
3. **Antworten bleiben erlaubt.** Wenn Home Assistant ein Gerät anspricht, muss die Antwort zurückkommen. Das regelt die Firewall über den Verbindungsstatus "Established/Related" von selbst, solange du die Verbindung nicht pauschal blockierst.

Achte auf die Reihenfolge: Eine Regel, die alles aus IoT in Richtung Standard blockiert, darf Antworten auf Verbindungen aus dem Standardnetz nicht erwischen. Prüfe das nach dem Anlegen, indem du ein Gerät aus Home Assistant schaltest.

Das Gäste-Netz bekommt eine Regel, die nur Verkehr ins Internet erlaubt. Bei neueren UniFi-Versionen gibt es dafür vorbereitete Optionen für Gastnetze.

## Schritt 4: Home Assistant über VLAN-Grenzen

Hier lauert der häufigste Stolperstein. Viele Integrationen suchen Geräte per Broadcast oder mDNS. Beides funktioniert nur innerhalb eines Netzes. Nach dem Umzug ins IoT-VLAN findet Home Assistant manche Geräte nicht mehr, obwohl sie online sind. Du hast zwei Möglichkeiten:

- **Feste IP eintragen:** Gib dem Gerät im UniFi-DHCP eine feste Adresse und trage diese in der Integration ein. Das ist der verlässlichste Weg.
- **mDNS weiterleiten:** In der UniFi-Anwendung gibt es eine Option, die mDNS zwischen den Netzen weiterreicht. Damit werden auch Geräte gefunden, die sich nur per mDNS melden, etwa Apple-Geräte oder Chromecast.

Ich nutze meist feste IPs, weil sie weniger überraschen. Mehr zum Einstieg in Home Assistant findest du im Artikel zu den [Automatisierungen für Einsteiger](/posts/home-assistant-automatisierungen-einsteiger/).

## Kameras im IoT-Netz

Besonders sinnvoll ist die Trennung bei Kameras, weil sie oft ungefragt nach Hause telefonieren. Im IoT-VLAN kommen sie ins Internet, sehen aber dein NAS nicht. Wenn du die Aufnahmen lokal speicherst, zeigt der Artikel zu [AgentDVR als lokale Überwachung](/posts/ueberwachungskamera-lokal-home-assistant-agentdvr/), wie das ohne Cloud geht. Der Server darf dann wie Home Assistant auf die Kameras zugreifen, aber nicht umgekehrt.

## Typische Fehler

- **Zu früh alles umziehen.** Beginne mit einem einzelnen Gerät und prüfe die Steuerung aus Home Assistant, bevor du den Rest verschiebst.
- **Regeln in falscher Reihenfolge.** Die erste passende Regel gewinnt. Eine Sperrregel vor der Erlaubnisregel macht die Erlaubnis wirkungslos.
- **Subnetz doppelt vergeben.** Zwei Netze mit demselben Bereich führen zu schwer zu findenden Fehlern.
- **Gäste im IoT-Netz.** Das Gäste-WLAN gehört in ein eigenes Netz, nicht in das der Geräte.

## Fazit

Ein IoT-VLAN ist in einer Stunde eingerichtet und der Umzug der Geräte dauert einen Abend. Danach gilt: Ein kompromittiertes Gerät kommt nicht mehr an deine Daten, und du siehst im UniFi-Controller, welches Gerät wohin spricht. Der einzige Preis ist, dass Home Assistant manche Geräte nur noch per fester IP oder mit mDNS-Weiterleitung findet.

<!-- TODO Patricia: Menünamen und Screenshots aus der eigenen UniFi-Version einfügen, Regelreihenfolge mit dem eigenen Setup abgleichen, Kosten oder Geräteanzahl ergänzen, draft: true entfernen. -->
