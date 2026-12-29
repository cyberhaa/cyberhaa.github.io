---
title: "Home Assistant von unterwegs erreichen: Remote-Zugriff ohne Portfreigabe"
seoTitle: "Home Assistant Remote-Zugriff ohne Portfreigabe"
slug: home-assistant-remote-zugriff-ohne-portfreigabe
date: '2026-12-29'
lastmod: '2026-12-29'
description: "Home Assistant von unterwegs erreichen ohne offene Ports: Tailscale in wenigen Minuten eingerichtet, Cloudflare Tunnel für den Zugriff per Link. Mit Erfahrungswerten."
summary: "Home Assistant von unterwegs erreichen ohne offene Ports: Tailscale in wenigen Minuten eingerichtet, Cloudflare Tunnel für den Zugriff per Link. Mit Erfahrungswerten."
categories:
- Smart Home
tags:
- Home Assistant
- Tailscale
- Cloudflare
- Remote-Zugriff
alt: "Home Assistant Remote-Zugriff per Tailscale und Cloudflare Tunnel"
featureimagecaption: Home Assistant sicher von unterwegs steuern
showTableOfContents: true
---
Mein Smart Home läuft auf Unraid und ist unter `192.168.178.50:8123` zu erreichen. Auf dem Sofa ist das völlig egal. Sobald ich unterwegs bin, meldet die Home-Assistant-App auf dem Handy: „Server nicht erreichbar". Und wenn meine Eltern anrufen und fragen, ob ich mal das Licht ausmachen kann, ist es auch nicht besser.

Der naheliegende Gedanke: Port 8123 im Router freigeben. Kann ich machen. Tu ich nicht – und du auch nicht.

## Schritt 1: Tailscale einrichten (meine Wahl)

[Tailscale](https://tailscale.com) spannt aus deinen Geräten ein privates Netz auf, im Grunde ein WireGuard-VPN. Dein Handy redet dort direkt mit dem Server, als würden beide im selben Wohnzimmer stehen. Kostenlos bis drei Nutzer und 100 Geräte – für ein Smart Home mehr als genug.

So habe ich es gemacht:

1. In Home Assistant zu **Einstellungen → Add-ons → Add-on Store**, nach „Tailscale" suchen, installieren.
2. Im Add-on unter **Konfiguration** mein Tailscale-Konto eintragen (Google, GitHub oder Microsoft geht) und starten.
3. Auf dem Handy die Tailscale-App installieren und mit demselben Konto anmelden.
4. In der [Tailscale-Admin-Konsole](https://login.tailscale.com) MagicDNS aktivieren.

Danach erreiche ich Home Assistant unter `https://dein-server.dein-tailnet.ts.net`, auch von unterwegs. In der Home-Assistant-App trägst du die Adresse einfach ein, sonst bleibt alles beim Alten.

*Kleiner Nebeneffekt:* Mit dem Tailscale-Subnet-Router (gleiches Add-on, eine Zeile Konfiguration) tauchen auch Drucker, NAS und die Weboberfläche von Unraid ins private Netz auf.

Der einzige Haken: Auf jedem Gerät, das von außen rein soll, läuft die Tailscale-App im Hintergrund mit. Für Handy, Laptop und Tablet ist das bei mir genau richtig.

## Schritt 2: Für die Familie den Cloudflare Tunnel

Meine Eltern wollen keine weitere App auf dem Handy. Für sie gibt es den [Cloudflare Tunnel](https://www.cloudflare.com/products/tunnel/): Du bekommst eine echte URL, die von jedem Browser funktioniert – ohne App, ohne Cloudflare-Account für den Aufrufer.

Das machst du so:

1. DNS-Verwaltung deiner Domain zu Cloudflare übertragen (funktioniert auch für eine bestehende Domain).
2. Im [Zero-Trust-Dashboard](https://one.dash.cloudflare.com) unter **Networks → Tunnels** einen Tunnel anlegen und den Token kopieren.
3. `cloudflared` als Container oder Add-on laufen lassen und den Token einsetzen.
4. Beim Public Hostname deine Wunsch-Subdomain eintragen, als Ziel die Home-Assistant-Adresse im Netz, bei mir `http://192.168.178.50:8123`.

Ergebnis: `https://ha.deine-domain.de` geht von jedem Gerät. Der Haken: Jeder mit dem Link landet direkt vor deinem Login. Deshalb unbedingt vorher zwei Dinge erledigen:

- **Zwei-Faktor-Authentifizierung** für deinen Home-Assistant-Account aktivieren. TOTP-Support ist eingebaut, das Ganze findest du im Benutzerprofil.
- **Updates einspielen.** Die meisten „Hacks" in Foren sind alte Versionen.

## Was das kostet

| Variante | Kosten | Aufwand |
|---|---|---|
| Tailscale | kostenlos (bis 3 Nutzer / 100 Geräte) | Add-on + App auf dem Gerät |
| Cloudflare Tunnel | kostenlos, braucht eigene Domain | einmalig einrichten |
| Nabu Casa | rund 65 € im Jahr | keiner, offizieller Remote-Button |

Wenn dir ein Abo nichts ausmacht, ist Nabu Casa die komfortabelste Variante und unterstützt das Projekt direkt. Für mich waren die kostenlosen Lösungen genug – ich habe Tailscale genommen.

## Fazit

Port 8123 offen ist die schnellste, aber schlechteste Lösung. Für mich ist es jetzt Tailscale auf Handy, Laptop und Tablet, für meine Eltern der Cloudflare-Tunnel mit eigenem Link. Dein Home Assistant läuft übrigens auch als VM auf Unraid? Dann sitzt du schon auf dem richtigen Fundament – [hier gibt es die Anleitung](/posts/install-ha-vm/). Wer seinen Server erst mal aufräumen will, findet meine Auswahl in den [Top 10 Docker-Apps](/posts/unraid-docker-top-10-apps/).
