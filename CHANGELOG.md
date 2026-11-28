# Changelog

Alle nennenswerten Änderungen an SignFeder. Versionen nach [SemVer](https://semver.org/lang/de/).

## [1.0.0] – 2026-11-28

Erste Version von SignFeder, Fork von SignCanvas v1.0.5 von Mehul Suresh.

### Neu
- 14 eingebaute Schreibschriften statt 3, Caveat ist vorausgewählt. Neu sind Caveat, Dancing
  Script, Sacramento, Parisienne, Herr Von Muellerhoff, Mr Dafoe, Italianno, Homemade Apple,
  Satisfy, Monsieur La Doulaise und Meddon.
- Große Schriftübersicht im Tipp-Dialog: der getippte Name in allen Schriften als Raster,
  Auswahl per Klick.
- Startmenü-Eintrag unter Linux („PDF unterschreiben“, Kategorie Büro), Programm `signfeder`.

### Geändert
- Oberfläche komplett auf Deutsch.
- Name überall „SignFeder“. Das gespeicherte PDF heißt `<Name>_signiert.pdf`.
- `LICENSE` um die Zeile für die SignFeder-Änderungen ergänzt. Die Zeile von Mehul Suresh
  bleibt erhalten.
- Lizenztexte aller Schriften liegen bei (`src/assets/fonts/licenses/`).

### Unverändert
- Interne Namen (Ordner `apps/signcanvas-editor`, Speicherordner `signcanvas`), damit lokal
  gespeicherte Unterschriften erhalten bleiben.
