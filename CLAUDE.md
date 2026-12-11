# PDF Werkstatt

PDF-Werkzeugkasten fürs iPhone (für mich und meine Freundin): scannen, komprimieren, unterschreiben, OCR, zusammenfügen usw. Live: https://nico9399.github.io/pdf-werkstatt/
Allgemeine Regeln stehen in der CLAUDE.md im Ordner darüber (falls vorhanden). Details und Lizenzen: README.md.

## Grundsätze
- Alles lokal im Browser: kein Upload, kein Login, keine Datenbank. Extras nur optional.
- Bibliotheken liegen lokal in `vendor/` (Ghostscript-WASM in `worker.js`, pdf-lib, PDF.js, OpenCV.js, tesseract.js, JSZip, SortableJS). Keine CDNs einbauen.
- Lizenzen beachten (Ghostscript AGPL-3.0): Quellcode bleibt öffentlich, README-Lizenzhinweise aktuell halten.
- `sw.js`: Cache `pdfw-vNN` bei jeder Änderung hochzählen.

## Fallen
- Alle Funktionen teilen sich einen Gültigkeitsbereich: Funktionsnamen dürfen nicht doppelt vorkommen.
- OCR-Textebene mit Deckkraft 0, nicht Modus „unsichtbar“ (Ghostscript verwirft den sonst).
- PDF.js-Dokumente über `loadingTask.destroy()` schließen.

## Design
„Dunkel & edel“ nach Apple-Richtlinien: Glas nur für untere Leiste und Fenster, Dynamic Type, Tippflächen ≥ 44 pt. Helle Variante folgt der iPhone-Einstellung, Scan-Editor bleibt dunkel.
