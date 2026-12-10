# ZRH Flughafen-Manager

Ein Wirtschafts- und Betriebsspiel: Du führst einen Flughafen. Airlines fliegen nach ihrem Flugplan, du sorgst dafür, dass am Boden alles klappt. Das Spiel läuft in Echtzeit, auch wenn es geschlossen ist. Mit dem Zeitraffer (bis 1200-fach) oder «+1 Tag» geht es schneller.

## ▶ Jetzt spielen: https://kevinspillmann2-arch.github.io/zrh-flughafen-manager/

Diesen Link kannst du weitergeben. Er zeigt immer die neueste Version.

## Was du managst

- **Drei echte Flughäfen:** Zürich (Pisten 10/28, 14/32, 16/34, Docks A, B/D, E), London Heathrow (zwei parallele Pisten, Terminals 2 bis 5) und Frankfurt (vier Pisten, Terminal 1 bis 3, CargoCity)
- **3D-Ansicht** mit echten Schatten, Himmel und Sonnenstand passend zur Spielzeit. Alle 15 Flugzeugtypen sind nach den echten Massen gebaut: Länge, Spannweite, Höhe, Rumpfquerschnitt, Flügelpfeilung, Triebwerkspositionen, Fahrwerk mit der richtigen Radzahl, Türen und Fensterreihen
- **Echte Flugphasen:** 3°-Anflug mit Abfangen und Aufsetzen, Start mit Rotation und Steigflug, Lichter an den Flugzeugen (Positions-, Blitz-, Lande- und Rollscheinwerfer)
- **Befeuerung:** Pistenrand-, Mittellinien- und Aufsetzzonenfeuer, Anflugbefeuerung mit Lauflicht, PAPI, Rollwegfeuer und Haltebalken
- **Planungstafel:** Flüge auf einer Zeitachse verschieben und den Airlines als Vorschlag schicken. Sie antworten mit Zusage oder Begründung
- **Eigener Flughafen:** Zeichne Pisten, Rollwege mit Kurven, Vorfelder, Terminals, Standplätze und Enteisungsplätze frei auf ein leeres Feld, oder setze ganze Gate-Reihen mit Fluggastbrücken, fertige Terminal-Bausätze und Gebäude wie Tower, Hangar und Hotel
- **Mehrere Spielstände**, zum Beispiel einer pro Flughafen, mit Export und Import als Datei
- **Einstellungen** (Schwierigkeit, Farbschema, Karte) und ein Tutorial zum Mitmachen, bei dem du jeden Schritt selbst ausführst
- **Bodenabfertigung** jedes Flugzeugs: Gepäck, Reinigung, Catering, Betankung, Wasser, Pushback, Busse, Bodenstrom, PRM, Fracht, Enteisung
- **Schengen und Nicht-Schengen**, Sicherheits- und Passkontrolle, Umsteiger mit Mindestumsteigezeit
- **Schichtplan** (Früh, Spät, Nacht), Personal einstellen, Fahrzeuge kaufen, Fremdfirmen mieten
- **Slots:** Sommer- und Winterflugplan, Slotkonferenz, 80-%-Regel, Anfragen der Airlines
- **Pisten und Sicherheit:** Winterdienst, Feuerwehrkategorie, Vogelschlag, Drohnen, Notfälle
- **Finanzen, Lärm und Politik:** Gebühren, Nachtsperre, Akzeptanz in der Region, CO₂

## Auf den Desktop holen

**Als App (empfohlen):** Öffne den Spiel-Link in Chrome oder Edge und klicke oben auf «Als App installieren». Das Spiel bekommt ein eigenes Fenster und ein Symbol auf dem Desktop bzw. im Startmenü. Es läuft auch offline und **aktualisiert sich selbst**: Gibt es eine neue Version, erscheint oben ein roter Balken mit «Jetzt laden». Der Spielstand bleibt erhalten.

**Als Datei:** Unter [Releases](../../releases/latest) `zrh-flughafen-manager.html` herunterladen, auf den Desktop legen und mit Doppelklick öffnen. Ist online eine neuere Version da, zeigt das Spiel einen Hinweis mit Link zur neuen Datei. Achtung: Die Datei und die Online-Version haben getrennte Spielstände.

## Updates

Jede neue Version erscheint sofort unter dem Spiel-Link und unter [Releases](../../releases). Was sich geändert hat, steht in den Release-Notizen.

## Technik

Eine einzige HTML-Datei ohne Abhängigkeiten (HTML, CSS, JavaScript, Canvas). Der Spielstand liegt im `localStorage` des Browsers.

## Daten und Hinweise

- Karte (Pisten, Rollwege, Gebäude, Standplätze): © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), lizenziert unter der [ODbL](https://opendatacommons.org/licenses/odbl/).
- Inoffizielles Fanprojekt. Kein Bezug zur Flughafen Zürich AG, zu Heathrow Airport Limited, zur Fraport AG oder zu den genannten Airlines. Firmen der Bodenabfertigung sind erfunden, Flugpläne und Zahlen sind vereinfacht.
