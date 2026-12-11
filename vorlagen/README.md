# Vorlagen zum Kopieren

Die Vorlagen aus dem Vibecoding-Baukasten als echte Dateien. Kopier nichts aus dem PDF: Dabei gehen Einrückungen verloren, und `tests.yml` funktioniert dann nicht.

So kopierst du: Datei öffnen und den Knopf „Rohdatei kopieren“ (Copy raw file) benutzen. Markier nicht den angezeigten Text.

## Welche Datei wohin?

- [`spec.md`](spec.md): dein Bauplan (Baukasten 1.1). Speichern als `spec.md`, ganz oben im Projektordner. Nächstes Feature: neuer Abschnitt in derselben Datei.
- [`AGENTS-zusatz.md`](AGENTS-zusatz.md): Regeln für deine KI (Baukasten 2.1). Häng den Inhalt unten an deine `AGENTS.md` an. Ersetz die Datei nicht: Was schon drinsteht, bleibt. Gibt es noch keine `AGENTS.md`, leg sie ganz oben im Projektordner neu an.
- [`gitignore.txt`](gitignore.txt): was nie mitgespeichert wird (Baukasten 3.6). Speichern als `.gitignore`, mit Punkt vorn und ohne `.txt`, ganz oben im Projektordner.
- [`tests.yml`](tests.yml): GitHub startet deine Tests bei jedem Pull Request und bei jedem Push auf main (Baukasten 4.5). Speichern als `.github/workflows/tests.yml`. Name und Ordner müssen genau stimmen.
- [`saetze.md`](saetze.md): sechs Sätze an die KI. Die kommen nicht ins Projekt, die kopierst du in den Chat.

## Gut zu wissen

- Leitplanken sind Hinweise, keine Garantie. Prüfen bleibt nötig.
- Fragt deine KI, ob sie `.env` lesen darf: Nein. Welche Schlüssel es gibt, steht in `.env.example`. Dort stehen nur die Namen, nie die Werte.
- Ohne Testdateien meldet `node --test` auch grün. Grün zählt nur, wenn in der Ausgabe mehr als 0 Tests stehen.
- Die Zahlen hinter `@` in `tests.yml` sind Versionen. Welche gerade aktuell ist, steht in der Doku der jeweiligen Action.

Ausgabe 12/2026 · Stand 12.12.2026
