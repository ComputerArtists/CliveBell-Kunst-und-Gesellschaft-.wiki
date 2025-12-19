# Kunst als Widerstand – Graffiti Generator – Detaillierte Dokumentation

## Einführung

Dieses interaktive Processing-Skript verwandelt den Bildschirm in eine digitale Straße und den Betrachter in einen Street-Artist. Es simuliert den Akt des Graffiti-Sprühens als spontane, rebellische Geste – eine direkte Hommage an die Tradition der Straßenkunst als Form des Widerstands gegen Machtstrukturen, Kommerzialisierung und gesellschaftliche Normen.

Der Bildschirm beginnt schwarz – eine leere Wand. Mit gehaltener Maustaste zeichnest du frei eine Linie, die zunächst unsichtbar bleibt. Drückst du die Leertaste, wird die Linie plötzlich als dickes, kurviges Graffiti in einer leuchtenden Neonfarbe „gesprüht“. Jeder Sprühvorgang wählt eine neue, intensive Farbe aus einer Palette, die an klassische Spraydosen-Farben erinnert. Ein Rechtsklick löscht die gesamte Wand – wie ein frischer Überstrich durch die Stadt.

Das Werk reduziert Graffiti auf seinen Kern: Spontaneität, Ausdrucksfreiheit und die Besetzung des öffentlichen Raums. Es macht die physische Geste des Sprühens erfahrbar, ohne Farbe, ohne Risiko, aber mit der gleichen Energie der Rebellion. In einer Zeit, in der öffentlicher Raum zunehmend überwacht und kommerzialisiert wird, erinnert das Skript daran, dass Kunst immer auch ein Akt der Aneignung und des Widerstands sein kann.

Die Ästhetik ist bewusst roh und direkt – keine perfekten Formen, keine Filter. Die Kurvenverzerrung und die Überlagerung mehrerer Sprühakte erzeugen organische, lebendige Kompositionen, die an echte Tags, Pieces oder Throw-ups erinnern.

## Konzeptuelle Einordnung

- **Widerstand durch Aneignung:** Die leere Wand wird zur besetzbaren Fläche – Kunst als Akt der Rückeroberung.
- **Spontaneität und Vergänglichkeit:** Linien existieren nur kurz unsichtbar, bevor sie fixiert oder gelöscht werden – wie echte Graffiti, die übermalt oder entfernt werden können.
- **Demokratisierung der Kunst:** Jede:r kann sofort loslegen, ohne Vorkenntnisse, ohne teures Material.
- **Digitale Rebellion:** Das Skript ironisiert zugleich die Kommerzialisierung von Street-Art (Banksy-Auktionen, NFT-Hype), indem es die pure, unkommerzielle Geste digital zugänglich macht.

Das Werk lädt ein, spielerisch zu experimentieren – und dabei die politische Dimension von Graffiti neu zu spüren.

## Technische Features

- Freies Zeichnen mit der Maus (Punkte werden in einer Liste gesammelt)
- Leertaste löst das „Sprühen“ aus: `curveVertex()` erzeugt weiche, organische Graffiti-Linien
- Zufällige Neonfarbe pro Sprühvorgang aus einer vorgegebenen Palette
- Rechtsklick löscht die gesamte Komposition
- Transparente Überlagerung für mehrschichtige Werke
- Minimaler Code – maximale Ausdruckskraft

## Bedienung

- **Zeichnen:** Linke Maustaste halten und ziehen – die Linie wird intern gespeichert (noch unsichtbar).
- **Sprühen:** **Leertaste** drücken – die gespeicherte Linie wird als neonfarbenes Graffiti gerendert.
- **Neuer Versuch:** **Rechtsklick** – alles löschen und von vorne beginnen.
- Tipp: Mehrere Linien nacheinander zeichnen und dann mehrmals Leertaste drücken, um Schichten und Überlagerungen zu erzeugen.

## Tipps für Präsentation & Weiterentwicklung

- In **Vollbild** (`fullScreen()`) wird der Bildschirm zur echten Wand.
- Für Ausstellungen: Maus oder Touchscreen freigeben – Besucher:innen können live malen.
- Erweiterungsideen:
  - Mehrere Farbpaletten wählbar per Taste
  - Dripping-Effekt (Farbe läuft nach unten)
  - Stencil-Modus (Buchstaben oder Symbole)
  - Export-Funktion (Screenshot mit Taste S)
  - Geräusche (Rasseln der Spraydose, Zischen)

Dieses Stück beweist: Widerstand kann schön, einfach und ansteckend sein.