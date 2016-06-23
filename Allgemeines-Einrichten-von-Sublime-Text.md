### Vorwort

Auf dieser Seite wird beschrieben, wie ihr den Editor „Sublime Text“ (oft auch nur „Sublime“) einrichtet, um möglichst effektiv zu programmieren. Falls während des Tutorials etwas nicht  wie beschrieben funktioniert und euer Sitznachbar auch nicht Bescheid weiß, richtet euch am Besten direkt an den Tutor eures Vertrauens 

In diesem Tutorial werden einige Konventionen benutzt. Z.B. werden Tasten mit Monospace in eckigen Klammern gekennzeichnet, also z.B. `[Z]`. `[Strg]`, `[Alt]` und `[Shift]` sollten klar sein; mit `[Super]` ist die „Windows“- bzw. „Start“-Taste gemeint. Code-Tags wie `$ foo bar` bedeuten, dass `foo bar` (ohne Dollar-Zeichen!) auf dem Terminal ausgeführt wird.

# Vorbereitung

Auf den CIP-PCs sollte bereits Sublime 3 installiert sein. Um das zu testen, startet Sublime...

- über das Ubuntu-Menü, indem ihr `[Super]` drückt, "Sublime" eingebt und `[Enter]` drückt
- über das Terminal (mit `$ subl`)

Vergewissert euch anschließend, dass ihr Version 3 installiert habt indem ihr `$ subl --version` ausführt. Versionen der Bauart `3xxx` sind richtig.

Falls einer der Schritte bei euch nicht das gewünschte Ergebnis erzielt obwohl ihr an einem CIP-PC sitzt, sagt dem Tutor eures Vertrauens Bescheid :wink:. Falls ihr an einem eigenen PC arbeitet, könnt ihr Sublime [von hier](https://www.sublimetext.com/3) installieren (nicht selber auf CIP-PCs installieren!).

# Einrichtung

Um Sublime effizient nutzen zu können, installieren wir uns nun ein paar Plugins. 

### PackageControl installieren

PackageControl ist ein wunderbares Plugin zur Verwaltung von Plugins. Installiert dieses Plugin, indem ihr den Python-Code von [dieser Seite](https://packagecontrol.io/installation)(`import urllib ... write(by)`) in die Zwischenablage kopiert. In Sublime öffnet ihr nun die interne Console über 'View' >> 'Show Console', fügt den kopierten Code in das Eingabefeld unter der Console ein und drückt Enter. Nach kurzem Warten sollte es fertig installiert sein und ihr solltet dann Sublime einmal neustarten. 

Um zu testen, ob die Installation funktioniert hat, öffnet mit mit `[Strg]` + `[Shift]` + `[P]` die Kommando-Box. Hier könnt ihr mit Fuzzy-Matching (ihr müsst nicht *exakt* tippen, was ihr sucht) nach Befehlen suchen, um diese auszuführen. Sucht nach "Package"; nun sollten mehrere Befehle, wie "Package Control: Add Channel", gezeigt werden. Nun könnt ihr jederzeit **neue Plugins installieren**, indem ihr ...

1. Mit `[Strg]` + `[Shift]` + `[P]` die Kommando-Box öffnet
2. Nach dem Eintrag "Package Control: Install Package" sucht (es reicht oft nur "install" einzugeben) und mit Enter auszuführt
3. Kurz wartet
4. Nach dem Plugin sucht
5. Dieses mit `[Enter]` installiert