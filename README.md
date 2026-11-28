# SignFeder

**PDFs unterschreiben mit getippter Schreibschrift, lokal und ohne Konto.**

[![Download](https://img.shields.io/github/v/release/IcHiAT/SignFeder?label=Download&style=for-the-badge&color=2ea44f)](https://github.com/IcHiAT/SignFeder/releases/latest)

**Windows** `.exe` · **Linux** `.deb` / AppImage / `.rpm` · **macOS** `.dmg` – alles unter
[Releases](https://github.com/IcHiAT/SignFeder/releases/latest), Installationshinweise
weiter unten unter [Installation](#installation).

SignFeder öffnet ein PDF, lässt dich deinen Namen tippen, eine von 14 Schreibschriften
wählen und die Unterschrift auf die Seite setzen. Gespeichert wird ein neues PDF
(`<Name>_signiert.pdf`). Nichts verlässt deinen Rechner: keine Cloud, kein Konto, kein Upload.

![Schriftübersicht im Tipp-Dialog](docs/screenshots/schriftuebersicht.png)

![Hauptfenster mit PDF und gesetzter Unterschrift](docs/screenshots/hauptfenster.png)

## Herkunft

SignFeder ist ein Fork von **[SignCanvas](https://github.com/mehulsuresh/pdf-signature-editor-desktop)**
von Mehul Suresh (MIT-Lizenz). Der Großteil der App, also PDF-Anzeige, Werkzeuge,
Unterschriften-Bibliothek und Export, stammt von dort. Danke an Mehul für die saubere Vorlage.

## Was sich gegenüber SignCanvas geändert hat

- **14 Schreibschriften statt 3**: Caveat (Vorgabe), Dancing Script, Great Vibes, Allura,
  Sacramento, Alex Brush, Parisienne, Herr Von Muellerhoff, Mr Dafoe, Italianno,
  Homemade Apple, Satisfy, Monsieur La Doulaise, Meddon. Alle sind in die App eingebaut und
  funktionieren offline.
- **Große Schriftübersicht**: Im Tipp-Dialog steht dein Name in allen Schriften
  nebeneinander als Raster. Ein Klick wählt die Schrift.
- **Deutsche Oberfläche**: alle Texte, Dialoge und Meldungen.
- **Startmenü-Eintrag** unter Linux („PDF unterschreiben“, Kategorie Büro), im Terminal
  startet das Programm mit `signfeder`.

Unverändert gilt alles aus SignCanvas: zeichnen, tippen oder als PNG importieren, Initialen,
Datum und Text, Farben, gespeicherte Unterschriften, hochaufgelöster Export.

## Installation

Downloads gibt es unter [Releases](https://github.com/IcHiAT/SignFeder/releases).

**Linux (Debian, Ubuntu, Mint)**, `.deb`:

```bash
sudo apt install ./SignFeder_1.0.0_amd64.deb
```

**Linux (andere Distributionen)**, AppImage:

```bash
chmod +x SignFeder_1.0.0_amd64.AppImage
./SignFeder_1.0.0_amd64.AppImage
```

**Windows**: `SignFeder_1.0.0_x64-setup.exe` herunterladen und ausführen. Windows zeigt
eventuell eine SmartScreen-Warnung, weil das Programm nicht signiert ist
(„Weitere Informationen“ → „Trotzdem ausführen“).

## Selbst bauen

Voraussetzungen: Node.js ≥ 20.19, npm, Rust und die
[Tauri-Voraussetzungen](https://v2.tauri.app/start/prerequisites/)
(unter Debian/Ubuntu: `libwebkit2gtk-4.1-dev libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev`).

```bash
git clone https://github.com/IcHiAT/SignFeder.git
cd SignFeder
npm ci
npm test
npm run build:desktop
```

Die Pakete liegen danach in `apps/signcanvas-editor/src-tauri/target/release/bundle/`.
Weitere Hinweise: [docs/TAURI_WEB_SETUP.md](docs/TAURI_WEB_SETUP.md).

Hinweis: Interne Namen (Ordner `apps/signcanvas-editor`, Rust-Paket `signcanvas_editor`,
lokaler Speicherordner) heißen weiter wie im Original. So bleibt der Fork nah am Original
und Änderungen lassen sich leichter zurückgeben.

## Lizenzen

- **Code:** MIT, siehe [LICENSE](LICENSE). Copyright (c) 2026 Mehul Suresh, Änderungen für
  SignFeder Copyright (c) 2026 IcHiAT.
- **Schriften:** 12 Schriften stehen unter der SIL Open Font License 1.1, Homemade Apple und
  Satisfy unter der Apache License 2.0. Die Lizenztexte liegen in
  [`apps/signcanvas-editor/src/assets/fonts/licenses/`](apps/signcanvas-editor/src/assets/fonts/licenses/).
  Great Vibes, Allura und Alex Brush kommen über die `@fontsource`-Pakete.

---

## English summary

SignFeder is a German-language fork of [SignCanvas](https://github.com/mehulsuresh/pdf-signature-editor-desktop)
by Mehul Suresh (MIT). It is a local-first desktop app for signing PDFs with a typed cursive
signature, with no cloud, no account and no upload.

Changes compared to SignCanvas:

- 14 bundled script fonts instead of 3 (Caveat is the default), all available offline
- a large font overview: the typed name is shown in every font as a grid, one click picks it
- German user interface
- Linux start-menu entry

Downloads for Linux (`.deb`, AppImage) and Windows (`.exe`) are on the
[Releases](https://github.com/IcHiAT/SignFeder/releases) page. Code is MIT-licensed;
fonts are under OFL 1.1 or Apache 2.0 (see the `licenses` folder above).
