# Fahrtkostenrechner

Sprit-, Strom- und Verschleißkosten einer Fahrt – mit Fahrzeugklassen,
Aufteilung auf Personen und Pendelkosten. Als einzelnes HTML-Dokument, ohne
Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Fahrtkostenrechner/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Strecke** | Entfernung einfach oder hin und zurück, Aufteilung auf mehrere Personen, Maut, Parken und Fähre als Zusatzkosten |
| **Fahrzeug** | Benzin, Diesel oder Strom; fünf Fahrzeugklassen mit Richtwerten für den Verbrauch, eigener Verbrauch eintragbar |
| **Energiepreis** | Vorbelegte Durchschnittspreise, durch den eigenen Preis ersetzbar; bei Strom Laden zu Hause oder Schnellladen mit Ladeverlusten |
| **Verschleiß** | Wahlweise zuschaltbar: Werkstatt, Verschleißteile und Reifen anteilig je Kilometer, Richtwert je Klasse oder eigener Wert |
| **Pendeln** | Hochrechnung auf Monat und Jahr nach Fahrtagen pro Woche und Wochen pro Jahr, auch je Person |
| **Drucken & Teilen** | Ergebnisbericht als Druck oder PDF; Link mit den eigenen Eingaben |

---

## Bedienung

Entfernung, Antrieb und Fahrzeugklasse wählen – alle Ergebnisse aktualisieren
sich bei jeder Eingabe. Die Klasse belegt Verbrauch und Verschleiß mit
Richtwerten vor; beide Felder lassen sich überschreiben. Preise und
Ladeverluste sind ebenfalls vorbelegt und werden durch eigene Werte ersetzt.
Dezimalzahlen mit Komma; große Zahlen erhalten beim Verlassen des Feldes
Tausenderpunkte.

„Drucken / als PDF“ öffnet den Druckdialog mit einem Ergebnisbericht auf A4.
„Teilen“ erzeugt einen Link mit den Eingaben hinter „#“ – dieser Teil wird
nicht an einen Server übertragen.

Sämtliche Berechnungen laufen ausschließlich im Browser; Eingaben werden weder
gespeichert noch übertragen.

---

## Annahmen & Grenzen

Unverbindliche Modellrechnung. Preise, Verbräuche und Verschleiß sind
Richtwerte; die tatsächlichen Kosten hängen von Fahrzeug, Fahrweise, Strecke
und Tarif ab. Eigene Werte ergeben das genaueste Ergebnis.

Rechnung:

- Strecke = Entfernung × 1 (einfach) bzw. × 2 (hin und zurück)
- Energie = Strecke × Verbrauch / 100
- Strom aus dem Netz = Energie / (1 − Ladeverlust)
- Energiekosten = Menge × Preis
- Verschleiß = Strecke × ct/km / 100
- Summe = Energiekosten + Verschleiß + Maut/Parken/Fähre; je Person = Summe / Personen
- Pendeln: Fahrten pro Jahr = Fahrtage pro Woche × Wochen pro Jahr;
  Jahr = Summe × Fahrten; Monat = Jahr / 12

Vorbelegte Preise: Super E10 1,939 €/l und Diesel 2,170 €/l (ADAC,
Monatsmittel November 2026), Haushaltsstrom 37 ct/kWh (BDEW, Durchschnitt
2026), Schnellladen 61 ct/kWh (Lichtblick-Ladesäulencheck 2026, Tarife ohne
Grundgebühr, erhoben im September 2026).

Ladeverluste: ADAC-Messung 08/2026 an fünf E-Autos – Wallbox 11 kW
5,1–7,0 %, Haushaltssteckdose 12,7–24,2 %; Schnellladen laut ADAC 05/2025
5–15 %, vor allem für das Aufheizen eines kalten Akkus. Vorbelegt: zu Hause
10 % (Puffer für kalte Tage), Schnellladen 5 % (warmer Akku). Der Verbrauch
ist als Wert laut Bordcomputer gemeint, also ohne Ladeverluste.

Richtwerte je Fahrzeugklasse. Verbrauch: gerundete Praxiswerte, keine
Herstellerangaben. Verschleiß: Werkstattkosten der ADAC-Autokostenrechnung
2026 (Inspektion, Verschleißreparaturen, Reifen; Neuwagen, 5 Jahre,
15.000 km im Jahr), umgerechnet mit ct/km = €/Monat × 12 / 15.000 × 100
= €/Monat × 0,08. Beispiele: Dacia Sandero 51 € = 4,1 ct, Opel Corsa
Electric 64 € = 5,1 ct, Opel Corsa 1.2 76 € = 6,1 ct, VW Golf 1.5 TSI
65 € = 5,2 ct, VW ID.3 Pro 64 € = 5,1 ct, Škoda Octavia Combi 80 € = 6,4 ct,
VW Tiguan meist 71–94 € = 5,7–7,5 ct, VW Multivan 83 € = 6,6 ct.

| Klasse | Benzin l/100 km | Diesel l/100 km | Strom kWh/100 km | Verschleiß ct/km |
|--------|-----------------|-----------------|------------------|------------------|
| Kleinwagen | 5,8 | 4,7 | 15 | 5,0 |
| Kompaktklasse | 6,5 | 5,2 | 17 | 5,0 |
| Mittelklasse | 7,2 | 5,8 | 18 | 6,5 |
| SUV | 8,0 | 6,6 | 20 | 6,5 |
| Van / Transporter | 9,0 | 7,8 | 24 | 6,5 |

Der Verschleiß-Richtwert gilt für alle Antriebe gleich: Inspektionen sind bei
E-Autos laut ADAC-Stichprobe (veröffentlicht 03.02.2026) im Schnitt rund ein
Drittel günstiger, in der ADAC-Autokostenrechnung liegen ihre
Werkstattkosten samt Reifen trotzdem etwa auf Verbrenner-Niveau. Ältere
Fahrzeuge und Premiummarken liegen oft deutlich höher.

Pendeln: vorbelegt 44 Wochen – 52 Wochen abzüglich 30 Urlaubstagen
(6 Wochen) und rund 10 Feiertagen (2 Wochen).

Nicht berücksichtigt: Wertverlust, Versicherung, Steuer, Finanzierung und
CO₂ (keine Vollkostenrechnung).

Stand: Dezember 2026. Quellen: ADAC (Kraftstoffpreise November 2026,
Ladeverluste 08/2026 und 05/2025, Autokosten 2026, Inspektionskosten E-Auto
und Verbrenner 02/2026), BDEW-Strompreisanalyse Herbst 2026,
Lichtblick-Ladesäulencheck 2026.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Vollständig offline lauffähig; keine Online-Abrufe.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- `index.html` ist minifiziert.

---

## Schriften

- Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
- Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
