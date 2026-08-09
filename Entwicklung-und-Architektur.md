# Entwicklung und Architektur

## Grundsatz

Das Plugin trennt Datenmodell, Backend-Felder, AJAX-Speicherung,
Frontend-Ausgabe, Shortcodes und Verwaltung. Die Bilddatei bleibt unverändert;
das Label entsteht zur Laufzeit.

## Zentrale Dateien

| Bereich | Datei | Aufgabe |
| --- | --- | --- |
| Plugin-Start | `mgd-ai-image-labels.php` | Header, Konstanten, Bootstrapping |
| Metadaten | `includes/class-attachment-meta.php` | Whitelist und Lesen/Schreiben der drei Bildwerte |
| Medienfelder | `includes/class-media-fields.php` | Felder in WordPress-Anhang-Details |
| Speichern | `includes/class-media-ajax.php`, `assets/js/media-save.js` | Nonce-geschützte Speicherung im Mediathek- und Divi-Dialog |
| Vorschau | `assets/js/media-preview.js`, `assets/css/media-preview.css` | Nicht speichernde Live-Vorschau |
| Frontend | `includes/class-image-renderer.php`, `assets/css/frontend.css` | Bild-, Beitragsbild- und Divi-Ausgabe |
| Shortcodes | `includes/class-shortcodes.php` | Hintergrundbild- und AI-Philosophie-Shortcodes |
| Verwaltung | `includes/class-admin-page.php`, `views/admin/` | Getrennte Einstellungsansichten |
| Updates | `includes/class-github-updater.php` | Streng validierte GitHub-Release-Prüfung |

## Tests

Die PHP-Tests laufen ohne WordPress-Installation:

```bash
for test in tests/test-*.php; do
  php "$test" || exit 1
done
```

Für jede Verhaltensänderung wird zuerst ein fehlschlagender Test ergänzt. Nach
einer Änderung an Mediathek oder Divi folgt außerdem ein manueller Check:
speichern, neu öffnen, normales Bild, Beitragsbild, Blogkarte und bei Bedarf
Hintergrundbild prüfen.

## Release-Prozess

1. Version im Plugin-Header und in der Laufzeitkonstante anpassen.
2. Changelog und Release-Notiz schreiben.
3. Tests, PHP-Lint und `git diff --check` ausführen.
4. Mit `scripts/build-release.sh X.Y.Z` eine ZIP bauen.
5. ZIP-Inhalt kontrollieren: nur Laufzeitcode, Assets und öffentliche
   Dokumentation.
6. Signierten Git-Tag und GitHub-Release erstellen.

Der Release-Build schließt Tests, Worktrees, lokale Konfigurationen, Backups und
Entwicklungsreste ausdrücklich aus.
