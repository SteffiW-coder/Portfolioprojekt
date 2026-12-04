# Nebenwirkungsmeldungen zu Semaglutid und Tirzepatid (2025)

Das Dashboard zeigt, wie viele Nebenwirkungsmeldungen von 2013 bis September 2026 bei der US-Arzneimittelbehörde FDA zu den Wirkstoffen Semaglutid (Ozempic, Wegovy, Rybelsus) und Tirzepatid (Mounjaro, Zepbound) eingegangen sind.

![Dashboard-Übersicht](images/dashboard_uebersicht_version2.png)

## Fragestellung / Ziel

Semaglutid und Tirzepatid sind Wirkstoffe, die in Diabetesmedikamenten eingesetzt werden, aber auch zum Abnehmen in umgangssprachlich sogenannten Abnehmspritzen. Da es immer wieder zu Lieferschwierigkeiten kommt und die Medikamente stark nachgefragt sind, wurden sie teilweise auch off-label verwendet. In Deutschland wird aktuell eine mögliche Kostenübernahme durch die gesetzlichen Krankenkassen diskutiert.

Das Dashboard soll einen Überblick geben:

- Wie viele Meldungen gibt es zu den beiden Wirkstoffen, und wie entwickeln sie sich über das Jahr?
- Wie oft wird der Wirkstoff als Auslöser verdächtigt und wie oft nur als Begleitmedikament genannt?
- Welche Nebenwirkungen und Begleitmedikamente werden am häufigsten gemeldet?
- Wofür werden die Wirkstoffe angewendet?

**Wichtig:** Meldedaten zeigen nicht, wie häufig eine Nebenwirkung tatsächlich auftritt. Mehr Meldungen bedeuten nicht automatisch ein gefährlicheres Medikament, das Präparat wird vielleicht nur häufiger verordnet. Gezählt werden deshalb immer **Berichte**, nicht Patient:innen.

## Datenquelle

- **openFDA Drug Adverse Event API** (FDA Adverse Event Reporting System, FAERS): https://open.fda.gov/apis/drug/event/
- **Lizenz:** öffentliche Daten der US-Regierung (Public Domain, siehe Nutzungsbedingungen auf open.fda.gov)
- **Zeitraum:** Eingangsdatum 01.01.2025 bis 31.12.2025; Zeitreihe über alle verfügbaren Jahre, Datenstand bis 30.09.2026
- **Umfang:**
  - 2025: 88.963 Berichte, 224.826 gemeldete Nebenwirkungen, 243.919 Medikamenten-Einträge
  - Zeitreihe: 4.457 Tageswerte mit insgesamt 292.468 Berichten zu beiden Wirkstoffen über alle Jahre

## Vorgehen

**Datenaufbereitung (Python/Visual Studio Code und Power Query/Power BI)**
- Download über die API mit Python (`requests`), pro Wirkstoff und Monat, als JSON (siehe `DataDownload.ipynb`)
- Umbau der verschachtelten Berichte in drei Tabellen und Bereinigung mit `pandas`: Duplikate entfernt, Codes in Klartext übersetzt, Alter einheitlich in Jahre umgerechnet, Schreibweisen vereinheitlicht 
(siehe `DataCleaning.ipynb`)
- Explorative Sichtung der Rohdaten und der bereinigten Tabellen, z. B. Untersuchung des Juli-Ausreißers (siehe `RawDataExploration.ipynb` und `DataExploration.ipynb`).
- In Power Query: Datentypen festgelegt (`id` als Text in allen Tabellen, `datum` als Datum)

**Datenmodell (Sternschema, Beziehungen)**

```
nebenwirkungen  *──1  berichte  1──*  medikamente
```

- `berichte` (eine Zeile pro Bericht) steht in der Mitte und filtert in einer Richtung die beiden anderen Tabellen
- `medikamente` enthält pro Bericht alle genannten Medikamente mit ihrer Rolle (verdächtig, Begleitmedikation, Wechselwirkung) und ihrem Anwendungsgebiet
- `nebenwirkungen` enthält pro Bericht alle gemeldeten Nebenwirkungen
- Die Zeitreihe `berichte_pro_tag` steht für sich, ohne Beziehung

**Wichtige DAX-Measures**

