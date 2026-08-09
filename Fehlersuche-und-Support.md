# Fehlersuche und Support

## Werte bleiben nicht gespeichert

1. Nach dem Klick auf **Kennzeichnung speichern** die sichtbare Erfolgsmeldung
   abwarten.
2. Den gleichen Anhang schließen und erneut öffnen. Status, Position und
   Glas-Variante müssen wieder erscheinen.
3. Prüfen, ob der angemeldete WordPress-Nutzer das Bild bearbeiten darf.
4. Im Divi-5-Builder nur den aktuell sichtbaren Medienmodal bearbeiten und den
   Builder nach dem Speichern einmal aktualisieren.

## Das Frontend zeigt kein Label

1. In der Mediathek prüfen, ob der Status nicht **Keine KI** ist.
2. Sicherstellen, dass genau das verwendete Bild gekennzeichnet wurde.
3. Seiten-, Browser- und CDN-Cache leeren.
4. Einzelbeitrag und Archivkarte getrennt prüfen; sie können unterschiedliche
   Bildgrößen verwenden.
5. Bei einem Hintergrundbild den Shortcode aus
   [Hintergrundbilder und Shortcodes](Hintergrundbilder-und-Shortcodes)
   verwenden.

## Die Vorschau wirkt anders als im Frontend

Die Vorschau verwendet gleiche Klassen und Abstände wie die Ausgabe. Das
endgültige Layout kann trotzdem durch Theme-CSS, Bildformat, Bildgröße oder
eine eigene CSS-Regel beeinflusst werden. Prüfe daher zunächst, ob ein Child
Theme eine Klasse wie `.mgd-ail-badge` überschreibt.

## Gute Fehlerbeschreibung

Für eine schnelle Einordnung helfen:

- Plugin-, WordPress-, PHP- und Divi-Version
- Ausgabetyp: Mediathek, Bildmodul, Beitragsbild, Blogmodul oder Hintergrund
- erwartetes und tatsächliches Verhalten
- genaue Schritte zur Reproduktion

Bitte keine Logins, Tokens, privaten Bild-URLs, vollständigen Datenbankauszüge
oder personenbezogenen Daten in ein öffentliches Issue schreiben. Für Hilfe
steht das [Support-Formular](https://michael-gahn.de/support/) bereit.
