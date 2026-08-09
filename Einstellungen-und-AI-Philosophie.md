# Einstellungen und AI-Philosophie

Die zentrale Verwaltung liegt unter **Medien → KI-Bildkennzeichnung**. Sie ist
für Personen mit WordPress-Administrationsrechten vorgesehen.

## Einstellungen

Hier werden globale Ausgangswerte für alle Labels festgelegt:

- Schriftgröße
- Außen- und Innenabstand
- Eckenradius
- Glasunschärfe
- Standard-Position und Standard-Glas-Variante

Die Werte sind auf sinnvolle Grenzen begrenzt. Freier CSS-Code lässt sich hier
nicht eintragen. Die globalen Werte gestalten das gemeinsame Erscheinungsbild;
Status, Position und Glas-Variante können am einzelnen Bild weiterhin bewusst
abweichen.

## CSS-Klassen

Der Reiter zeigt die Klassen für Status, Ecke und Glas-Variante. Das hilft bei
einem Child Theme oder bei Divi-Hintergrundbildern. Kopiere nur die Klasse, die
für die gewünschte Anpassung nötig ist, und dokumentiere eigene Ergänzungen im
Child Theme. So bleiben Updates des Plugins übersichtlich.

## AI-Philosophie

Die AI-Philosophie ist ein redaktioneller Transparenztext, der auf der eigenen
WordPress-Website gespeichert wird. Er kann über diesen Shortcode ausgegeben
werden:

```text
[mgd_ai_philosophy]
```

Der Button **AI-Philosophie-Seite anlegen** legt höchstens eine vom Plugin
markierte Seite an und überschreibt keine vorhandenen Seiten. Ein Footer-Link
wird nur ergänzt, wenn WordPress genau eine eindeutige Footer-Menüposition
erkennt. In allen anderen Fällen bleibt das Menü unverändert und der Link kann
manuell gesetzt werden.

Die AI-Philosophie erklärt die eigene Arbeitsweise. Sie ersetzt keine
Datenschutz-, Urheberrechts- oder Rechtsberatung.
