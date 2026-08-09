# Sicherheit, Datenschutz und Rechtliches

## Welche Daten bleiben auf der Website?

Das Plugin speichert pro Medien-Anhang nur drei fachliche Werte: Status,
Position und Glas-Variante. Die Bilddatei wird nicht verändert. Die Werte liegen
als WordPress-Anhang-Metadaten in der eigenen Datenbank.

Das Plugin überträgt keine Bilder, Bildmetadaten, Besucher- oder Nutzerdaten an
einen externen Dienst. Es verwendet keine externen Schriften, Analysewerkzeuge
oder Tracking-Skripte.

## Update-Prüfung

Für Update-Hinweise fragt das Plugin die öffentliche GitHub-Release-API des
eigenen Repositories ab. Es enthält keine GitHub-Tokens. Version, Paketname,
HTTPS, Download-Domain und Repository-Pfad werden geprüft; bei Fehlern wird
kein Update angeboten.

## Sicherheit im Backend

Die Medien-Speicherung fordert einen WordPress-Nonce und die Berechtigung, den
konkreten Bild-Anhang zu bearbeiten. Verwaltungsaktionen benötigen passende
Adminrechte. Status, Position, Designwerte und Shortcode-Attribute werden
serverseitig auf erlaubte Werte begrenzt.

## Rechtliche Grenzen

Die Kennzeichnung erleichtert Transparenz, trifft aber keine rechtliche
Entscheidung. Ob eine Kennzeichnung erforderlich ist, kann vom Bildinhalt,
Kontext, Verwendungszweck, Verträgen, Plattformregeln und geltendem Recht
abhängen. Das Plugin ist keine Rechtsberatung und gibt keine Garantie für
Rechtskonformität.

Der Repository-Code steht unter GPL-2.0-or-later. Der
[Sicherheits- und Herkunftscheck](https://github.com/MichaelGahnDESIGN/MGD-AI-Image-Labels/blob/main/docs/SICHERHEITS-UND-HERKUNFTSPRUEFUNG-2026-08-09.md)
dokumentiert die technische Prüfung, ihre Ergebnisse und Grenzen.

## Sicherheitslücke melden

Bitte keine Sicherheitsdetails öffentlich posten. Das
[Support-Formular](https://michael-gahn.de/support/) ist der richtige erste
Kontakt. Keine Zugangsdaten, Tokens, Backups, privaten Bild-URLs oder
personenbezogenen Daten mitsenden.
