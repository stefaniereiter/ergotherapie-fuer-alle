# ergotherapie für alle

Website von Christina Mayr-Moschen, Ergotherapie für Kinder und Jugendliche in Gnadenwald: https://ergotherapiefueralle.at

Eine statische Website aus HTML und CSS, ohne WordPress, Datenbank oder Build-Schritt. Was im Repository liegt, wird genau so auf den Webspace (Hostinger, `public_html`) übertragen.

## Aufbau

```
index.html              Startseite
leistungen/index.html   Leistungen
ueber-mich/index.html   Über mich (inkl. Weiterbildungen)
gut-zu-wissen/          Ablauf, Abrechnung, Terminabsage
impressum/, datenschutz/
404.html                Fehlerseite
assets/css/style.css    gesamtes Styling (Farben als CSS-Variablen oben)
assets/js/main.js       mobiles Menü
assets/fonts/           Roboto und Roboto Slab, selbst gehostet (kein Google Fonts)
assets/img/             Fotos als WebP in 600 und 1200 px, Logo und Illustrationen als SVG
.htaccess               HTTPS-Weiterleitung, Caching, 404-Seite, alte WordPress-Adressen
```

Kopf- und Fußzeile stehen in jeder Seite. Wer die Navigation ändert, ändert sie in allen HTML-Dateien.

## Häufige Änderungen

- **Neue Weiterbildung:** in `ueber-mich/index.html` in der Liste `<dl class="timeline">` oben ein Paar `<dt>Jahr</dt><dd>Titel</dd>` einfügen.
- **Neues Foto:** als WebP in 600 und 1200 px Breite nach `assets/img/` legen und wie die vorhandenen Bilder mit `srcset` einbinden.
- **CSS geändert:** in allen HTML-Dateien die Versionsnummer in `style.css?v=…` hochzählen, damit Browser die neue Datei laden.
