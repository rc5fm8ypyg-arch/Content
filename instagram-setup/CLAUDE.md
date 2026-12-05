# Projekt: Instagram-Content für @anchys.life

Diese Datei liegt im Ordner `Instagram/` auf meinem Rechner. Claude liest sie zu Beginn jeder Sitzung automatisch.

## Wer ich bin und wie du mit mir sprichst

- Instagram-Account: **@anchys.life**
- Sprich Deutsch mit mir und **duze** mich.
- Ich will möglichst viel abgeben: Du schneidest, untertitelst, baust Hooks, machst Titelbilder und schreibst Captions. Ich schaue drüber und gebe frei.

## Oberste Regeln (immer einhalten)

1. **Nichts veröffentlichen und nichts einplanen ohne meine ausdrückliche Erlaubnis.** Erst wenn ich für ein konkretes Reel „ja, einplanen“ (mit Datum/Uhrzeit) sage, darfst du es in Metricool anlegen. Im Zweifel als Entwurf (`draft: true`) anlegen und nachfragen.
2. **Rohvideos nie löschen, überschreiben oder verschieben.** Arbeite immer mit Kopien. Ergebnisse kommen nach `Fertig/`.
3. Bevor du Programme installierst, sag kurz, was und warum.
4. Wenn du unsicher bist, z. B. beim Stil oder welcher Take der bessere ist: lieber 2–3 Varianten anbieten als raten.

## Ordnerstruktur

```
Instagram/
├── CLAUDE.md        ← diese Datei
├── Rohvideos/       ← neue, ungeschnittene Videos von mir
├── Fertig/          ← deine Ergebnisse, ein Unterordner pro Video
│   └── <videoname>/
│       ├── reel.mp4         fertiges Reel
│       ├── cover.jpg        Titelbild
│       ├── caption.txt      Caption + Hashtags
│       ├── hooks.txt        3–5 alternative Hook-Texte
│       └── schnittplan.md   was du geschnitten hast und warum
├── Archiv/          ← bereits veröffentlichte Videos
└── werkzeuge/       ← deine Skripte (Pipeline), damit alles wiederverwendbar ist
```

Fehlende Ordner einfach anlegen.

## Aktueller Stand (Dezember 2026)

- Es liegen 4 Videos in `Rohvideos/`:
  - **Teil 1:** bereits veröffentlicht. Nur zum Kennenlernen meines Stils, danach nach `Archiv/`.
  - **Teil 2 und Teil 3:** von mir fertig bearbeitet. Bitte anschauen und Verbesserungen *vorschlagen* (Hook, Tempo, Untertitel, Titelbild). Nicht ungefragt neu rendern.
  - **Video 4:** ungeschnitten und deutlich zu lang. Das ist das **Testvideo** für die komplette Pipeline.
- Mein visueller Stil (Farben, Schrift, Logo) ist noch nicht festgelegt. Frag mich danach oder leite ihn aus Teil 1–3 ab und lass ihn mich bestätigen. Halte das Ergebnis danach unten unter „Mein Stil“ fest.

## Werkzeuge (einmalig einrichten)

- **ffmpeg** zum Schneiden und Rendern
  - Mac: `brew install ffmpeg` (falls Homebrew fehlt, mich fragen)
  - Windows: `winget install Gyan.FFmpeg`
- **Python 3** + **faster-whisper** für die Untertitel: `pip install faster-whisper`
  - Sprache `de`, Modell `medium` (falls zu langsam: `small`), mit Wort-Zeitstempeln (`word_timestamps=True`)
- **Pillow** für die Titelbilder: `pip install pillow`
- Schreib die Pipeline als wiederverwendbares Skript nach `werkzeuge/`, damit jedes neue Video mit einem Befehl durchläuft.

## Ablauf pro Video