```dax
Berichte Semaglutid verdächtig =
CALCULATE(
    DISTINCTCOUNT(medikamente[id]),
    medikamente[wirkstoff] = "SEMAGLUTIDE",
    medikamente[rolle] = "verdächtig"
)

Anteil Semaglutid verdächtig =
DIVIDE([Berichte Semaglutid verdächtig], [Berichte Semaglutid alle])
```

Anteil Semaglutid schwerwiegend =
VAR alle =
    CALCULATE(DISTINCTCOUNT(medikamente[id]), medikamente[wirkstoff] = "SEMAGLUTIDE")
VAR schwerwiegend =
    CALCULATE(DISTINCTCOUNT(medikamente[id]), medikamente[wirkstoff] = "SEMAGLUTIDE", berichte[schwerwiegend] = "ja")
RETURN
    DIVIDE(schwerwiegend, alle)


## Ergebnisse

1. **Tirzepatid hat deutlich mehr Meldungen:** 2025 gingen 62.324 Meldungen zu Tirzepatid ein, mehr als doppelt so viele wie zu Semaglutid (27.475). 
2. **Juli-Ausreißer bei Semaglutid:** Im Juli 2025 gingen rund 12.000 Semaglutid-Meldungen ein, in den übrigen Monaten jeweils unter 2.000. Rund 10.000 davon kamen gebündelt an drei Tagen (15., 16. und 18.07.), zu 99 % von Novo Nordisk. 85 % dieser Meldungen sind nicht schwerwiegend, bei den übrigen Semaglutid-Meldungen nur 17,5 %. Das stützt die Vermutung, dass Novo Nordisk nicht schwerwiegende Fälle gesammelt nachgereicht hat.
3. **Unterschiede spiegeln eher die Meldepraxis wider:** Semaglutid wird häufiger nur als Begleitmedikament genannt (82,7 % vs. 95,3 % als Auslöser verdächtigt), und Semaglutid-Meldungen sind häufiger schwerwiegend (56,8 % vs. 20,7 %). Daraus lässt sich nicht auf die Sicherheit der Wirkstoffe schließen.
4. **Nebenwirkungen:** Bei beiden Wirkstoffen stehen Magen-Darm-Beschwerden weit oben (Übelkeit, Erbrechen, Durchfall, Verstopfung). Semaglutid: Off-Label-Gebrauch auf Platz 2 (12 %). Tirzepatid: Dosierungsfehler dominieren (19 % falsche Dosis verabreicht).
5. **Begleitmedikamente:** Semaglutid-Berichte nennen öfters Begleitmedikamente als Tirzepatid-Berichte (20,4 % vs. 9,0 %). Diabetes-Mittel werden bei Semaglutid etwa doppelt so häufig gemeldet (z. B. Metformin 36 % vs. 18 %), bei Tirzepatid stehen Schilddrüsenhormon und Antidepressivum weiter oben.
6. **Anwendungen:** Semaglutid wird am häufigsten bei Typ-2-Diabetes angewendet (31 %), gefolgt von Abnehmen (15 %). Bei Tirzepatid ist Abnehmen die häufigste bekannte Anwendung (26 %), Typ-2-Diabetes nur ca. 8 %. Bei beiden fehlt die Angabe sehr häufig.

## Ausblick

- Weitere Semaglutid-Spitzen prüfen: Sind es ebenfalls Sammellieferungen?
- Meldungen ins Verhältnis zu den Verordnungszahlen setzen
- Präparate vergleichen: Ozempic, Wegovy und Rybelsus bzw. Mounjaro und Zepbound
- Gemeldete Nebenwirkungen mit den bekannten Nebenwirkungen der häufigsten Begleitmedikamente abgleichen

## Projekt öffnen

Power BI Desktop (Windows) → Datei `NebenwirkungenvonAbnehmpräparatenbeiderFDA.pbip` öffnen.

Die Rohdaten sind nicht im Repository enthalten. Zum Neuladen einen kostenlosen API-Key bei openFDA beantragen, ihn in eine Datei `config.py` eintragen (`API_KEY = 'dein_key'`), die Notebooks der Reihe nach ausführen und in Power BI die Datenquellen auf den eigenen Ordner `data/processed/` setzen.

## Tools

Power BI, DAX, Power Query, Python (requests, pandas), Git