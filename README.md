# iPad-Scanner

Liest die Strichcodes der Bestandsnummern auf den iPads mit der Handykamera, sammelt sie in Listen und schickt eine Liste per E-Mail an ipad@wilhelm-remy-gymnasium.de.

- Öffnen: https://benevonmattheis88.github.io/iPad-scanner/
- Die Seite lädt nichts nach und sendet nichts. Die gescannten Nummern bleiben im Browser des Handys, bis sie per E-Mail verschickt werden.
- Enthält [@zxing/library](https://github.com/zxing-js/library) 0.21.3 (Apache License 2.0, siehe LICENSE-zxing.txt).


## Werkzeugkasten

Startseite mit Programmen für die Schulverwaltung: https://benevonmattheis88.github.io/iPad-scanner/werkzeugkasten/

- Alle Programme laufen nur im Browser. Eine Content-Security-Policy (`connect-src 'none'`) sperrt ihnen jede Netzverbindung, geladene Listen verlassen den Rechner nicht.
- Alle Beispieldaten und Bildschirmfotos zeigen erfundene Personen.
- Fremde Bestandteile: siehe `werkzeugkasten/LIZENZEN.txt`.
- Veröffentlicht wird der Zweig `gh-pages`.
