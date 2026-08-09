# Einstellungen und AI-Philosophie

Die zentrale Verwaltung liegt unter **Medien → AI Kennzeichnung**. Sie ist
für Personen mit WordPress-Administrationsrechten vorgesehen.

## Einstellungen

Hier werden globale Ausgangswerte für alle Labels festgelegt:

- Schriftgröße
- Außen- und Innenabstand
- Eckenradius
- Glasunschärfe
- Standard-Position und Standard-Glas-Variante
- Sprache der sichtbaren Labels

Die Werte sind auf sinnvolle Grenzen begrenzt. Freier CSS-Code lässt sich hier
nicht eintragen. Die globalen Werte gestalten das gemeinsame Erscheinungsbild;
Status, Position und Glas-Variante können am einzelnen Bild weiterhin bewusst
abweichen.

## Sprache der sichtbaren Labels

Die Label-Ausgabe lässt sich zentral festlegen:

- **Automatisch:** Bei einer deutschen WordPress-Sprache (`de_*`) erscheinen
  deutsche Texte, sonst englische.
- **Deutsch:** Gibt Labels wie `MIT KI ERSTELLT` aus.
- **Englisch:** Gibt Labels wie `AI GENERATED` aus.

Der Bildstatus selbst bleibt dabei unverändert. Ein Sprachwechsel schreibt
weder Bilddateien noch die Status-, Positions- oder Glas-Metadaten um.

## Lokale Verwaltungs-Vorschau

Die rechte Vorschaukarte reagiert sofort auf Änderungen an Sprache, Position,
Glas-Variante, Schriftgröße und Abständen. Sie arbeitet ausschließlich im
Browser, sendet keine Anfrage und speichert nichts. Erst **Globale Standards
speichern** übernimmt die Werte.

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