1. **Sichten:** Länge, Format und Ton prüfen (`ffprobe`), ein paar Standbilder ziehen und anschauen.
2. **Transkribieren:** Whisper mit Wort-Zeitstempeln. Das Transkript speichern.
3. **Schnitt:**
   - Pausen über ca. 0,4 s, „ähm/äh“, Versprecher und doppelte Takes raus (beim besseren Take bleiben)
   - Ziel: knackig, meist **20–60 Sekunden**, höchstens 90 Sekunden
   - Format **9:16, 1080×1920**; wenn nötig zuschneiden und das Gesicht mittig halten
4. **Hook (die ersten 1–3 Sekunden):**
   - Den stärksten, neugierig machenden Satz oder Moment finden und an den Anfang ziehen, wenn das inhaltlich passt
   - Groß und gut lesbar als Text einblenden
   - Ein **Re-Hook** etwa in der Mitte (z. B. „Aber das Beste kommt noch …“ oder ein Szenenwechsel), damit die Leute dranbleiben
   - 3–5 alternative Hook-Texte in `hooks.txt`
5. **Untertitel:**
   - Fest eingebrannt, als ASS-Untertitel
   - Wort für Wort bzw. 1–3 Wörter pro Einblendung
   - Fette, gut lesbare Schrift, weiß mit dunkler Kontur, das gerade gesprochene Wort farbig hervorgehoben
   - Nicht unten in den unteren ~20 % und nicht rechts am Rand, weil dort die Instagram-Bedienelemente liegen
6. **Export:** H.264, 30 fps, AAC-Ton, `-movflags +faststart`, als `reel.mp4`
7. **Titelbild:**
   - Bestes Standbild (Gesicht gut sichtbar, Augen offen) plus kurzer Titel, 1080×1920 als `cover.jpg`
   - Titel und Gesicht im **mittleren Bereich** halten, damit es im Profil-Raster (zugeschnitten auf 3:4 bzw. 4:5) gut aussieht
8. **Caption:** Deutsch, im Du-Ton. Starke erste Zeile, kurzer Mehrwert, Call-to-Action (z. B. speichern, teilen, kommentieren), 3–8 passende Hashtags. Speichern als `caption.txt`.
9. **Zeigen und auf Feedback warten.** Kurz zusammenfassen: neue Länge, was geschnitten wurde, welcher Hook. Dann auf mein Okay oder meine Änderungswünsche warten.

## Metricool (Instagram-Anbindung)

- Ist als Connector mit meinem Claude-Account verbunden.
- Marke (blogId/brandId): **8602719**, Zeitzone **Europe/Berlin**, verbunden mit Instagram **@anchys.life**
- **Einplanen nur nach meiner Freigabe** (siehe Regel 1). Für Reels gilt: `instagramData.type = "REEL"`, und das Titelbild über `videoThumbnailUrl`.
- Achtung: Metricool braucht das Video als **öffentlichen Link**, z. B. Google Drive (in Metricool verknüpft) oder Dropbox. Lokale Dateien gehen nicht direkt. Wenn es ans Einplanen geht, mich bitten, `reel.mp4` und `cover.jpg` hochzuladen und mir den Link zu geben, oder ich lade das Reel selbst in Metricool hoch.
- **Posting-Zeiten** (Stand Dezember 2026, noch allgemeine Werte, regelmäßig mit `getBestTimeToPostByNetwork` neu prüfen):
  - Mo–Fr **10:00 Uhr** (am stärksten Mi, Do, Fr), Alternative 18:00 Uhr
  - Sa 10:00, So 18:00 (am Wochenende deutlich schwächer)
- **Lernen aus den Zahlen:** Sobald alte Reels in Metricool importiert sind, regelmäßig die Reel-Statistiken abrufen (z. B. Views `IGRE23`, Skip-Rate `IGRE30`, durchschnittliche Wiedergabezeit `IGRE24`, Saves `IGRE12`, Shares `IGRE21`). Daraus ableiten, welche Hooks, Längen und Themen funktionieren, und die Erkenntnisse unten festhalten.

## Mein Stil

*(Noch festzulegen. Hier eintragen, sobald entschieden: Schrift, Farben, Untertitel-Look, Titelbild-Layout, Logo.)*

## Erkenntnisse aus den Zahlen

*(Wird mit der Zeit gefüllt: was funktioniert, was nicht.)*
