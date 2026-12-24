---
title: Meine Top 10 Docker-Apps auf Unraid (und warum jede einzelne läuft)
seoTitle: 'Unraid Docker-Apps: Meine Top 10'
slug: unraid-docker-top-10-apps
date: '2025-09-28'
lastmod: '2026-12-19'
description: Meine Top 10 Docker-Container für Unraid im Smart-Home-Einsatz – von AdGuard über Immich und Zigbee2MQTT bis Vaultwarden. Mit RAM-Bedarf und Setup.
summary: Meine Top 10 Docker-Container für Unraid im Smart-Home-Einsatz – von AdGuard über Immich und Zigbee2MQTT bis Vaultwarden. Mit RAM-Bedarf und Setup.
alt: 'Unraid Web-Oberfläche mit Docker-Container-Übersicht'
categories:
- Server und Netzwerk
tags:
- Unraid
- Home Assistant
showTableOfContents: true
faq:
- q: Welche Docker-Apps laufen auf Unraid?
  a: Bei mir sind es AdGuard Home, Zigbee2MQTT, Mosquitto, Immich, AgentDVR, UniFi Controller, Plex, Vaultwarden, Nginx Proxy Manager und Watchtower – dazu Home Assistant als VM.
- q: Wie viel RAM braucht ein Unraid-Server mit Smart-Home-Apps?
  a: Meine zehn Container plus Home-Assistant-VM belegen etwa 8–10 GB von 32 GB. Die CPU dümpelt im Idle bei 2–5 %, der ganze Server zieht 12–15 Watt.
- q: Ist Watchtower für Home Assistant sicher?
  a: Ich lasse Watchtower nur für unkritische Container laufen. Home Assistant und Immich aktualisiere ich nach einem Backup lieber manuell, damit beim Neustart nichts kaputtgeht.
- q: Warum läuft Home Assistant als VM statt als Docker-Container?
  a: Als VM bekommst du Home Assistant OS mit Supervisor, Add-on-Store und One-Click-Backups. Als Container fehlen dir diese Komfortfunktionen.
- q: Kann ich Immich und AgentDVR auf demselben Server betreiben?
  a: Ja, solange genügend RAM vorhanden ist. Plane für Immich mit Machine Learning 2–4 GB ein und für AgentDVR etwa 500 MB.
cardImage: true
---
Einer der größten Vorteile von [Unraid gegenüber einer Synology](/posts/unraid-vs-synology-warum-kein-fertiges-nas/) ist die Docker-Unterstützung. Über die Community Applications installierst du Container mit einem Klick. Kein docker-compose, kein Terminal. Einfach Template auswählen, Pfade eintragen, starten.

Hier sind die 10 Container, die auf meinem [Mini-PC](/posts/mini-pc-vs-pi-unraid-switch/) 24/7 laufen, und warum ich auf keinen davon verzichten will.

## Alle Container auf einen Blick

| # | Container | Aufgabe | RAM | Unverzichtbar? |
|---|-----------|---------|-----|----------------|
| 1 | AdGuard Home + Unbound + Redis | Werbeblocker & DNS | ~150 MB | Ja |
| 2 | Zigbee2MQTT | Zigbee-Bridge | ~80 MB | Ja |
| 3 | Mosquitto | MQTT-Broker | ~10 MB | Ja |
| 4 | Immich | Foto-Backend | ~2–4 GB | Ja |
| 5 | AgentDVR | Kamera-NVR | ~500 MB | Ja |
| 6 | UniFi Controller | Netzwerksteuerung | ~500 MB | Ja |
| 7 | Plex | Media-Streaming | ~300 MB | Nice-to-have |
| 8 | Vaultwarden | Passwort-Manager | ~30 MB | Ja |
| 9 | Nginx Proxy Manager | Reverse Proxy & SSL | ~50 MB | Für Fernzugriff |
| 10 | Watchtower | Auto-Updates | ~20 MB | Spart Zeit |

## 1. AdGuard Home + Unbound + Redis

**Was es tut:** Netzwerkweiter Werbeblocker mit eigenem DNS-Resolver und Cache.

Seit ich [AdGuard auf Unraid](/posts/adguard-unbound/) laufen habe, ist das Internet im ganzen Haus werbefrei: auf jedem Gerät, ohne App, ohne Browser-Extension. Der Smart-TV zeigt keine Werbung mehr, die Kids sind vor Malware-Seiten geschützt, und Unbound sorgt dafür, dass kein DNS-Anbieter mein Surfverhalten mitliest.

**RAM:** ~150MB | **Unverzichtbar:** Ja

## 2. Zigbee2MQTT

**Was es tut:** Verbindet alle Zigbee-Geräte mit Home Assistant über MQTT.

Über 40 Sensoren, Schalter und Lampen laufen darüber. Der Container ist winzig, läuft seit über einem Jahr ohne Neustart und unterstützt quasi jedes Zigbee-Gerät, das es gibt. Warum ich [Z2M statt ZHA](/posts/zigbee2mqtt-vs-zha-vergleich/) nutze, habe ich separat erklärt.

**RAM:** ~80MB | **Unverzichtbar:** Ja

## 3. Mosquitto (MQTT Broker)

**Was es tut:** Der Nachrichtenbus zwischen all meinen Diensten.

