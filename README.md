# Herzog Kommunikation – Website

Statische Website für www.herzog-kommunikation.ch, gehostet auf Netlify.

## Inhalt
- `index.html` – Startseite (One-Pager)
- `impressum.html`, `datenschutz.html` – rechtliche Seiten (erreichbar unter /impressum und /datenschutz)
- `404.html` – Fehlerseite
- `css/style.css` – gemeinsame Styles und Schriften
- `img/` – Logo, Porträt, Favicon
- `fonts/` – Ersatzschriften Inter und Inter Tight (lokal, ohne Google-Server)
- `netlify.toml` – Weiterleitungen von alten WordPress-Adressen und Sicherheits-Header

## Änderungen
Texte direkt in den HTML-Dateien anpassen und committen. Netlify veröffentlicht jede Änderung auf GitHub automatisch.

## Adobe Fonts (Neue Haas Grotesk)
In jeder HTML-Datei steht im `<head>` ein Kommentar für Adobe Fonts.
Dort die `<link rel="stylesheet" href="https://use.typekit.net/…">`-Zeile aus dem Adobe-Fonts-Webprojekt einfügen.
Die Schriftnamen `neue-haas-grotesk-display` und `neue-haas-grotesk-text` sind bereits hinterlegt.
