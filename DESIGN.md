# Design: Twint-nahe Bedienlogik

## Prinzipien
- Ein Screen = eine Aufgabe. Im Zweifel Inhalt weglassen.
- Jede Screen hat genau eine Hauptaktion, unten, volle Breite,
  min. 52px hoch, abgerundet (16px).
- Die wichtigste Zahl ist die grösste: 40-48px, halbfett.
  Zweitwichtigste 17px. Nichts dazwischen.
- Grosszügiges Weiss: min. 24px zwischen Blöcken.

## Bottom Sheets
- Jede Aktion (erfassen, bearbeiten, bestätigen) öffnet ein Sheet
  von unten, nicht eine neue Seite.
- Aufbau: Griff-Balken oben, Titel, Inhalt, Primärbutton unten.
- Schliessen per Wischen nach unten, Tap auf den abgedunkelten
  Hintergrund und X oben links.
- Hintergrund abdunkeln (rgba(0,0,0,.4)), Seite dahinter darf
  nicht scrollen.
- Höhe nur so hoch wie nötig, max. 90% der Bildschirmhöhe.
- padding-bottom: env(safe-area-inset-bottom) beachten.
- Nie ein Sheet aus einem Sheet öffnen.

Drei Ausprägungen desselben Bausteins, absteigend nach Platzbedarf:

| Ausprägung | Höhe | Hintergrund | Wofür |
|---|---|---|---|
| Sheet | so hoch wie nötig, max. 90 % | 40 % | Erfassen und Bearbeiten |
| `.gross-sheet` | 92 % | 25 % | der Assistent — ein geführter Ablauf, kein Menü |
| `.voll-sheet` | 100 % | verdeckt | eine Ansicht, die den Schirm übernimmt |

## Vollbild

Für alles, was hinter einer Zahl steckt. Der Tab zeigt nur die wichtigsten
Zahlen, Antippen öffnet den Rechenweg oder die Einzelposten als Vollbild:
Kreisdiagramm, Sparbetrag, Töpfe (mit Verteilschlüssel), Person, Einnahmen,
Träger/Gruppe im Budget und die Vorschau beim Wiederherstellen.

- Antippbare Zeilen tragen rechts einen Pfeil und genau eine Zahl, auf ganze
  Franken gerundet. Genaue Beträge stehen im Fenster.
- Aus einem Vollbild darf ein Sheet zum Bearbeiten aufgehen — das Vollbild ist
  eine Ansicht, kein Sheet im Sinn der Regel oben. Nie Vollbild aus Vollbild.
- In Listen steht der Betrag im gewählten Zeitraum, damit er zur Summe passt;
  der Rechnungsbetrag samt Rhythmus folgt klein darunter.

- Fährt wie ein Sheet von unten herein, füllt danach aber alles: keine
  abgerundeten Ecken, kein Griff-Balken, kein sichtbarer Hintergrund.
- `padding-top: env(safe-area-inset-top)` — sonst liegt die Kopfzeile unter
  der Statusleiste.
- Geschlossen wird über X oben links und den Primärbutton unten. Wischen und
  Tap auf den Hintergrund fallen weg, weil es keinen Hintergrund mehr gibt;
  darum müssen beide sichtbaren Wege vorhanden sein — ein Vollbild ohne
  sichtbaren Ausgang ist eine Sackgasse.
- Kein Verlaufseintrag: Die App hat keine Navigation, ein Zurück-Wisch führt
  aus der App heraus statt aus der Ansicht.

## Beträge
- Bei Betragseingabe: grosse Zahl mittig im Sheet,
  inputmode="decimal", Fokus automatisch.
- Format CHF 1'234.55, tabular-nums, gleiche Schriftfamilie
  wie der Rest.

## Vorbelegte Beträge
- Vorbereitete Kostenstellen tragen einen Vorschlagsbetrag. Er steht in
  gedämpfter Schrift, darunter eine Zeile, die ihn als Vorschlag ausweist.
- Beim Antippen wandert der Vorschlag in den Platzhalter und das Feld ist
  leer: die erste Ziffer steht sauber darin, statt sich in die Zahl zu
  schieben. Ohne Eingabe kommt er beim Verlassen zurück.
- Sobald ein Betrag von Hand kommt, verschwindet die Markierung. Sie taucht
  nie wieder auf — auch nicht, wenn derselbe Wert erneut eingetippt wird.

## Feste Felder
- Was die App vorgibt (Bezeichnung und Gruppe einer vorbereiteten
  Kostenstelle), steht als Text über einer dünnen Linie, nicht in einem
  Rahmen. Ein Rahmen verspricht Bedienbarkeit.
