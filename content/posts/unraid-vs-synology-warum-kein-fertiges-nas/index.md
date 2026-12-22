---
title: 'Unraid vs. Synology: Warum ich kein fertiges NAS kaufe'
seoTitle: 'Unraid vs. Synology: Was lohnt sich?'
slug: unraid-vs-synology-warum-kein-fertiges-nas
date: '2025-10-05'
lastmod: '2026-05-26'
description: 'Unraid auf einem Mini-PC vs. Synology DiskStation: Warum Selbstbau für Smart-Home-Nutzer flexibler ist und sich langfristig trotzdem rechnet.'
summary: 'Unraid auf einem Mini-PC vs. Synology DiskStation: Warum Selbstbau für Smart-Home-Nutzer flexibler ist und sich langfristig trotzdem rechnet.'
categories:
- Server und Netzwerk
tags:
- Unraid
- Mini-PC
showTableOfContents: true
cardImage: true
---
Wenn man "NAS kaufen" googelt, landet man unweigerlich bei Synology. Die DiskStations sind überall empfohlen, sehen schick aus und versprechen einfache Einrichtung. Ich hab trotzdem keins gekauft – und stattdessen Unraid auf einen [Mini-PC](/posts/mini-pc-vs-pi-unraid-switch/) gepackt. Hier ist warum.

## Was Synology gut kann

Erstmal fair bleiben: Synology hat seine Berechtigung.

- **Plug and Play:** Auspacken, Festplatten rein, einschalten, fertig. Die DSM-Oberfläche ist wirklich gut gemacht.
- **Stabil:** Das Ding läuft einfach. Jahrelang. Ohne dass man was anfassen muss.
- **Apps:** Synology Photos, Drive, Surveillance Station – alles vorinstallierbar mit einem Klick.
- **Support:** Wenn was kaputt ist, gibt es einen Hersteller den man anrufen kann.

Für jemanden der einfach nur Dateien im Netzwerk speichern will und sich nicht mit Linux beschäftigen möchte, ist Synology völlig okay.

## Warum ich trotzdem Unraid nehme

### 1. Die Hardware-Falle

Eine [Synology DS224+ *](https://amzn.to/4dOsBmW) kostet ~350€. Dafür bekommst du einen Intel Celeron J4125 mit 2GB RAM. Das ist... wenig. Für ein reines NAS reicht es, aber sobald du Docker-Container oder VMs laufen lassen willst (Home Assistant, AdGuard, Immich), geht dem Ding die Puste aus. Welche Container bei mir laufen, steht in den [Top 10 Docker-Apps auf Unraid](/posts/unraid-docker-top-10-apps/).

Mein [Mini-PC *](https://amzn.to/3ZKYmH2) hat für ähnliches Geld einen Ryzen 7 mit 32GB RAM und 1TB NVMe SSD. Das ist die 10-fache Leistung. Und ich kann jederzeit RAM nachrüsten oder eine zweite SSD einbauen.

### 2. Festplatten-Flexibilität

Synology nutzt klassisches RAID. Das heißt: Alle Festplatten sollten gleich groß sein. Wenn du mit 2x 4TB anfängst und später auf 8TB erweitern willst, musst du beide Platten tauschen.

Unraid ist da komplett anders: Du kannst Festplatten beliebiger Größe mischen. Eine 2TB, eine 4TB und eine 8TB? Kein Problem. Einfach reinstecken und der Pool wird größer. Genau das brauche ich – ich kaufe [Festplatten *](https://amzn.to/3PL4CNh) wenn sie im Angebot sind, egal welche Größe.

### 3. VMs und Docker ohne Limits

Auf meinem Unraid laufen gleichzeitig:
- [Home Assistant als VM](/posts/install-ha-vm/)
- [AdGuard Home + Unbound](/posts/adguard-unbound/)
- [Immich](/posts/immich-unraid-google-photos-alternative/) für Fotos
- UniFi Controller
- Zigbee2MQTT
- knxd für [PowerNet](/posts/busch-jaeger-powernet-knxd-home-assistant/)
- Plex Media Server
- Und noch ein Dutzend mehr

Versuch das mal auf einer Synology DS224+ mit 2GB RAM. Geht nicht. Selbst die teureren Modelle (DS923+, ~600€) haben nur einen Celeron und 4GB RAM.

### 4. Kein Vendor Lock-in

Synology DSM ist proprietär. Wenn Synology morgen die Preise verdoppelt oder ein Feature hinter ein Abo packt (Surveillance Station hat schon Lizenz-Limits), bist du gefangen. Deine Daten liegen in einem Synology-Format auf Synology-Hardware.

Unraid ist zwar auch nicht Open Source (Lizenz ~60-130€ einmalig), aber deine Daten liegen auf Standard-Dateisystemen (XFS, BTRFS). Wenn Unraid morgen verschwindet, steckst du die Festplatten in jeden Linux-Rechner und hast Zugriff.

### 5. Community Applications

Der Unraid "App Store" hat hunderte vorkonfigurierte Docker-Container. Ein Klick und der Container läuft – mit Web-UI für die Konfiguration. Das ist genauso einfach wie Synology Package Center, nur mit deutlich mehr Auswahl.

## Der ehrliche Vergleich

| Kriterium | Synology DS224+ | Unraid auf Mini-PC |
|-----------|----------------|-------------------|
| Preis (ohne Festplatten) | ~350€ | ~350€ (Mini-PC + Unraid-Lizenz) |
| CPU | Intel Celeron J4125 | AMD Ryzen 7 5700U |
| RAM | 2GB (max 32GB) | 32GB ab Werk |
| Speicher | 2 Festplatten-Slots | 1TB NVMe + USB/SATA erweiterbar |
| Einrichtung | 10 Minuten | 30-60 Minuten |
| Docker/VMs | Eingeschränkt (wenig RAM) | Unbegrenzt |
| Festplatten mischen | Nein (RAID) | Ja |
| Stromverbrauch | ~15W | ~12-15W (Idle) |
| Lautstärke | Leise (Festplatten hörbar) | Lautlos (nur SSD) |
| Support | Hersteller-Support | Community/Foren |

## Wann Synology trotzdem Sinn macht

Ich will hier nicht dogmatisch sein. Synology ist die richtige Wahl wenn:
- Du dich null mit Linux/Docker beschäftigen willst
- Du nur Dateien speichern und teilen willst (kein Smart Home)
- Du Wert auf Hersteller-Support legst
- Du mehrere große Festplatten im RAID betreiben willst (Synology hat mehr Slots)

## Fazit

Für ein reines NAS ist Synology top. Aber sobald du einen Smart-Home-Server, Foto-Verwaltung, Werbeblocker und Media-Server auf der gleichen Kiste laufen lassen willst, ist ein Mini-PC mit Unraid die deutlich bessere Wahl. Mehr Leistung, mehr Flexibilität, gleicher Preis. Welche Foto-Lösung sich lohnt, vergleiche ich im [Immich-Nextcloud-PhotoPrism-Vergleich](/posts/immich-vs-nextcloud-vs-photoprism/).

Und ehrlich: Die Einrichtung von Unraid ist auch kein Hexenwerk. Wenn du Home Assistant zum Laufen gebracht hast, schaffst du auch Unraid.

*Wie ich meinen Mini-PC als Unraid-Server eingerichtet habe, steht in meinem [Hardware-Artikel](/posts/mini-pc-vs-pi-unraid-switch/). Und welches Betriebssystem am besten passt, vergleiche ich in [Proxmox vs. TrueNAS vs. Unraid](/posts/proxmox-vs-unraid-smart-home-server/).*