Zigbee2MQTT, [OpenDTU](/posts/balkonkraftwerk-opendtu-home-assistant/), ESPHome-Geräte – alles spricht über MQTT miteinander. Mosquitto ist der Postbote dazwischen. Winzig, stabil, braucht quasi keine Ressourcen.

**RAM:** ~10MB | **Unverzichtbar:** Ja

## 4. Immich

**Was es tut:** Google Photos Ersatz mit automatischem Handy-Upload und Gesichtserkennung.

Alle Familienfotos landen automatisch auf meinem Server statt bei Google. Die App fühlt sich fast identisch an, die Gesichtserkennung läuft lokal, und ich zahle kein Abo. Ausführlich beschrieben in meinem [Immich-Artikel](/posts/immich-unraid-google-photos-alternative/).

**RAM:** ~2-4GB (wegen Machine Learning) | **Unverzichtbar:** Ja

## 5. AgentDVR

**Was es tut:** Lokaler Netzwerk-Videorekorder für Überwachungskameras.

Meine Reolink-Kameras streamen direkt in AgentDVR. Bewegungserkennung, Zeitplan-Aufnahme, und über Home Assistant bekomme ich Push-Benachrichtigungen mit Snapshot, wenn sich jemand an der Haustür bewegt. Alles ohne Cloud-Abo. Details im [Kamera-Artikel](/posts/ueberwachungskamera-lokal-home-assistant-agentdvr/).

**RAM:** ~500MB | **Unverzichtbar:** Ja

## 6. UniFi Controller

**Was es tut:** Zentrale Verwaltung meines [UniFi-Netzwerks](/posts/unifi-netzwerk-smart-home/).

Alle Access Points, Switches und Firewall-Regeln werden hierüber konfiguriert. Läuft als Docker statt auf dem Dream Router selbst. So habe ich mehr Kontrolle und kann einfacher Backups machen.

**RAM:** ~500MB (Java...) | **Unverzichtbar:** Ja

## 7. Plex Media Server

**Was es tut:** Streaming-Server für Filme und Serien im Heimnetz.

Filme auf dem NAS, gestreamt auf jeden Fernseher im Haus. Plex transkodiert bei Bedarf (der Ryzen 7 schafft locker 3 gleichzeitige 4K-Streams) und hat Apps für quasi jedes Gerät.

**RAM:** ~300MB (mehr bei Transcoding) | **Unverzichtbar:** Nein, aber nice-to-have

## 8. Vaultwarden

**Was es tut:** Selbst gehosteter Passwort-Manager (Bitwarden-kompatibel).

Alle Passwörter der Familie liegen auf meinem Server statt bei einem Cloud-Anbieter. Die Bitwarden-Apps funktionieren damit ganz normal: Browser-Extension, Handy-App, Auto-Fill. Und wenn Bitwarden morgen die Preise erhöht, juckt mich das nicht.

**RAM:** ~30MB | **Unverzichtbar:** Ja

## 9. Nginx Proxy Manager

**Was es tut:** Reverse Proxy mit Let's Encrypt SSL-Zertifikaten.

Damit erreiche ich meine Dienste von unterwegs über HTTPS mit eigener Subdomain. Home Assistant, Immich, Vaultwarden – alles sicher erreichbar ohne VPN. Die Web-UI macht die Konfiguration zum Kinderspiel.

**RAM:** ~50MB | **Unverzichtbar:** Für Fernzugriff ja

## 10. Watchtower

**Was es tut:** Aktualisiert Docker-Container automatisch.

Einmal am Tag prüft Watchtower, ob es neue Images gibt und aktualisiert die Container automatisch. Kein manuelles Klicken mehr. Für kritische Container (Home Assistant, Immich) habe ich das deaktiviert. Da update ich lieber manuell nach einem [verschlüsselten Backup](/posts/unraid-backup-rclone-hetzner-verschluesselt/).

**RAM:** ~20MB | **Unverzichtbar:** Nein, aber spart Zeit

## Bonus: Home Assistant als VM

Home Assistant läuft bei mir nicht als Docker-Container, sondern als [vollwertige VM](/posts/install-ha-vm/). Der Grund: Als VM bekommst du Home Assistant OS mit dem Add-on Store und One-Click-Backups. Als Container fehlt dir der Supervisor und damit viele Komfort-Features.

## Gesamtverbrauch

Alle 10 Container + die Home Assistant VM zusammen:
- **RAM:** ~8-10GB von 32GB belegt
- **CPU:** Im Idle 2-5% (der Ryzen 7 langweilt sich)
- **Strom:** 12-15W für den ganzen Server

## Fazit

Da ist noch massig Luft nach oben. Mit einem [Mini-PC und Unraid](/posts/mini-pc-vs-pi-unraid-switch/) hast du einen Server, der all das gleichzeitig kann – für den Preis einer Synology, die nur Dateien speichert.

Welche Apps bei mir Pflicht sind und welche nicht, hängt natürlich von deinem Setup ab. Starte mit Broker und Zigbee-Bridge, nimm AdGuard fürs ganze Netz dazu und erweitere dann Schritt für Schritt – so bleibt der Server übersichtlich.

## Häufige Fragen

{{< faq >}}
