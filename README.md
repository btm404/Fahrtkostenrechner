# Fahrtkostenrechner

Sprit-, Strom- und Verschleißkosten einer Fahrt – mit Fahrzeugklassen,
Aufteilung auf Personen und Pendelkosten. Als einzelnes HTML-Dokument, ohne
Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://btm404.github.io/Fahrtkostenrechner/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Strecke** | Entfernung einfach oder hin und zurück, Aufteilung auf mehrere Personen, Maut, Parken und Fähre als Zusatzkosten |
| **Fahrzeug** | Benzin, Diesel oder Strom; fünf Fahrzeugklassen mit Richtwerten für den Verbrauch, eigener Verbrauch eintragbar |
| **Energiepreis** | Vorbelegte Durchschnittspreise, durch den eigenen Preis ersetzbar; bei Strom Laden zu Hause oder Schnellladen mit Ladeverlusten |
| **Verschleiß** | Wahlweise zuschaltbar: Werkstatt, Verschleißteile und Reifen anteilig je Kilometer, Richtwert je Klasse oder eigener Wert |
| **Pendeln** | Hochrechnung auf Monat und Jahr nach Fahrtagen pro Woche und Wochen pro Jahr, auch je Person |

---

## Bedienung

Entfernung, Antrieb und Fahrzeugklasse wählen – alle Ergebnisse aktualisieren
sich bei jeder Eingabe. Die Klasse belegt Verbrauch und Verschleiß mit
Richtwerten vor; beide Felder lassen sich überschreiben. Preise und
Ladeverluste sind ebenfalls vorbelegt und werden durch eigene Werte ersetzt.
Dezimalzahlen mit Komma oder Punkt.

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

Vorbelegte Preise: Super E10 1,939 €/l und Diesel 2,170 €/l (ADAC-Monatsmittel
November 2026), Haushaltsstrom 37 ct/kWh (BDEW, Durchschnitt 2026),
Schnellladen 61 ct/kWh (Lichtblick-Ladesäulencheck, November 2026).
Ladeverluste vorbelegt mit 10 % zu Hause und 5 % beim Schnellladen (ADAC 2026:
Wallbox 5–7 %, Haushaltssteckdose 13–24 %). Der Verbrauch ist als Wert laut
Bordcomputer gemeint, also ohne Ladeverluste.

Richtwerte je Fahrzeugklasse (gerundete Praxiswerte, keine Herstellerangaben;
Verschleiß orientiert an ADAC-Werkstattkosten für Inspektion, Verschleiß und
Reifen bei 15.000 km im Jahr, größere Klassen fortgeschrieben):

| Klasse | Benzin l/100 km | Diesel l/100 km | Strom kWh/100 km | Verschleiß ct/km |
|--------|-----------------|-----------------|------------------|------------------|
| Kleinwagen | 5,8 | 4,7 | 15 | 4,5 |
| Kompaktklasse | 6,5 | 5,2 | 17 | 5,0 |
| Mittelklasse | 7,2 | 5,8 | 18 | 5,5 |
| SUV | 8,0 | 6,6 | 20 | 6,0 |
| Van / Transporter | 9,0 | 7,8 | 24 | 6,5 |

Der Verschleiß-Richtwert gilt für alle Antriebe gleich. Für Elektroautos ist er
eher hoch angesetzt: Inspektionen sind laut ADAC-Stichprobe (Januar 2026) im
Schnitt rund ein Drittel günstiger als bei vergleichbaren Verbrennern.

Nicht berücksichtigt: Wertverlust, Versicherung, Steuer und
Finanzierung (keine Vollkostenrechnung).

Stand: Dezember 2026. Quellen: ADAC (Kraftstoffpreise, Ladeverluste,
Autokosten, Inspektionskosten E-Auto vs. Verbrenner), BDEW-Strompreisanalyse 08/2026, Lichtblick-Ladesäulencheck 2026.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Vollständig offline lauffähig; keine Online-Abrufe.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- `index.html` ist minifiziert.

---

## Schriften

- Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
- Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten. Siehe [LICENSE](LICENSE).
[Übersicht & Datenschutz](https://btm404.github.io/)
