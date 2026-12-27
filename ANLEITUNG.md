# Anleitung: BlockSim benutzen

- [Das Fenster](#das-fenster)
- [In zwei Minuten: ein Beispiel ausprobieren](#in-zwei-minuten-ein-beispiel-ausprobieren)
- [Den ersten eigenen Regelkreis bauen](#den-ersten-eigenen-regelkreis-bauen)
- [Diagramme auswerten](#diagramme-auswerten)
- [Speichern, Öffnen, BORIS-Dateien](#speichern-öffnen-boris-dateien)
- [Tasten und Maus](#tasten-und-maus)
- [Wenn etwas nicht klappt](#wenn-etwas-nicht-klappt)

## Das Fenster

![Das Hauptfenster mit einem Regelkreis](bilder/fenster.png)

| Bereich | Wozu |
| --- | --- |
| Links: **Bibliothek** | alle Blöcke, nach Themen sortiert, mit Suchfeld |
| Mitte: **Arbeitsfläche** | hier zeichnest du das Modell |
| Rechts: **Eigenschaften** | Werte des angeklickten Blocks. Ist nichts angeklickt, stehen dort Dauer, Schrittweite und Rechenverfahren |
| Unten: **Diagramme** | die Ergebnisse, daneben Bedienfeld, Signale und Meldungen |

## In zwei Minuten: ein Beispiel ausprobieren

1. BlockSim starten und auf der Startseite **Regelkreis mit PID-Regler** anklicken.
2. **F5** drücken (oder das grüne Dreieck). Unten erscheint der Verlauf: blau der Sollwert, rot der Istwert.
3. Den Block **PID** anklicken und rechts den **Proportionalbeiwert** ändern, zum Beispiel auf 5.
4. Noch einmal **F5**. Die vorige Kurve bleibt gestrichelt stehen, so siehst du den Unterschied.

Es gibt elf Beispiele, unter anderem mit Zweipunktregler, Pendel, Fuzzy-Heizung und einem Motor, den du von Hand steuerst.

## Den ersten eigenen Regelkreis bauen

Ziel ist dieser Regelkreis:

![Der fertige Regelkreis mit Sprungantwort](bilder/regelkreis.png)

1. **Strg+N** drücken, es öffnet sich ein leeres Modell.
2. Diese fünf Blöcke aus der Bibliothek nebeneinander auf die Fläche ziehen. Am schnellsten findest du sie über das Suchfeld:

   | Block | Aufgabe |
   | --- | --- |
   | **Sprungfunktion** | gibt den Sollwert vor |
   | **Vergleichsglied** | bildet die Regeldifferenz: Sollwert minus Istwert |
   | **PID-Regler** | berechnet daraus die Stellgröße |
   | **PT1-Glied** | die Regelstrecke, zum Beispiel eine Heizung |
   | **Zeitverlauf** | zeichnet die Kurven |

3. Blöcke verbinden: Mit der Maus vom Ausgang des einen Blocks zum Eingang des nächsten ziehen.
   - Sprung → Vergleichsglied, Eingang **+**
   - Vergleichsglied → PID → PT1
   - PT1 → Vergleichsglied, Eingang **−** (das ist die Rückführung)
   - Sprung und PT1 zusätzlich → Zeitverlauf
4. Werte einstellen, jeweils den Block anklicken und rechts ändern:
   - PID: das Häkchen bei **D-Anteil** entfernen
   - PT1: **Zeitkonstante** auf 2
   - Zeitverlauf: **Anzahl der Signale** auf 2
5. Oben die **Dauer** auf 20 Sekunden stellen und **F5** drücken.

Der Istwert schwingt leicht über und trifft dann genau den Sollwert. Probier jetzt aus:

| Änderung am PID-Regler | Was passiert |
| --- | --- |
| Proportionalbeiwert von 1 auf 5 | Der Sollwert wird viel schneller erreicht |
| Nachstellzeit von 1 auf 0,2 (Proportionalbeiwert wieder 1) | Der Regelkreis schwingt deutlich über |
| Häkchen bei I-Anteil entfernen | Der Istwert erreicht den Sollwert nicht mehr, es bleibt eine Regelabweichung |

## Diagramme auswerten

- **Mausrad** über dem Diagramm zoomt die Zeitachse, **Ziehen** vergrößert einen Ausschnitt, ein **Doppelklick** zeigt wieder alles.
- Über die Knöpfe am Diagramm gibt es Messcursor zum Ablesen und eine Wertetabelle.
- Ein **Rechtsklick** speichert die Messwerte als CSV-Datei (zum Beispiel für Excel) oder das Bild als PNG oder SVG.

## Speichern, Öffnen, BORIS-Dateien

- **Strg+S** speichert das Modell als `.blocksim`-Datei. Ein Doppelklick auf die Datei öffnet sie später wieder.
- „Datei › Öffnen“ liest auch Modelle aus BORIS (`.bsy` und `.sbl`). Das Original bleibt unverändert.
- „Datei › Als BORIS-Datei exportieren“ schreibt ein Modell für BORIS 10.

## Tasten und Maus

| Taste | Funktion |
| --- | --- |
| F5 / Umschalt+F5 | Simulation starten / stoppen |
| F6 / F10 | Pause / einzelner Rechenschritt |
| Strg+Z / Strg+Y | Rückgängig / Wiederholen |
| Strg+C / Strg+V / Strg+D | Kopieren / Einfügen / Duplizieren |
| Entf | Ausgewähltes löschen |
| Pos1 | Das ganze Modell zeigen |
| F1 | Kurzanleitung mit allen Tasten |

| Maus | Funktion |
| --- | --- |
| Strg+Mausrad | Zoomen |
| Leertaste+Ziehen oder mittlere Maustaste | Ansicht verschieben |
| Doppelklick auf eine freie Stelle | Block suchen und dort einfügen |
| Block auf eine Leitung ziehen | Block in die Leitung einsetzen |
| Rechtsklick | Passendes Menü zu Block, Leitung oder Diagramm |

## Wenn etwas nicht klappt

- **Es erscheint keine Kurve:** Ist ein Block „Zeitverlauf“ angeschlossen? „Auswerten › Überblick › Modell prüfen“ prüft das Modell und nennt offene Eingänge und andere Fehler.
- **Die Kurve ist eckig oder schwingt immer stärker:** Die Schrittweite ist vielleicht zu groß. Oben einen kleineren Wert eintragen, zum Beispiel 0,01, und bei „Verfahren“ Runge-Kutta wählen. Ändert sich die Kurve kaum noch, passt die Schrittweite. Schwingt sie weiter auf, ist der Regelkreis selbst instabil.
- **Die Simulation ist sofort vorbei:** Das ist normal, BlockSim rechnet so schnell es kann. Zum Zuschauen oder Bedienen oben bei „Tempo“ die Echtzeit wählen.
- **Was macht ein Block?** Block anklicken und rechts „Erklärung“ aufklappen.
