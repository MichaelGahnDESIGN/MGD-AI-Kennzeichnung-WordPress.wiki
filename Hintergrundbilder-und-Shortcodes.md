# Hintergrundbilder und Shortcodes

Ein CSS-Hintergrundbild ist kein normales `<img>`-Element. Damit das Label
sauber an die richtige Bildfläche gebunden bleibt, verwendet das Plugin einen
eigenen Shortcode.

## Divi-Container vorbereiten

1. Im betroffenen Divi-Abschnitt, in der Zeile oder im Modul unter
   **Erweitert → CSS-ID & Klassen** die Klasse
   `mgd-ail-background-container` eintragen.
2. Das gewünschte Hintergrundbild wie gewohnt in Divi festlegen.
3. In demselben Container ein Text- oder Code-Modul ergänzen.
4. Dort den Shortcode einfügen:

```text
[mgd_ai_label image_id="55"]
```

`55` ist die ID des bereits in der Mediathek gekennzeichneten Bilds.

## Optionale Anpassung

```text
[mgd_ai_label image_id="55" class="hero-label mgd-eigenes-label" offset_x="24" offset_y="12"]
```

- `class`: bis zu drei sichere CSS-Klassennamen
- `offset_x` und `offset_y`: ganze Pixelwerte von `0` bis `192`

Ungültige Attribute, eine ungültige Bild-ID oder der Status **Keine KI** führen
absichtlich zu keiner Ausgabe. So kann kein freier HTML-, CSS- oder
JavaScript-Inhalt über den Shortcode eingeschleust werden.

## CSS anpassen

Unter **Medien → KI-Bildkennzeichnung → CSS-Klassen** stehen die verwendeten
Status-, Positions- und Glas-Klassen sowie kopierbare Beispiele. Das Label hat
`pointer-events: none`; es blockiert daher keine Links, Buttons oder Formulare
im Hintergrundbereich.
