# Hebel-Bilanz als iPhone-App

## Einmalig online stellen (GitHub Pages, kostenlos)
1. Neues GitHub-Repo anlegen, z. B. `hebel-bilanz`.
2. Alle Dateien aus diesem Ordner hochladen (index.html, sw.js, manifest.webmanifest, die drei icon-PNGs).
3. Repo → Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)` → Save.
4. Nach ca. 1 Minute läuft die App unter `https://<dein-name>.github.io/hebel-bilanz/`.

Ohne Git geht es auch per Drag & Drop über Netlify Drop (app.netlify.com/drop): Ordner reinziehen, fertig.

Hinweis: Bei GitHub Pages im kostenlosen Plan ist das Repo öffentlich. Öffentlich ist dann nur der App-Code, deine Daten nicht. Die CSV wird nie hochgeladen.

## Aufs iPhone holen
1. Die URL in **Safari** öffnen (nicht in Chrome).
2. Teilen → „Zum Home-Bildschirm“.
3. Die App einmal online starten. Danach läuft sie auch offline.

## Benutzen
- Trade Republic: Profil → Kontoauszüge → Transaktionsexport → Zeitraum: alles → Teilen → „In Dateien sichern“.
- In der Hebel-App: „CSV laden“ → Datei auswählen. Die Buchungen werden auf dem Gerät gespeichert. Später nur noch „Neuen Export nachladen“ – doppelte Buchungen werden erkannt, ein kurzer Zeitraum (z. B. letzter Monat) reicht.

## Wo die Daten liegen
Nur im Speicher dieser Home-Screen-App auf dem iPhone. Sie werden weder mit dem Safari-Tab noch mit anderen Geräten geteilt.
Wenn du die App vom Home-Bildschirm löschst, sind Budget, Zuordnungen und manuelle Knock-outs weg. Der CSV-Export lässt sich jederzeit neu laden.

## Updates
Die Seite wird vom Branch `gh-pages` ausgeliefert. Nach einer Änderung an index.html in sw.js `VERSION` hochzählen und auf `main` und `gh-pages` pushen.
