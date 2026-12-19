# Studio Leyla - Musterwebsite

![Startseite von Studio Leyla](bilder/hero-portraet-1600.webp)

Musterwebsite für ein Kosmetikstudio. Der Betrieb ist frei erfunden: Name, Personen,
Anschrift, Telefonnummer, Preise, Register- und Kammernummern gibt es nicht.
Die Seite gehört zu keinem Kundenauftrag und bietet nichts an.

Live: <https://joermy-studio.github.io/muster-kosmetik/>

Statisches HTML, CSS und JavaScript. Kein Framework, kein Build-Schritt, keine
externe Ressource - Schriften und Bilder liegen im Ordner.

## Aufbau

- Sieben Seiten mit gemeinsamen Layout, Impressum, Datenschutz und Kontakt
- Auswahlhilfe für Behandlungen, die vollständig im Browser läuft
- Lebende Farbverläufe und Glasflächen, auf Kontrast und Datenmenge geprüft
- Erster Aufruf unter 150 KB, alle Schriften und Bilder lokal

## Ansehen

```bash
python scripts/dev-server.py
```

Dann `http://localhost:8080` öffnen.

## Prüfen

```bash
python scripts/pruefen.py
```

Prüft externe Ressourcen, Pflichtbestandteile je Seite, Bilder, interne Links,
das Gewicht des ersten Aufrufs und verbliebene Platzhalter.

## Bilder

Die Fotos stammen von Unsplash und zeigen nicht diesen Betrieb. Urheber und
Lizenz stehen im Impressum der Seite.

## Suchmaschinen

Die Seite ist bewusst auf `noindex` gestellt und `robots.txt` verbietet das
Einlesen. Ein erfundener Betrieb soll nicht in Suchergebnissen auftauchen.
