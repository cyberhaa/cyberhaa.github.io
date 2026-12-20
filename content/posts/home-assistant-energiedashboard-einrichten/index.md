---
title: 'Home Assistant Energiedashboard richtig einrichten: Solar, Netzbezug und Einspeisung'
seoTitle: 'Home Assistant Energiedashboard einrichten'
slug: home-assistant-energiedashboard-einrichten
date: '2026-12-19'
lastmod: '2026-12-19'
description: 'Home Assistant Energiedashboard einrichten: Solar, Netzbezug, Einspeisung und Kosten mit Hichi-Lesekopf und OpenDTU richtig zuordnen – Schritt für Schritt.'
summary: 'Home Assistant Energiedashboard einrichten: Solar, Netzbezug, Einspeisung und Kosten mit Hichi-Lesekopf und OpenDTU richtig zuordnen – Schritt für Schritt.'
categories:
- Smart Home
tags:
- Home Assistant
- Solar
- Smart Meter
alt: 'Home Assistant Energiedashboard mit Solarproduktion, Netzbezug und Einspeisung'
showTableOfContents: true
cardImage: true
faq:
- q: 'Welche Sensoren brauche ich für das Home Assistant Energiedashboard?'
  a: 'Du brauchst drei Energiezähler in kWh: den Gesamtertrag der Solaranlage (von OpenDTU oder dem Wechselrichter), den Zählerstand Bezug (meist 1.8.0) und den Zählerstand Einspeisung (meist 2.8.0) vom Smart-Meter-Lesekopf. Leistungssensoren in Watt gehören nicht ins Energiedashboard, sondern in Automatisierungen.'
- q: 'Warum fehlt die Einspeisung in meinem Energiedashboard?'
  a: 'Meistens wurde nur der Bezugszähler (1.8.0) eingetragen. Füge unter Netzverbrauch und Netzeinspeisung getrennt die beiden Zählerstände hinzu. Prüfe außerdem, ob die EDL21- oder Zähler-Integration beide Werte liefert – manche Zähler senden die Einspeisung erst nach dem Freischalten der INFO-Funktion.'
- q: 'Kann ich OpenDTU und den Hichi-Lesekopf gleichzeitig nutzen?'
  a: 'Ja, die beiden messen unterschiedliche Dinge: OpenDTU liefert die Solarproduktion auf dem Balkon, der Hichi-Lesekopf den Netzbezug und die Einspeisung am Stromzähler. Zusammen ergeben sie den Eigenverbrauch und die Autarkie.'
- q: 'Brauche ich einen Batteriespeicher im Energiedashboard?'
  a: 'Nur wenn du tatsächlich einen Speicher hast. Ohne Batterie lässt du das Feld einfach leer. Home Assistant rechnet Solarproduktion, Netzbezug und Einspeisung auch ohne Speicher korrekt aus.'
- q: 'Warum zeigt das Energiedashboard rückwirkend keine Werte?'
  a: 'Das Dashboard nutzt Langzeitstatistiken, die erst ab dem Zeitpunkt der Einrichtung gefüllt werden. Vergangene Monate tauchen nicht rückwirkend auf. Warte nach dem Speichern einen Tag, bis die ersten Kurven aussagekräftig sind.'
---

Das Energiedashboard ist für mich einer der besten Gründe, warum Home Assistant auf dem eigenen Server läuft. Man sieht auf einen Blick, was der Balkon produziert, was das Haus verbraucht und wie viel Strom tatsächlich ins Netz geht. Dafür braucht es keinen Cloud-Dienst und keine App eines Energieversorgers.

Allerdings lief es bei mir beim ersten Einrichten nicht sofort rund: Die Einspeisung fehlte, ein Sensor lieferte nur Watt statt Kilowattstunden, und ich war kurz davor, den falschen Zähler einzutragen. Hier ist die saubere Einrichtung – von den Sensoren bis zur Kostenanzeige.

## Was du für das Energiedashboard brauchst

Das Dashboard arbeitet mit Energiezählern, nicht mit Leistungswerten. Du brauchst also Sensoren, die Kilowattstunden (kWh) zählen und immer weiter steigen.

