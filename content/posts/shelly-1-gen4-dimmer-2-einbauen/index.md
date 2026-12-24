---
title: 'Shelly 1 Gen4 & Dimmer 2 einbauen: Alte Lichtschalter smart machen'
seoTitle: 'Shelly 1 Gen4 & Dimmer 2 einbauen'
slug: shelly-1-gen4-dimmer-2-einbauen
date: '2026-12-18'
lastmod: '2026-12-18'
description: 'Alte Lichtschalter smart machen mit Shelly 1 Gen4 und Dimmer 2: Einbau hinter Schalter und Dose, Neutralleiter, Dimmer-Falle und Home Assistant.'
summary: 'Alte Lichtschalter smart machen mit Shelly 1 Gen4 und Dimmer 2: Einbau hinter Schalter und Dose, Neutralleiter, Dimmer-Falle und Home Assistant.'
categories:
- Smart Home
tags:
- Home Assistant
- Shelly
- Sicherheit
alt: 'Shelly 1 Gen4 und Shelly Dimmer 2 hinter einem alten Lichtschalter'
showTableOfContents: true
cardImage: true
faq:
- q: 'Brauche ich für den Shelly 1 Gen4 einen Neutralleiter?'
  a: 'Ja. Der Shelly 1 Gen4 versorgt sich über L und N und braucht deshalb den Neutralleiter in der Schalterdose. Fehlt er im Altbau, muss er von einer Elektrofachkraft nachgezogen werden – oder du nutzt ein Gerät, das ohne N auskommt.'
- q: 'Funktioniert der Shelly Dimmer 2 ohne Neutralleiter?'
  a: 'In vielen Fällen ja, allerdings nicht mit jeder Last. Der Dimmer braucht eine ausreichende Mindestlast und passende dimmbare Leuchtmittel, sonst flackert das Licht oder er startet nicht. Manchmal hilft ein Shelly Bypass. Im Zweifel fragst du eine Elektrofachkraft.'
- q: 'Kann ich einen Wechselschalter mit Shelly smart machen?'
  a: 'Mit einem Shelly 1 Gen4 ist das möglich, erfordert aber, die Wechselschaltung anzupassen und den Shelly richtig als Toggle- oder Taster-Eingang zu konfigurieren. Das ist deutlich fummeliger als ein einfacher Ausschalter und gehört im Zweifel in professionelle Hände.'
- q: 'Ist für Shelly eine Cloud nötig?'
  a: 'Nein. Shelly-Geräte lassen sich lokal über das Webinterface, die App im lokalen Netz und Home Assistant steuern. Die Cloud ist optional. Der Shelly 1 Gen4 unterstützt zusätzlich Matter, falls du ihn später in ein anderes System einbinden willst.'
- q: 'Welcher Shelly eignet sich für ein Garagentor?'
  a: 'Dafür ist der Shelly 1 Gen4 mit seinem potentialfreien Kontakt ideal. Er kann das Tor-Signal potentialfrei schalten, ohne selbst mit der Torsteuerung elektrisch verbunden zu sein. Trotzdem gilt: Sicherheit und richtige Verdrahtung gehen vor.'
---

Smart-Home-Licht muss nicht bedeuten, dass du alle Schalter gegen teure Wandpanels tauschst. In unserem Haus hängen noch die alten Schalter aus der PowerNet-Zeit, und als nach und nach die ersten Aktoren gestorben sind, habe ich angefangen, die betroffenen Kreise mit Shelly-Modulen zu ersetzen. Der Vorteil: Die Optik bleibt, die Schalter funktionieren weiter wie gewohnt, und Home Assistant bekommt trotzdem Zugriff auf das Licht.

Im [PowerNet-Artikel](/posts/busch-jaeger-powernet-knxd-home-assistant/) hatte ich das schon als Ablöse-Strategie beschrieben. Hier kommt die Praxis: welches Gerät wofür passt, wie der Einbau hinter dem Schalter aussieht und welche Fallen im Altbau lauern.

## Wichtig zuerst: 230 Volt sind kein Bastelei-Spaß

Die folgenden Arbeiten finden an der Netzspannung statt. Wenn du nicht sicher bist, was du tust, lass den Einbau von einer Elektrofachkraft machen. Vor jeder Arbeit gilt: **Sicherung ausschalten, Spannungsfreiheit mit einem geeigneten Messgerät prüfen**, nicht nur mit dem Phasenprüfer. Arbeite niemals unter Spannung. Ein Foto der Verkabelung vor dem Ausbau hilft später enorm.

## Shelly 1 Gen4 oder Dimmer 2 – welcher passt?

Beide Geräte verschwinden hinter dem vorhandenen Schalter in der Dose, aber sie können unterschiedliche Dinge:

| Gerät | Wofür | Besonderheit |
|-------|-------|--------------|
| [Shelly 1 Gen4 *](https://link.amazon/B0i4NDDtl) | Licht ein/aus, Steckdose, Garagentor | Potentialfreier Kontakt, 16 A, Matter; braucht L und N |
| [Shelly Dimmer 2 *](https://www.amazon.de/dp/B08LuLkE4?tag=unserzuhauseh-21) | Dimmbare Lampen | Kann oft ohne Neutralleiter arbeiten, braucht passende Last |

Beide gibt es aktuell im 2er-Pack, was sich lohnt, wenn du mehrere Schalter umrüsten willst. Der Shelly 1 Gen4 ist der Allrounder für einfache Ein-/Aus-Kreise. Der Dimmer 2 lohnt sich nur, wenn deine Lampen wirklich dimmbar sind und du das Dimmen auch nutzen willst.

## Vor dem Einbau: drei Dinge prüfen

### 1. Sicherung raus und Spannung prüfen

Schalte die Sicherung für den betroffenen Stromkreis ab und prüfe an der Schalterdose mit einem zweipoligen Spannungsprüfer, dass keine Spannung mehr anliegt. Klebe die Sicherung im Sicherungskasten ab oder beschrifte sie, damit niemand sie während der Arbeit wieder einschaltet.

### 2. Welche Adern liegen in der Dose?

Öffne den Schalter vorsichtig und schau dir an, was vorhanden ist. Für den Shelly 1 Gen4 brauchst du:

- **L** – die dauerhafte Phase
- **N** – den Neutralleiter für die Versorgung des Shelly
- die **geschaltete Ader** zum Lichtschalter
- die **Lampenleitung** zur Leuchte

Im Altbau fehlt der Neutralleiter in der Schalterdose häufig. Dann läuft der Shelly 1 Gen4 nicht, weil er sich nicht versorgen kann. In diesem Fall musst du den N von einer Elektrofachkraft nachziehen lassen oder auf ein anderes Gerät ausweichen.

### 3. Ist genug Platz in der Dose?

Shelly-Module sind klein, aber eine flache Schalterdose kann trotzdem zu eng werden. Wenn du die Kabel nicht mehr sauber verstauen kannst, brauchst du eine tiefere Dose oder eine Hohlwanddose. Kabel dürfen nicht geknickt oder gequetscht werden.

## Shelly 1 Gen4 hinter dem Lichtschalter anschließen

Der Shelly 1 Gen4 hat fünf relevante Klemmen:

| Klemme | Anschluss |
|--------|-----------|
| L | Phase (Dauerstrom) |
| N | Neutralleiter |
| SW | Ader vom Lichtschalter oder Taster |
| I | Eingang des potentialfreien Kontakts |
| O | Ausgang des potentialfreien Kontakts zur Lampe |

Beim klassischen Lichtschalter verbindest du den Lampendraht mit dem potentialfreien Ausgang und brückst den Eingang mit der Phase. Die geschaltete Ader vom Schalter wandert auf SW. Welche Ader wohin gehört, hängt von deiner vorhandenen Verkabelung ab – deshalb vorher fotografieren und im Zweifel messen.

In den Shelly-Einstellungen stellst du anschließend den Schaltertyp passend ein: Bei einem Kippschalter ist das **Toggle**, bei einem Taster **Edge** oder **Push button** (je nach Firmware-Bezeichnung). Falsch eingestellt, schaltet das Licht doppelt oder gar nicht.

Für ein Garagentor nutzt du dagegen genau den potentialfreien Kontakt: Der Shelly schaltet dort nur ein potentialfreies Signal, nicht die 230-Volt-Versorgung des Tores. Auch hier gilt: lieber vorher im Handbuch der Torsteuerung nachsehen.

## Shelly Dimmer 2 anschließen

Der Dimmer 2 funktioniert ähnlich, hat aber ein paar Eigenheiten. Die Lampe hängt am Dimmerausgang, der Schalter kommt an den Schaltereingang, und die Phase liegt an L. Den Neutralleiter schließt du an, wenn er vorhanden ist. Fehlt er, kann der Dimmer 2 in vielen Fällen trotzdem arbeiten, wenn die Last stimmt.

Typische Probleme beim Dimmer:

- **Das Licht flackert:** Oft ist die Mindestlast zu niedrig oder die LED ist nicht dimmbar. Ein Shelly Bypass kann helfen, ebenso der Wechsel auf andere Leuchtmittel.
- **Der Dimmer startet nicht:** Manche LED-Netzteile kommen mit der Phasenanschnitt- oder Phasenabschnittssteuerung nicht klar. In der Shelly-App lässt sich die Dimmmethode umstellen.
- **Maximale Last beachten:** Die zulässige Wattzahl steht im Datenblatt und hängt vom Leuchtmitteltyp ab. Lieber vorher nachrechnen, als den Dimmer zu überlasten.

Wenn du dir bei der Dimmer-Verdrahtung unsicher bist, lass es lieber von einer Elektrofachkraft prüfen. Ein falsch angeschlossener Dimmer ist kein Experimentierfeld.

## Shelly in Home Assistant einbinden

Ist der Shelly eingebaut und mit dem WLAN verbunden, geht der Rest fast von allein:

1. **Firmware aktualisieren:** Öffne die IP des Shelly im Browser oder die Shelly-App und installiere ein Update.
2. **Feste IP vergeben:** Reserviere im Router eine feste IP für den Shelly, damit er in Home Assistant zuverlässig erreichbar bleibt.
3. **Integration hinzufügen:** In Home Assistant unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** nach **Shelly** suchen. Meist wird das Gerät automatisch gefunden, ansonsten gibst du die IP-Adresse ein.
4. **Entitäten benennen:** Benenne die Entität sinnvoll (zum Beispiel `light.flur_decke`) und ordne sie einem Raum zu.
5. **Cloud abschalten:** Für den lokalen Betrieb brauchst du keine Shelly-Cloud. Wenn du willst, sperrst du den Internetzugang des Geräts im Router oder per VLAN. Wie das mit [UniFi](/posts/unifi-netzwerk-smart-home/) funktioniert, habe ich dort beschrieben.

Der Shelly 1 Gen4 meldet sich als Switch-Entität, der Dimmer 2 als Light-Entität. Beide reagieren lokal schnell, ohne dass eine Cloud dazwischenfunkt.

## Sinnvolle Automatisierungen

Mit dem Shelly in Home Assistant kannst du die alten Schalter aufwerten, ohne sie zu ersetzen:

- **Licht nach Sonnenuntergang:** Der Schalter schaltet weiter wie gewohnt, Home Assistant dimmt oder schaltet zusätzlich je nach Tageszeit.
- **Bewegungslicht im Flur:** Kombiniere den Shelly mit einem Bewegungsmelder und einem Zeitfenster. Die Grundlage findest du in meinen [Home-Assistant-Automatisierungen](/posts/home-assistant-automatisierungen-einsteiger/).
- **Garagentor:** Der potentialfreie Kontakt des Shelly 1 Gen4 eignet sich für die Torsteuerung; in Home Assistant siehst du den Status und kannst das Tor per App öffnen.
- **Alte PowerNet-Kreise ablösen:** Wenn ein Aktor stirbt, ersetzt du ihn Schritt für Schritt durch einen Shelly, ohne die ganze Anlage anzufassen. Mehr dazu im [PowerNet-Artikel](/posts/busch-jaeger-powernet-knxd-home-assistant/).

## Typische Probleme beim Einbau

- **Shelly 1 Gen4 bleibt dunkel:** Meist fehlt der Neutralleiter oder die Sicherung ist noch drin. Prüfe zuerst, ob an L und N wirklich 230 Volt anliegen.
- **Schalter schaltet doppelt:** Der Schaltertyp in den Shelly-Einstellungen passt nicht zur Mechanik. Stelle auf Toggle beziehungsweise Edge um.
- **Home Assistant findet den Shelly nicht:** Achte darauf, dass Shelly und Home Assistant im selben Netzwerk beziehungsweise VLAN sind und mDNS nicht blockiert wird. Im Zweifel trägst du die IP manuell hinzu.
- **Licht flackert am Dimmer:** Mindestlast, dimmbare Leuchtmittel und Dimmmethode prüfen, notfalls Bypass einsetzen.
- **Zu wenig Platz:** Eine tiefere Schalterdose schafft Abhilfe. Quetsche keine Kabel, um das Modul irgendwie unterzubringen.

## Fazit

Shelly 1 Gen4 und Dimmer 2 sind für mich die pragmatischste Art, alte Lichtschalter smart zu machen. Die Optik bleibt, die Bedienung bleibt, und Home Assistant bekommt lokale Kontrolle ohne Cloud. Der Shelly 1 Gen4 ist die sichere Wahl für Ein-/Aus-Kreise und potentialfreie Anwendungen wie das Garagentor; der Dimmer 2 lohnt sich, wenn du dimmbare Lampen hast und die Mindestlast stimmt.

Die wichtigste Regel bleibt aber: Arbeiten an der Netzspannung sind nichts für schnelle Experimente. Sicherung raus, Spannung prüfen, im Zweifel Fachkraft holen. Dann ist der Einbau in einer halben Stunde erledigt.

*Du willst noch mehr aus deinen alten Schaltern herausholen? Im [PowerNet-Artikel](/posts/busch-jaeger-powernet-knxd-home-assistant/) zeige ich, wie ich die alte Anlage Schritt für Schritt ablöse, und in den [Home-Assistant-Automatisierungen](/posts/home-assistant-automatisierungen-einsteiger/) findest du passende Ideen für Licht und Bewegung.*

## Häufige Fragen

{{< faq >}}