- Jedes Feld, dessen Begriff nicht selbsterklärend ist, bekommt ein ⓘ neben
  dem Beschriftungstext. Das Fenster bleibt klein: höchstens vier Punkte,
  je ein Stichwort und ein kurzer Satz.

## Nach dem Speichern
- Sheet schliesst, kurze Bestätigung (Toast), Liste aktualisiert.
  Keine Erfolgsseite.

## Verboten
- Tabellen mit mehr als 2 Spalten auf dem Handy
- Emoji als Icons
- Mehr als eine Akzentfarbe, ausser als Kategorienfarbe (siehe unten)
- Rot ausser bei echten Fehlern und bei einem negativen Ergebnis

Zur letzten Regel: Ein negativer Sparbetrag ist kein Programmfehler, soll
aber sofort auffallen. Ergebniszahlen — die grosse Kennzahl und die
betonte Schlusszeile eines Blocks — sind darum grün im Plus und rot im
Minus. Für alles andere gilt die Regel unverändert.

## Kategorienfarben

Mehr als eine Farbe trägt nur, was für eine Kostengruppe steht: das
Kreisdiagramm, der Farbpunkt je Gruppe im Budget und der Kopf des Assistenten
bei den Kostenstellen (20 % Tönung, darunter eine Linie in voller Farbe; der
Gruppenname steht immer daneben). Formular und Knöpfe bleiben neutral. Hier ist Farbe kein Schmuck, sondern der Kanal, über den ein Stück seiner
Gruppe zugeordnet wird. Überall sonst gilt die eine Akzentfarbe weiter — auch
in den beiden anderen Diagrammen.

Regeln dazu:

- **Die Farbe hängt an der Gruppe, nie an der Position.** Fällt eine Gruppe
  weg, behalten die übrigen ihre Farbe. Die Zuordnung steht in
  `gruppenFarbe()`, die Werte als `--kat-1 … --kat-10` in `:root` und im
  Dunkelblock; `--kat-0` ist der neutrale Platz für „Ohne Gruppe" und für
  Gruppen aus älteren Dateien.
- **Feste Farbtöne im Abstand von 36 Grad, abwechselnd tiefe und helle
  Stufe.** Die Helligkeitsalternanz hält Farbtöne auseinander, die einander
  ähnlich sind — nicht der Farbton allein.
- **Transparent.** `--kat-deck` steht in beiden Modi auf 78 %, damit die
  Farben zum ruhigen Rest der App passen. Umgesetzt als `fill-opacity`, nicht
  als `opacity`, damit die Trennfuge zwischen den Stücken voll deckend bleibt;
  das gewählte Stück läuft auf 100 %. Unter 75 % wird es unzulässig: bei 70 %
  fällt die Trennung benachbarter Stücke unter Normalsicht auf ΔE 14.7 und
  reisst damit die harte Grenze.
- **Geprüft, nicht geschätzt.** Gemessen wird die über der Karte
  zusammengerechnete Farbe, nicht der rohe Farbwert. Bei 78 % erreichen
  benachbarte Stücke ΔE 10.6 hell und 8.7 dunkel unter simulierter
  Rot-Grün-Schwäche (Ziel ≥ 8), unter Normalsicht 16.8 und 16.5 (harte
  Grenze 15).
- **Farbe steht nie allein — und seit der Sortierung nach Grösse erst recht
  nicht.** Die Stücke stehen nach Betrag absteigend, im Ring im Uhrzeigersinn
  und in der Legende von oben. Welche Farben dabei nebeneinander liegen, hängt
  damit von den Zahlen ab und nicht mehr von einer festen Reihenfolge; die
  frühere Zusicherung über benachbarte Stücke gilt nur noch für den Regelfall,
  nicht für jede mögliche Kombination. Über alle Paare gerechnet ist das Set
  nicht trennbar — zehn Kategorien sind mehr, als eine Palette leisten kann
  (die Methode deckelt bei acht, für „jede kann neben jeder liegen" bei drei),
  und keine andere Palette und keine Umsortierung ändert das. Getragen wird
  das Diagramm darum von den Trennfugen zwischen den Stücken, vom
  hervorgehobenen Stück samt Namen in der Ringmitte und davon, dass die
  Legende mit Name, Anteil und Betrag in derselben Reihenfolge immer neben dem
  Ring steht. Ein Diagramm, bei dem die Zuordnung allein an der Farbe hängt,
  wäre nicht zulässig.
