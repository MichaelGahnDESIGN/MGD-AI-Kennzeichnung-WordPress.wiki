# Divi, Beitragsbilder und Blogmodule

## Unterstützte Ausgaben

Das Plugin kennzeichnet ausdrücklich markierte Medien in diesen Fällen:

- WordPress-Bildausgaben aus der Mediathek
- klassische Divi- und Divi-5-Bildmodule
- Beitragsbilder auf Einzelbeiträgen
- Divi-Blogmodule und Blogarchive
- responsive Bildgrößen, Lazy Loading sowie lokale WebP- und AVIF-Varianten

WordPress und Divi geben je nach Ansicht oft unterschiedliche Bildgrößen aus:
beispielsweise ein großes Bild im Beitrag und ein kleines Thumbnail im Archiv.
Das Plugin ordnet alle bekannten Größen desselben gekennzeichneten
Medien-Anhangs zu. Deshalb muss der Status immer am Original-Anhang in der
Mediathek gespeichert werden, nicht an einer kopierten Datei.

## Kontrolle nach einer Änderung

1. Auf der Einzelansicht des Beitrags das Beitragsbild prüfen.
2. Die Blog- oder Archivseite prüfen, auf der eine kleinere Kartenansicht
   erscheint.
3. Beim Divi-Blogmodul auch nach einem Laden weiterer Beiträge oder nach einem
   Filterwechsel kurz kontrollieren.

Das Frontend erkennt spätere DOM-Änderungen und Lazy-Loading. Ein Browser- oder
Seiten-Cache kann dennoch eine ältere Ansicht zeigen.

## Wenn kein Label erscheint

- Prüfen, ob wirklich der verwendete Medien-Anhang gekennzeichnet wurde.
- Status darf nicht **Keine KI** sein.
- Seitencache, Objektcache und CDN-Cache leeren.
- Sicherstellen, dass das Theme das Bild als echte `<img>`-Ausgabe rendert.
- Bei einem extern eingebundenen Bild das lokale Medienbild verwenden oder für
  ein Hintergrundbild den passenden Shortcode einsetzen.

Die Kennzeichnung wird nicht in die Datei eingebrannt. Dadurch bleiben die
Originale sauber, aber jede separate Ausgabe muss vom Theme oder Builder als
Bild im HTML bereitgestellt werden.
