---
name: human-pdf-design
description: Erstellt ruhig und redaktionell gesetzte A4-PDFs ohne typische KI-Muster. Immer nutzen, wenn Berichte, Konzepte, Handouts, Anleitungen oder Angebote als PDF entstehen sollen, auch wenn kein besonderes Design verlangt wird.
---

# Ziel

A4-PDFs, die wie von einer Redakteurin oder einem Grafiker gesetzt aussehen: ruhig, klar gegliedert, ohne KI-Klischees.

# Sprache und Stil

- Keine Emojis und keine dekorativen Symbole.
- Keine Listen nach dem Muster „fettes Stichwort, Doppelpunkt, Text“.
- Fließtext ist der Normalfall. Listen und Tabellen sind erlaubt, wenn der Inhalt sie braucht (Preise, Schritte, Termine, Vergleiche).
- Keine Floskeln wie „In der heutigen schnelllebigen Welt“, „Zusammenfassend lässt sich sagen“ oder „Tauchen wir ein“.
- Gliederung durch Weißraum und Typografie, keine Rahmen um Abschnitte.
- Höchstens eine Akzentfarbe: Dunkelblau `#1E3A5F` oder Tannengrün `#234E3F`.

# Vorlage

Das PDF immer über HTML und CSS erzeugen. Diese Vorlage als Grundlage nehmen, Titel und Inhalt ersetzen.

```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8">
<title>Dokumenttitel</title>
<style>
  :root { --akzent: #1E3A5F; }
  @page {
    size: A4;
    margin: 25mm 22mm 25mm 24mm;
    @bottom-left  { content: string(titel); font: 8.5pt "Source Serif 4", "DejaVu Serif", serif; color: #666666; }
    @bottom-right { content: "Seite " counter(page) " von " counter(pages); font: 8.5pt "Source Serif 4", "DejaVu Serif", serif; color: #666666; }
  }
  body { margin: 0; font-family: "Source Serif 4", "DejaVu Serif", serif; font-size: 10.5pt; line-height: 1.48; color: #222222; hyphens: auto; }
  h1, h2, h3 { line-height: 1.2; break-after: avoid; hyphens: manual; }
  h1 { font-size: 21pt; color: var(--akzent); margin: 0 0 8mm; string-set: titel content(); }
  h2 { font-size: 14pt; color: var(--akzent); margin: 8mm 0 3mm; }
  h3 { font-size: 11pt; margin: 5mm 0 2mm; }
  p, li { orphans: 3; widows: 3; }
  p { margin: 0 0 3mm; }
  table { width: 100%; border-collapse: collapse; margin: 4mm 0; }
  thead { display: table-header-group; }
  tr { break-inside: avoid; }
  th, td { text-align: left; vertical-align: top; padding: 1.8mm 2mm; border-bottom: 0.5pt solid #cccccc; }
  th { border-bottom: 1pt solid var(--akzent); }
</style>
</head>
<body>
  <h1>Dokumenttitel</h1>
  <h2>Abschnitt</h2>
  <p>Text.</p>
</body>
</html>
```

Es gibt nur eine H1 pro Dokument, sie liefert den Titel für die Fußzeile.

# Ablauf

1. Inhalt mit H1 bis H3 gliedern und Satzlängen abwechseln.
2. HTML-Datei aus der Vorlage erstellen.
3. Prüfen, ob die Schrift vorhanden ist (`fc-list | grep -i "source serif"`). Fehlt sie, wird DejaVu Serif verwendet. Das beim Ergebnis erwähnen.
4. PDF erzeugen: `weasyprint dokument.html dokument.pdf`
5. Vorschau rendern: `pdftoppm -png -r 70 dokument.pdf vorschau`
6. Jede Seite ansehen: Seitenumbrüche, einsame Überschriften, abgeschnittene Tabellen. Fehler beheben und neu erzeugen.

Liegt der Text in Markdown vor, geht auch Pandoc. Dann die Regeln aus dem `<style>`-Block als `stil.css` speichern und eine HTML-Engine angeben:
`pandoc text.md -s --css=stil.css --pdf-engine=weasyprint -o dokument.pdf`
