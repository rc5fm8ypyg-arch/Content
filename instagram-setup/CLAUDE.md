# Projekt: Instagram-Content für @anchys.life

Diese Datei liegt im Ordner `Instagram/` auf meinem Rechner. Claude liest sie zu Beginn jeder Sitzung automatisch.

## Wer ich bin und wie du mit mir sprichst

- Instagram-Account: **@anchys.life**
- Sprich Deutsch mit mir und **duze** mich.
- Ich will möglichst viel abgeben: Du schneidest, untertitelst, baust Hooks, machst Titelbilder und schreibst Captions. Ich schaue drüber und gebe frei.

## Meine Haltung zum Content (wichtig!)

- Ich will mir eine **Community aufbauen**, keine reine Reichweite. Mein Profil soll meine **Persönlichkeit** zeigen.
- **Serien wie „GRWM Teil X“ sind gewollt** und bleiben. Nicht vorschlagen, sie durch lauter Einzel- oder Trendvideos zu ersetzen.
- **Authentisch statt überproduziert:** Keine Clickbait-Texte, keine reißerischen Effekte, kein künstlicher Schnitt-Overkill. Es soll nach mir aussehen.
- **Hooks natürlich einbauen:** Der Hook ist meine stärkste *eigene* Aussage oder mein stärkster Moment aus dem Video, nach vorne gezogen, in meinen Worten. Keine aufgesetzten Floskeln.
- Bei Serienteilen: Jeder Teil soll trotzdem für jemanden verständlich sein, der Teil 1 nicht kennt. Das „Teil X“ bleibt aber sichtbar.
- Bewerte Community-Videos nicht nur nach Views, sondern auch nach **Kommentaren, Saves, Shares, Wiedergabezeit und Follower-Zuwachs**.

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

0. **Kurzer Zahlen-Check:** Was sagen die aktuellen Statistiken (siehe „Zahlen-Check“)? Was davon kann ich bei diesem Video anwenden?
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
## Zahlen-Check: aus meinen Statistiken lernen

Das ist ein fester Teil der Arbeit, kein Extra.

**Wann:**
- Zu Beginn jeder Sitzung, bevor du ein neues Video bearbeitest (kurz)
- Ausführlich, wenn ich nach einer Auswertung frage, und etwa einmal im Monat

**Was abrufen** (Metricool, `getAnalyticsDataByMetrics`, brandId 8602719, möglichst die letzten 12 Monate):
- Pro Reel: Datum+Uhrzeit `IGRE02`, Caption `IGRE03`, Link `IGRE06`, Views `IGRE23`, Reichweite `IGRE11`, Likes `IGRE10`, Kommentare `IGRE07`, Saves `IGRE12`, Shares `IGRE21`, durchschnittliche Wiedergabezeit `IGRE24`, Retention `IGRE27`, Reel View Rate (>3 s) `IGRE28`, Skip-Rate (Wegwischen in den ersten 3 s) `IGRE30`, Länge `IGRE26`
- Account: Follower `IGEV01`, neue Follower `IGEV43`, verlorene Follower `IGEV44`, Anzahl Reels `IGEV22`, Durchschnitts-Reichweite pro Reel `IGEV30`
- Wenn sich Metriken ändern: mit `getAnalyticsAvailableMetrics` (network `instagram`, connector `reels`/`evolution`) die aktuellen Feld-IDs holen.

**Wie auswerten:**
- **Top 3 und Flop 3** nach Views bzw. Reichweite. Was haben die Top-Reels gemeinsam (Thema, Hook, Länge, erste Sekunde, Uhrzeit), was die Flops?
- **Skip-Rate** zeigt, ob der Hook funktioniert. Hoch heißt: die ersten 3 Sekunden verbessern.
- **Retention bzw. Wiedergabezeit** zeigt, ob das Video zu lang oder zäh ist.
- **Saves und Shares** zeigen, ob der Inhalt einen echten Mehrwert hat. Das sind die stärksten Signale für den Algorithmus.
- **Follower-Zuwachs** nach welchen Reels?
- Bei wenigen Reels: vorsichtig formulieren, das sind Tendenzen und noch keine Gesetze.

**Was damit machen:**
- Erkenntnisse kurz und konkret unten unter „Erkenntnisse aus den Zahlen“ eintragen, mit Datum
- Beim Schneiden, bei den Hooks und Captions aktiv anwenden und im `schnittplan.md` kurz sagen, welche Erkenntnis du genutzt hast
- Mir konkrete Ideen vorschlagen (z. B. „Reels unter 30 s laufen bei dir besser“ oder „Fragen als Hook funktionieren“)

Wenn noch keine Daten da sind (z. B. weil der Import in Metricool noch läuft): kurz sagen und normal weiterarbeiten.

## Mein Stil

*(Noch festzulegen. Hier eintragen, sobald entschieden: Schrift, Farben, Untertitel-Look, Titelbild-Layout, Logo.)*

## Erkenntnisse aus den Zahlen

*(Wird mit der Zeit gefüllt, immer mit Datum: was funktioniert, was nicht.)*

### Stand 08.12.2026 (10 Reels seit 14.11., ca. 93 Follower)

Der Account ist ein **Hochzeitsplanungs-Tagebuch** (verlobt, Hochzeit 2027): DIY, ehrliche Einblicke, Humor.

