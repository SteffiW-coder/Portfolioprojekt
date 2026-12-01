# Nebenwirkungsmeldungen zu Semaglutid und Tirzepatid (2025)

Das Dashboard zeigt, wie viele Nebenwirkungsmeldungen 2025 bei der US-Arzneimittelbehörde FDA zu den Wirkstoffen Semaglutid (Ozempic, Wegovy, Rybelsus) und Tirzepatid (Mounjaro, Zepbound) eingegangen sind.

![Dashboard-Übersicht](images/dashboard_uebersicht.png)

## Fragestellung / Ziel

Semaglutid und Tirzepatid sind Wirkstoffe, die in Diabetesmedikamenten eingesetzt werden, aber auch zum Abnehmen in umgangssprachlich sogenannten Abnehmspritzen. Da es immer wieder zu Lieferschwierigkeiten kommt und die Medikamente stark nachgefragt sind, wurden sie teilweise auch off-label verwendet. In Deutschland wird aktuell eine mögliche Kostenübernahme durch die gesetzlichen Krankenkassen diskutiert.

Das Dashboard soll einen Überblick geben:

- Wie viele Meldungen gibt es zu den beiden Wirkstoffen, und wie entwickeln sie sich über das Jahr?
- Wie oft wird der Wirkstoff als Auslöser verdächtigt und wie oft nur als Begleitmedikament genannt?
- Welche Nebenwirkungen und Begleitmedikamente werden am häufigsten gemeldet? *(in Arbeit)*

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

## Ergebnisse

1. **Tirzepatid hat deutlich mehr Meldungen:** 2025 gingen 62.324 Meldungen zu Tirzepatid ein, mehr als doppelt so viele wie zu Semaglutid (27.475). 
2. **Semaglutid wird öfter nur als Begleitmedikament genannt:** Tirzepatid ist in 95,3 % seiner Meldungen als Auslöser verdächtigt, Semaglutid nur in 82,7 %.
3. **Juli-Ausreißer bei Semaglutid:** Im Juli gingen 12.093 Semaglutid-Meldungen ein statt sonst rund 1.400. Die Auswertung zeigt, dass es sich vermutlich um eine Sammellieferung von Novo Nordisk handelt: 86 % der Juli-Meldungen gingen an drei Tagen ein (15., 16. und 18.07.), davon stammten 99 % von Novo Nordisk und 89 % von US-Verbraucher:innen.
4. **Einfluss des Suchfelds auf die Datenmenge:** Die Suche über das Feld `activesubstancename` liefert 111.228 Semaglutid-Berichte (alle Jahre), die Suche über das von openFDA nachträglich ergänzte Feld `generic_name` nur 73.001. Für die Analyse wurde daher `activesubstancename` verwendet.

## Projekt öffnen

Power BI Desktop (Windows) → Datei `NebenwirkungenvonAbnehmpräparatenbeiderFDA.pbip` öffnen.

Die Rohdaten sind nicht im Repository enthalten. Zum Neuladen einen kostenlosen API-Key bei openFDA beantragen, ihn in eine Datei `config.py` eintragen (`API_KEY = 'dein_key'`), die Notebooks der Reihe nach ausführen und in Power BI die Datenquellen auf den eigenen Ordner `data/processed/` setzen.

## Tools

Power BI, DAX, Power Query, Python (requests, pandas), Git