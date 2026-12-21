# Daten-Agent

Web-App: CSV-, Excel- oder JSON-Daten laden und per Chat analysieren.  
Ein Agent (Google Gemini oder Groq) rechnet **im Browser** nach, zeigt Tabellen und zeichnet Diagramme.

**Daten und API-Key bleiben auf dem Gerät.** Nur Fragen, Spalteninfos und Rechenergebnisse gehen an den KI-Anbieter.

## Demo starten

1. Repository klonen oder Dateien herunterladen
2. Lokal einen statischen Server starten (Service Worker braucht `http://` / `https://`, nicht `file://`):

```bash
# Python
python3 -m http.server 8080

# oder Node
npx --yes serve -p 8080
```

3. Im Browser öffnen: [http://localhost:8080](http://localhost:8080)
4. API-Key unter **Einstellungen** eintragen:
   - [Google AI Studio](https://aistudio.google.com/) (Gemini)
   - [Groq Console](https://console.groq.com/keys) (Groq)
5. **Beispieldaten** laden oder eigene Datei wählen, dann Fragen stellen

### GitHub Pages

Settings → Pages → Source: Deploy from branch → Branch `main`, Ordner `/ (root)`.  
Nach dem Publish die Seiten-URL öffnen (HTTPS).

## Funktionen

- Dateien: CSV, TSV, Excel (`.xlsx`/`.xls`), JSON
- Link laden (öffentliche CSV / Google Sheets)
- Chat mit Tool `run_js` (Web Worker, 10-s-Timeout)
- Diagramme (Chart.js), Tabellen, Bericht als HTML
- Bilder anhängen (Vision, bevorzugt Gemini)
- Hell/Dunkel, Session in IndexedDB, Offline-Cache (`sw.js`)
- Automatische Fehlerkorrektur und „Nochmal versuchen“
- Code-Beispiele zum Kopieren und als Beispiel-Fragen

## Dateien

| Datei | Inhalt |
|--------|--------|
| `index.html` | App (UI, Logik, Bibliotheken per CDN) |
| `sw.js` | Service Worker (Netzwerk zuerst, Offline-Cache) |
| `README.md` | Diese Anleitung |

Optionale lokale Fallbacks (wenn CDN blockiert): Ordner `libs/` mit  
`chart.umd.min.js`, `papaparse.min.js`, `xlsx.full.min.js`.

## Datenschutz

- Key optional in `localStorage`
- Rohdaten verlassen den Rechner nicht
- An den Anbieter: Frage, Spalten/Typen, erste Zeilen, Daten-Check, Rechenergebnisse
- Bei kostenlosen Tarifen die Bedingungen des Anbieters lesen

## Lizenz

MIT — siehe `LICENSE`
