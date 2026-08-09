# Installation und Updates

## Voraussetzungen

- WordPress 6.0 oder neuer
- PHP 8.1 oder neuer
- Berechtigung zum Installieren und Aktualisieren von Plugins

## Installation per ZIP

1. Die passende Release-ZIP auf der [Release-Seite](https://github.com/MichaelGahnDESIGN/MGD-AI-Kennzeichnung-WordPress/releases) herunterladen.
2. In WordPress **Plugins → Installieren → Plugin hochladen** öffnen.
3. ZIP auswählen, installieren und **MGD AI Kennzeichnung WordPress** aktivieren.
4. Unter **Medien → Mediathek** einen Anhang öffnen und einen Teststatus speichern.

Ein Upgrade über dieselbe ZIP ersetzt die Plugin-Dateien. Die gespeicherten
Kennzeichnungswerte an Bildern und die globalen Einstellungen bleiben erhalten.

### Repository-Umbenennung

Die Umbenennung nach `MGD-AI-Kennzeichnung-WordPress` wurde nach der
Aktualisierung aller verwalteten Websites auf 1.0.2 abgeschlossen. Version
**1.0.3** ist der erste reguläre Release über den neuen Update-Kanal. Eine
Deinstallation ist nicht nötig.

### Namensänderung ab Version 1.0.1

Die sichtbare Produktbezeichnung wurde in **MGD AI Kennzeichnung WordPress**
geändert. Der Plugin-Ordner `mgd-ai-image-labels`, der Update-Slug und die
GitHub-Release-Quelle bleiben identisch. Bestehende Installationen erhalten
1.0.1 daher als normales Update; eine manuelle Deinstallation oder neue
Installation ist nicht nötig.

## Updates aus GitHub

Das Plugin prüft höchstens alle zwölf Stunden die öffentliche Release-API des
eigenen GitHub-Repositories. Dafür werden keine Zugangsdaten benötigt und keine
Bilder oder Nutzerdaten übertragen.

Ein Update wird nur angeboten, wenn die Release-Version neuer ist und ein
passendes ZIP-Paket über den festen GitHub-Release-Pfad vorliegt. In WordPress
erscheint es wie gewohnt unter **Dashboard → Aktualisierungen** oder
**Plugins**. Bei einem neuen Release kann der WordPress-Update-Cache eine kurze
Zeit benötigen. Über **Dashboard → Aktualisierungen → Erneut überprüfen** lässt
sich die Prüfung manuell anstoßen.

## Sicher aktualisieren

1. Ein getestetes Backup erstellen, zum Beispiel mit UpdraftPlus.
2. Changelog des Ziel-Releases lesen.
3. Update einspielen.
4. Mediathek, eine normale Bildausgabe, ein Beitragsbild und eine Divi-Blogkarte
   kurz prüfen.
5. Erst danach automatische Updates aktivieren, wenn das zum Wartungskonzept
   der Website passt.

Bei einer Störung kann die vorherige Release-ZIP über **Plugin hochladen** erneut
installiert werden. Das ist der einfache Rückfallweg; Bildmetadaten werden dabei
nicht gelöscht.