| Reel | Datum | Views | Shares | Saves | Skip-Rate (erste 3 s) |
|---|---|---|---|---|---|
| „Es klappt einfach nie“ (Prank/Trend) | 28.11. | **37.036** | 44 | 58 | **21,6 %** |
| „Gemütliche Hochzeit … dann kam die Recherche“ (Kosten-Schock) | 18.11. | 12.138 | **155** | 9 | 31,0 % |
| Erster IKEA-Besuch Hochzeitsdeko | 22.11. | 11.820 | 53 | **82** | 37,4 % |
| GRWM Teil 2 („viel teurer als gedacht“) | 06.12. | 2.322 | 0 | 4 | 35,0 % |
| Blumendeko-Hilfeschrei | 15.11. | 2.271 | 1 | 3 | 28,6 % |
| Vorstellung „Hi, ich bin Anna“ | 14.11. | 2.010 | 0 | 3 | 39,7 % |
| Preise-Spiel „Das üben wir nochmal“ | 01.12. | 1.987 | 3 | 0 | 37,0 % |
| GRWM Teil 1 Vorbereitungen | 04.12. | 1.733 | 1 | 5 | 39,3 % |
| Hochzeitsplanung starten (5 Schritte) | 16.11. | 970 | 0 | 3 | 59,2 % |
| Selbstgemachter Stress | 25.11. | 701 | 12 | 1 | 55,1 % |

**Erkenntnisse:**
- Die Hits haben einen **sofort verständlichen, emotionalen Moment**: Humor/Prank, Schock über Kosten, ein konkreter Haul. Sie werden **geteilt**. Shares sind der stärkste Hebel.
- **Die Serie „GRWM Teil X“ hat weniger Reichweite** (1.700–2.300 Views, kaum Shares), aber die **längste Wiedergabezeit** (Teil 1: 23 s, Teil 2: 19 s). Wer bleibt, schaut lange zu, und genau das baut Bindung auf. Die Serie bleibt (siehe „Meine Haltung“). Verbesserung: Der erste Satz jedes Teils soll das Thema bzw. Gefühl *dieser* Folge transportieren, damit auch Neue einsteigen. „Teil X“ bleibt sichtbar, ist aber nicht die einzige Info am Anfang.
- **Reine Rede- bzw. Listen-Videos ohne starken Einstieg** („5 Schritte“, „Stress“) haben über 55 % Skip-Rate. Der Hook muss in Sekunde 1 sitzen: Bild, Konflikt oder Pointe zuerst, Erklärung danach.
- **Die Uhrzeit ist nicht der entscheidende Faktor:** Die Hits liefen Di 18 Uhr, Sa 12 Uhr und Fr 14 Uhr. Inhalt und Hook schlagen die Posting-Zeit.
- Neue Reels erst nach **24–48 Stunden** bewerten. In den ersten Stunden sind wenige hundert Views bei diesem Account normal.

### Stand 16.12.2026 (Analyse Content-Board + Metricool)

- **Follower: 81 (4.12.) → 101 (15.12.)**, also +25 % in 11 Tagen, im Zeitraum der GRWM-Serie.
- **Die GRWM-Serie verliert Reichweite:** T1 1.837 → T2 2.451 → T3 722 → T4 1.314 Views. Die Skip-Rate steigt von 36–40 % auf 47–51 %. Bei allen Teilen war im Board **kein Hook** eingetragen. Wer bleibt, schaut aber lange zu (17–23 s), und bei T3 haben die Erreichten überdurchschnittlich interagiert (4,3 % der Reichweite).
- **Henry und Humor sind das stärkste Format:** Prank 38,5 k, Henry schätzt Preise mit der längsten Wiedergabezeit überhaupt (28 s), POV verlobt mit 13 Shares und 10 Kommentaren.
- **Karussells erreichen fast nur Follower:** 116–373 Reichweite, 0–1 Saves, 0–1 Shares, 0 neue Follower, auch mit „Speicher dir das“. Ausnahme Community: Das Vorstellungs-Karussell bekam 15 Kommentare (Rekord). → Karussells für Persönliches und Fragen an die Community nutzen. Inhalte zum Speichern oder Teilen lieber als **B-Roll+Text-Reel** (wie IKEA: 87 Saves).
- Kommentare sind generell niedrig (meist 0–13). Die meisten Kommentare gab es bei persönlichen, offenen Fragen.

### Stand 22.12.2026 (Monatsrückblick Dezember)

- **Neuer Rekord:** Das Paar-Reel vom 20.12. („Bei wem ist es auch so? 😂“, er entspannt, sie denkt zu viel nach) hat **54.136 Views und 1.714 Shares** in 2 Tagen, mehr als 10-mal so viele Shares wie jedes andere Reel. Bestätigt: **Alltagshumor als Paar zum Wiedererkennen** („Bei wem ist es auch so?“) ist dein stärkstes Format.
- **Views ≠ Follower:** Trotz 54 k Views stieg die Followerzahl nur auf ca. 105 (Stand 21.12., Daten evtl. verzögert). Virale Reels bringen nicht automatisch Follower. Es braucht einen Grund zu folgen: ein klares Profil (Bio, angepinnte Reels, Highlights) und Serien, die neugierig machen.
- **Dezember gesamt:** ca. 65.700 Reel-Views, Follower 81 → 105 (+30 %).
- GRWM Teil 5 (DJ): 831 Views, Skip-Rate 54 %. Bestätigt das Muster: Serienteile haben treue Zuschauer, aber wenig neue Reichweite.
