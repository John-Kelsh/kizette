# KIZETTE – Texte ändern ohne HTML zu editieren

Der Rest der Seite (Layout, Farben, Panels, CSS) bleibt unangetastet.
Nur der Text in den drei Panels kommt aus textdateien.

## Dateien

- `index.html` – die Seite. Enthält nur noch drei Platzhalter:
  `data-register="past"`, `"science"`, `"fiction"`.
- `content/01-past.md` – Text im Panel „past" (Vergangenheit)
- `content/02-science.md` – Text im Panel „science" (Gegenwart)
- `content/03-fiction.md` – Text im Panel „fiction" (Zukunft)

## So änderst du den Text

1. Die passende `.md`-datei im Ordner `content/` öffnen.
2. Text einfach ersetzen oder ergänzen. Jede leere Zeile trennt einen Absatz.
3. Speichern.
4. Auf der Seite einmal neu laden (F5). Fertig.

Die Dateien sind normaler Text. Kein HTML, keine Formatierung nötig.

## Unterstützte Textformatierung (optional)

- Zeilenumbrüche: leere Zeile = neuer Absatz (`<p>`)
- `**fett**` – fett
- `*kursiv*` – kursiv
- `` `Code` `` – monospace
- `[Text](https://example.com)` – Link
- `- Punkt` – Liste (mehrere aufeinanderfolgende Zeilen)

Alles andere wird wörtlich angezeigt. Sonderzeichen wie `<`, `>`, `&`
werden automatisch korrekt behandelt.

## Wichtig: Dateien über einen HTTP-Server öffnen

Ein direktes Öffnen per `file://` (doppelklick auf index.html) funktioniert
nicht, weil Browser `fetch` für lokale Dateien sperren. Verwende einen der
Wege:

**A) Lokaler Test**
```
cd kizette-textworkaround
python3 -m http.server 8000
```
Dann im Browser: `http://localhost:8000/`

**B) GitHub Pages (der eigentliche Weg)**
Die drei Dateien zusammen mit `index.html` in den Repo hochladen.
GitHub Pages liefert sie als statische Dateien, `fetch` funktioniert dann.

### Hochladen per git

```
cd kizette
git add index.html content/
git commit -m "Texte aus content/*.md laden"
git push
```

Danach bricht GitHub Pages die Seite in ~1 Minute neu auf.

## Verhalten bei Problemen

- Eine `.md`-datei fehlt oder ist defekt: nur dieses Panel zeigt
  „Text konnte nicht geladen werden". Die anderen Panels bleiben normal.
- JavaScript aus: Die Texte stehen direkt im HTML und werden angezeigt.
- Cache: Bei älteren Browsern kann der Browser eine alte .md-datei cachen.
  Strg+F5 (Mac: Cmd+Shift+R) erzwingt einen frischen Laden.

## Falls du die Texte später direkt im HTML bearbeiten willst

Die Texte liegen sowohl im HTML (für den Fall ohne JavaScript) als auch in
den `.md`-dateien. Wenn du nur HTML änderst, gilt das erst nach dem nächsten
Laden – der JS-Code überschreibt den HTML-Text bei jeder Seite. Bearbeite
also die `.md`-dateien.