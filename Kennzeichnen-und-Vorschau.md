# Kennzeichnen und Vorschau

## Status richtig wählen

| Auswahl | Sichtbares Label | Praktischer Einsatz |
| --- | --- | --- |
| Keine KI | kein Label | Es wird keine Kennzeichnung ausgegeben. |
| Mit KI erstellt | `AI GENERATED` | Das Bild wurde vollständig oder überwiegend mit KI erzeugt. |
| Teilweise KI generiert | `AI PARTIALLY GENERATED` | Erkennbare Teile des Bilds stammen aus KI-Erzeugung. |
| Mit KI bearbeitet | `AI MODIFIED` | Ein vorhandenes Bild wurde wesentlich mit KI verändert. |
| Deepfake / täuschend echt | `AI DEEPFAKE` | Das Bild kann einen authentischen Eindruck erwecken. |

Die sichtbaren Texte können zentral auf Deutsch, Englisch oder automatisch nach
der WordPress-Sprache ausgegeben werden. Die Tabelle zeigt die englische
Variante; ein deutscher Status „Mit KI erstellt“ lautet beispielsweise
`MIT KI ERSTELLT`.

Die Auswahl ist eine redaktionelle Entscheidung. Das Plugin kann weder die
Herkunft eines Bilds erkennen noch eine rechtliche Einordnung ersetzen.

## Vorgehen in der Mediathek

1. **Medien → Mediathek** öffnen und ein Bild auswählen.
2. Im Bereich **KI-Kennzeichnung** Status, Position und Glas-Variante wählen.
3. Die Live-Vorschau auf der sichtbaren Bildfläche kontrollieren.
4. **Kennzeichnung speichern** anklicken und die Bestätigung abwarten.
5. Den Dialog wechseln oder neu öffnen. Die drei Werte müssen wieder angezeigt
   werden.

## Was die Vorschau macht

Die Vorschau ist lokal im Browser und sendet keine Anfrage. Sie ändert weder
die Bilddatei noch die WordPress-Metadaten. Sie zeigt nur, wie Status,
Position und Glas-Variante zusammenwirken. Erst der Speichern-Button übernimmt
die Werte für den aktuellen Anhang.

Das Vorschau-Label verwendet die gleichen Klassen wie das Frontend und einen
proportionalen Innenabstand zur tatsächlich sichtbaren Bildfläche. Es bleibt so
in kleinen wie großen Medienmodals in der gewählten Ecke. Theme-CSS oder eine
besonders kleine Frontend-Bildgröße können die endgültige Wirkung dennoch
verändern; deshalb gehört ein Blick auf die veröffentlichte Seite immer dazu.

## Im Divi-5-Medienmodal

Divi 5 kann seine Mediathek in einem separaten Builder-Fenster öffnen. Das
Plugin lädt den Speichern- und Vorschau-Handler auch dort. Wichtig ist, nur den
sichtbaren Anhang-Dialog zu bearbeiten und nach dem Speichern denselben Anhang
noch einmal zu öffnen. So lässt sich direkt feststellen, ob die drei Werte
übernommen wurden.
