# ZRH Flughafen-Manager

Ein Wirtschafts- und Betriebsspiel: Du bist der Flughafen Zürich. Airlines fliegen nach ihrem Flugplan, du sorgst dafür, dass am Boden alles klappt.

**Jetzt spielen:** Lade unter [Releases](../../releases/latest) die Datei `zrh-flughafen-manager.html` herunter und öffne sie mit Doppelklick. Es braucht keine Installation und kein Internet.

## Was du managst

- **Echtes Layout von Zürich:** Pisten 10/28, 14/32 und 16/34, das Rollwegnetz und 252 Standplätze (Dock A, B/D, E, Echo Nord, Zone West, Remote-Bereiche, Werft, Business Aviation)
- **Bodenabfertigung** jedes Flugzeugs: Gepäck, Reinigung, Catering, Betankung, Wasser, Pushback, Busse, Bodenstrom, PRM, Fracht, Enteisung
- **Schengen und Nicht-Schengen**, Sicherheits- und Passkontrolle, Umsteiger mit Mindestumsteigezeit
- **Schichtplan** (Früh, Spät, Nacht), Personal einstellen, Fahrzeuge kaufen, Fremdfirmen mieten
- **Slots:** Sommer- und Winterflugplan, Slotkonferenz, 80-%-Regel, Anfragen der Airlines
- **Pisten und Sicherheit:** Winterdienst, Feuerwehrkategorie, Vogelschlag, Drohnen, Notfälle
- **Finanzen, Lärm und Politik:** Gebühren, Nachtsperre, Akzeptanz in der Region, CO₂

## Auf den Desktop holen

1. Unter [Releases](../../releases/latest) die Datei `zrh-flughafen-manager.html` herunterladen.
2. Die Datei auf den Desktop ziehen (oder in einen Ordner deiner Wahl).
3. Doppelklick: Das Spiel öffnet sich im Browser. Der Spielstand wird im Browser gespeichert, also immer mit demselben Browser spielen.

**Als App mit eigenem Fenster:** Wird das Repository über GitHub Pages oder einen anderen Webserver bereitgestellt, erscheint oben der Knopf «Als App installieren» (Chrome und Edge). Manifest, Icons und Offline-Speicher (`manifest.webmanifest`, `icons/`, `sw.js`) sind schon dabei.

## Technik

Eine einzige HTML-Datei ohne Abhängigkeiten (HTML, CSS, JavaScript, Canvas). Der Spielstand liegt im `localStorage` des Browsers.

## Daten und Hinweise

- Karte (Pisten, Rollwege, Gebäude, Standplätze): © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), lizenziert unter der [ODbL](https://opendatacommons.org/licenses/odbl/).
- Inoffizielles Fanprojekt. Kein Bezug zur Flughafen Zürich AG oder zu den genannten Airlines. Firmen der Bodenabfertigung sind erfunden, Flugpläne und Zahlen sind vereinfacht.
