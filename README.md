# Familiewand

Een Nederlandstalige familie-hub als PWA: muurdashboard, agenda (met herhaling), boodschappen- en takenlijst, klusjes met punten, prikbord en een muurmodus voor een tablet aan de muur.

## Starten
```
python3 -m http.server 8080
```
Open daarna http://localhost:8080.

## Delen via Google Sheets (optioneel)
1. Plak `apps-script.gs` in een Google Sheet via Extensies → Apps Script.
2. Wijzig `SECRET_TOKEN`.
3. Implementeer als web-app (Uitvoeren als: Ikzelf, Toegang: Iedereen).
4. Vul op elk apparaat de URL en het token in bij Instellingen.

Bij gelijktijdige wijzigingen wint de laatste wijziging per item. Zonder sync blijft alles lokaal in de browser.
