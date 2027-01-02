# wozi · Guitar Songbook — Projektstatus

Stand: 24.12.2026  
Version der Web-App: 4.2  
Hauptbranch: `main`

## Zweck

Persönliches, schlankes Gitarren-Songbook mit einem ergänzenden Lernbereich. Das Songbook steht im Mittelpunkt und ist der erste sichtbare Bereich. Der Lernbereich ist über **Üben** erreichbar und bleibt bewusst sekundär.

## Technischer Aufbau

- Die Web-App ist derzeit als einzelne HTML-Datei umgesetzt: `index.html`.
- CSS und JavaScript liegen direkt in dieser Datei.
- Statische Zusatzdateien liegen unter `assets/`.
- Es wird kein Build-Schritt benötigt; die Seite kann als statische Website ausgeliefert werden.
- Gestaltung: ruhige Papieroptik, dunkle Schrift, gelber Akzent, klare Karten und gut lesbare Typografie.
- Mobile Darstellung ist wichtig; Songtexte und Tabulaturen müssen auf kleinen Displays bedienbar bleiben.

## Aktueller Stand

### Songbook

- Alphabetische Songübersicht
- Songansichten mit Spielhinweisen und Songbereichen
- Akkorddiagramme, Tabulaturen und responsive Lesemodi
- Verschiebbare Akkorde im responsiven Songtextmodus
- Bestehende Songs unter anderem: Wish You Were Here, Landslide, Lithium, Teenage Dirtbag, Norwegian Wood, Under the Bridge und Ein Hotdog unten am Hafen

### Lernbereich

- **Lektion 1 – Noten lesen:** Notensystem, Violinschlüssel, Linien- und Zwischenraumtöne sowie kurze Multiple-Choice-Übungen.
- **Lektion 2 – Das Griffbrett / die sechs Saiten:** Leersaiten in Standardstimmung, Töne bis zum dritten Bund, sechs Einzelübungen (eine pro Saite) und zwei kurze Melodien.
- Lektion 1 verweist nun auf Lektion 2; Lektion 2 gibt einen Ausblick auf die Verbindung von Notensystem und Griffbrett.
- Erste Fassung der Saitenschule ergänzt: sechs einzeln anwählbare Saiten-Lektionen mit Tönen und kurzen Quizfragen, angelehnt an das alte Unterrichtsheft.
- Grundlagen zu Viertel-, halben und ganzen Noten sowie zum Zählen im 4/4-Takt ergänzt.

## Musikalische Schreibweise

Wir verwenden durchgehend die deutsche Notenbezeichnung:

- H = international B natural
- B = B♭
- Fis, Cis, Ais usw. für erhöhte Töne

Standardstimmung, von der tiefsten zur höchsten Saite:

`E – A – D – G – H – E`

Töne bis zum dritten Bund:

| Saite | Leer | 1. Bund | 2. Bund | 3. Bund |
|---|---|---|---|---|
| 6 · E | E | F | Fis | G |
| 5 · A | A | Ais | H | C |
| 4 · D | D | Dis | E | F |
| 3 · G | G | Gis | A | B |
| 2 · H | H | C | Cis | D |
| 1 · e | E | F | Fis | G |

## Gestaltungs- und Produktentscheidungen

- Das Songbook bleibt die Hauptfunktion und erscheint beim Öffnen zuerst.
- Der Lernbereich ist über einen eigenen, zurückhaltenden Navigationspunkt erreichbar.
- Weniger ist mehr: klare Struktur, wenig dekorative Elemente, keine unnötigen Zusatzfunktionen.
- Lerninhalte sollen praktisch sein: Notenbild bzw. Tonname mit dem konkreten Griffbrett und dem Klang verbinden.
- Neue Lektionen werden in den vorhandenen Lernbereich integriert, nicht als separate App angelegt.

## Nächste Schritte

1. Lektion 2 auf Smartphone und Desktop visuell und funktional prüfen.
2. Lernfortschritt und Rückmeldungen der Übungen bei Bedarf verbessern.
3. Die Saitenschule um Notenbilder und echte Tonfolgen zum Spielen erweitern.
4. Lektion 3 entwickeln: Notensystem und Griffbrett miteinander verbinden.
4. Bei größeren Änderungen diese Datei aktualisieren.

## Arbeitsweise

- Vor Änderungen zuerst den aktuellen Stand von `main` lesen.
- Bestehende Funktionen und Songdaten nicht unnötig umbauen.
- Änderungen möglichst klein und gezielt halten.
- Nach jeder größeren Änderung die betroffenen Bereiche prüfen und diese Datei aktualisieren.
- Diese Datei ist die kompakte Orientierung für neue Arbeitssitzungen; der aktuelle Code in `main` bleibt maßgeblich.