| Zweck | Sensor | Woher |
|-------|--------|-------|
| Solarproduktion | Gesamtertrag in kWh | [OpenDTU](/posts/balkonkraftwerk-opendtu-home-assistant/) oder Wechselrichter |
| Netzverbrauch | Zählerstand Bezug (meist 1.8.0) | [Smart Meter Lesekopf](/posts/smartmeter-hichi-in-homeassistant/) |
| Netzeinspeisung | Zählerstand Einspeisung (meist 2.8.0) | Smart Meter Lesekopf |
| Einzelgeräte (optional) | Energieverbrauch in kWh | Smarte Steckdose mit Messung, z. B. [Shelly Plug S *](https://amzn.to/4utK5fm) |

Die Hardware für die ersten drei Zeilen ist überschaubar: Ein [SmartMeterReader USB, IR Lesekopf *](https://amzn.to/4cnVF5N) für den Zählerkasten und ein [OpenDTU-Board *](https://link.amazon/B07YXHnc1) für den Wechselrichter reichen aus. Falls du noch keinen Lesekopf hast, ist der [Hichi am Stromzähler](/posts/smartmeter-hichi-in-homeassistant/) der aufwendigste Teil – der Rest ist Klickarbeit.

## Schritt 1: Die richtigen Sensoren finden

Bevor du im Dashboard herumklickst, prüfe in Home Assistant, welche Sensoren dir deine Geräte überhaupt anbieten. Geh auf **Einstellungen → Geräte & Dienste** und öffne dort die Integration deines Stromzählers (bei mir EDL21) sowie OpenDTU.

Wichtig sind diese drei Eigenschaften:

- **Einheit:** `kWh`, nicht `W` oder `Wh`.
- **Geräteklasse:** Energie.
- **Zustandsklasse:** `total_increasing` – also ein Zählerstand, der nur nach oben geht.

Typische Namen sind `sensor.stromzaehler_zaehlerstand_bezug`, `sensor.stromzaehler_zaehlerstand_einspeisung` und etwas wie `sensor.opendtu_wechselrichter_gesamtenergie`. Die genauen Entitäts-IDs hängen von deiner Benennung ab, deshalb lohnt ein Blick unter **Entwicklerwerkzeuge → Zustände**.

Ein häufiger Fehler: Für die Solarproduktion wird der Sensor „Aktuelle Leistung“ in Watt eingetragen. Der zeigt zwar schön an, wie viel gerade vom Balkon kommt, ist für das Energiedashboard aber unbrauchbar. Nimm immer den Gesamtertrag in kWh. Falls dein Wechselrichter nur einen Tagesertrag liefert, der sich um Mitternacht zurücksetzt, ist das ebenfalls der falsche Sensor – dann brauchst du einen Gesamtzähler oder einen Helfer, der die Tageswerte aufsummiert.

## Schritt 2: Das Energiedashboard konfigurieren

Öffne in Home Assistant links in der Seitenleiste **Energie** und klick oben rechts auf **Energie konfigurieren** (je nach Version heißt der Button ähnlich). Dort trägst du nacheinander ein:

1. **Solarproduktion:** den Gesamtertrag deiner Solaranlage. Bei mir ist das der OpenDTU-Gesamtertrag in kWh.
2. **Netzverbrauch:** den Zählerstand Bezug (1.8.0). Das ist der Strom, den du aus dem Netz kaufst.
3. **Netzeinspeisung:** den Zählerstand Einspeisung (2.8.0). Das ist der Solarstrom, den du verschenkst oder vergütet bekommst.
4. **Batteriespeicher:** nur ausfüllen, wenn du eine Batterie hast. Bei einem reinen Balkonkraftwerk bleibt das leer.
5. **Einzelgeräte:** optional smarte Steckdosen, die den Verbrauch einzelner Geräte zählen.

Speichere danach die Konfiguration. Die ersten Werte erscheinen meist erst nach ein paar Minuten, aussagekräftige Tageskurven nach ein bis zwei Tagen.

## Schritt 3: Bezug, Einspeisung und Eigenverbrauch verstehen

Am Anfang verwirrt der Unterschied zwischen Zählerstand und aktueller Leistung. Der Hichi-Lesekopf liefert beides:

- **Zählerstand Bezug und Einspeisung** sind die großen, stetig steigenden kWh-Zähler. Sie gehören ins Energiedashboard.
- **Aktuelle Leistung** ist der Momentanwert in Watt. Ist er positiv, beziehst du Strom aus dem Netz. Ist er negativ, speist du gerade Solarstrom ein. Diesen Sensor nutzt du für Automatisierungen, etwa für die [Solar-Überschuss-Automatisierung](/posts/strom-sparen-home-assistant/).

Das Dashboard rechnet aus den drei Zählern den Eigenverbrauch aus: Alles, was deine Solaranlage produziert und nicht ins Netz fließt, hast du selbst verbraucht. Ein Beispiel für einen sonnigen Tag:

| Wert | Beispiel |
|------|----------|
| Solarproduktion | 4,0 kWh |
| Davon ins Netz eingespeist | 1,0 kWh |
| Selbst verbraucht | 3,0 kWh |
| Hausverbrauch gesamt | 3,5 kWh |
| Autarkiegrad | rund 86 % |

Du musst diese Werte nicht selbst berechnen – Home Assistant zeigt Eigenverbrauch, Autarkie und Kosten automatisch an. Wichtig ist nur, dass Bezug und Einspeisung getrennt eingetragen sind. Wer beide Zahlen in einen Topf wirft oder die Einspeisung ganz vergisst, bekommt völlig falsche Ergebnisse.

## Schritt 4: Strompreis, Vergütung und Einzelgeräte

Damit das Dashboard auch in Euro aussagekräftige Zahlen liefert, trägst du unter den Energiekosten deinen Arbeitspreis pro kWh ein, zum Beispiel 32 Cent. Für die Einspeisung hinterlegst du die Einspeisevergütung – bei Balkonkraftwerken liegt sie je nach Inbetriebnahme oft nur bei wenigen Cent pro kWh. So siehst du sofort, dass sich Eigenverbrauch deutlich mehr lohnt als Einspeisen.

Wenn du einzelne Verbraucher messen willst, nimm smarte Steckdosen mit Leistungsmessung und trage sie unter **Einzelgeräte** ein. Besonders spannend sind Geräte, die viel oder lange laufen: Waschmaschine, Trockner, Fernseher, Gaming-PC oder Drucker. Welche Standby-Fresser ich damit entlarvt habe, steht in [Strom sparen mit Home Assistant](/posts/strom-sparen-home-assistant/).

## Schritt 5: Typische Fehler und wie du sie behebst

- **Watt statt kWh eingetragen:** Das Dashboard akzeptiert nur Energiezähler. Wechsle auf den Gesamtertrag beziehungsweise den Zählerstand.
- **Einspeisung fehlt:** Prüfe, ob der Zählerstand 2.8.0 in der EDL21-Integration auftaucht. Manche Zähler senden die Einspeisung erst, wenn die INFO-Funktion per PIN freigeschaltet ist.
- **Werte stehen still:** Kontrolliere, ob MQTT beziehungsweise die USB-Verbindung noch läuft und der Sensor neue Werte bekommt. Bei OpenDTU hilft ein Blick ins Webinterface.
- **Doppelte Werte:** Trage nicht sowohl Bezug als auch Einspeisung als „Netzverbrauch“ ein. Bezug und Einspeisung sind zwei getrennte Felder.
- **Keine Werte für die Vergangenheit:** Langzeitstatistiken starten erst mit der Einrichtung. Rückwirkend werden keine Monate ergänzt.

## Bonus: Vom Dashboard zur Automatisierung

Wenn die Zähler sauber laufen, ist der Weg zur Automatisierung kurz. Nutze für Schaltentscheidungen aber nicht die kWh-Zähler, sondern die aktuelle Leistung. Ein Beispiel: Fällt die Leistung am Stromzähler unter minus 150 Watt, läuft gerade genug Überschuss für die Ladestation oder die Waschmaschinen-Erinnerung. Die passenden YAML-Beispiele findest du in meinen Artikeln zu [OpenDTU](/posts/balkonkraftwerk-opendtu-home-assistant/) und [Strom sparen](/posts/strom-sparen-home-assistant/).

## Fazit

Das Energiedashboard ist in einer halben Stunde eingerichtet, wenn man die richtigen Sensoren erwischt. Die drei wichtigsten Zutaten sind der Gesamtertrag der Solaranlage, der Zählerstand Bezug und der Zählerstand Einspeisung – alles in kWh, nicht in Watt. Danach siehst du tagesaktuell, wie viel Solarstrom du selbst nutzt und wann sich Verbraucher wirklich lohnen.

Gerade im Winter, wenn ohnehin wenig vom Balkon kommt, ist das Dashboard Gold wert: Du erkennst sofort, ob ein grauer Tag noch 0,2 kWh bringt oder ob die Anlage ein Problem hat. Was du in den dunklen Monaten sinnvoll mit dem wenigen Ertrag machst, steht in [Balkonkraftwerk im Winter](/posts/balkonkraftwerk-im-winter/).

## Häufige Fragen

{{< faq >}}
