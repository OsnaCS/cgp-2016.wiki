### Vorwort

Auf dieser Seite wird beschrieben, wie ihr den Editor „Sublime Text“ (oft auch nur „Sublime“) einrichtet, um möglichst effektiv zu programmieren. Falls während des Tutorials etwas nicht  wie beschrieben funktioniert und euer Sitznachbar auch nicht Bescheid weiß, richtet euch am Besten direkt an den Tutor eures Vertrauens :wink:.

In diesem Tutorial werden einige Konventionen benutzt. z.B. werden Tasten mit Monospace in eckigen Klammern gekennzeichnet, also z.B. `[Z]`. `[Strg]`, `[Alt]` und `[Shift]` sollten klar sein; mit `[Super]` ist die „Windows“- bzw. „Start“-Taste gemeint. Code-Tags wie `$ foo bar` bedeuten, dass `foo bar` (ohne Dollar-Zeichen!) auf dem Terminal ausgeführt wird. Eine Auflistung 'FooBar' >> 'Cheese' bedeutet, dass ihr in der Menüleiste erst den Eintrag "FooBar" und im aufklappenden Untermenü den Eintrag "Cheese" anklicken sollt.

# Vorbereitung

Auf den CIP-PCs sollte bereits Sublime 3 installiert sein. Um das zu testen, startet Sublime...

- über das Ubuntu-Menü, indem ihr `[Super]` drückt, "Sublime" eingebt und `[Enter]` drückt
- über das Terminal (mit `$ subl`)

Vergewissert euch anschließend, dass ihr Version 3 installiert habt indem ihr `$ subl --version` ausführt. Versionen der Bauart `3xxx` sind richtig.

Falls einer der Schritte bei euch nicht das gewünschte Ergebnis erzielt, obwohl ihr an einem CIP-PC sitzt, sagt einem Tutor Bescheid. Falls ihr an einem eigenen PC arbeitet, könnt ihr Sublime [von hier](https://www.sublimetext.com/3) installieren (nicht selber auf CIP-PCs installieren!).

# Einrichtung

Um Sublime effizient nutzen zu können, installieren wir uns nun ein paar Plugins. 

### PackageControl installieren

PackageControl ist ein wunderbares Plugin zur Verwaltung von Plugins. Installiert dieses Plugin, indem ihr den Python-Code von [dieser Seite](https://packagecontrol.io/installation)(`import urllib ... write(by)`) in die Zwischenablage kopiert. In Sublime öffnet ihr nun die interne Console über 'View' >> 'Show Console', fügt den kopierten Code in das Eingabefeld unter der Console ein und drückt Enter. Nach kurzem Warten sollte es fertig installiert sein und ihr solltet dann Sublime einmal neustarten. 

Um zu testen, ob die Installation funktioniert hat, öffnet mit mit `[Strg]` + `[Shift]` + `[P]` das Kommando-Panel. Hier könnt ihr mit Fuzzy-Matching (ihr müsst nicht *exakt* tippen, was ihr sucht) nach Befehlen suchen, um diese auszuführen. Sucht nach "Package"; nun sollten mehrere Befehle, wie "Package Control: Add Channel", gezeigt werden. Nun könnt ihr jederzeit **neue Plugins installieren**, indem ihr ...

1. Mit `[Strg]` + `[Shift]` + `[P]` das Kommando-Panel öffnet
2. Nach dem Eintrag "Package Control: Install Package" sucht (es reicht oft nur "install" einzugeben) und mit Enter auszuführt
3. Kurz wartet
4. Nach dem Plugin sucht
5. Dieses mit `[Enter]` installiert

### Plugin `Whitespace`

Installiert nun zunächst das Paket "Whitespace" (nicht "Highlight Whitespaces").

Bearbeitet außerdem noch eure Konfiguration unter 'Preferences' >> 'Settings -- User' und fügt diese Werte hinzu:

```
    "remove_trailing_whitespace_on_save": true,
    "ensure_single_trailing_newline": true,
```

### GLSL Syntax Highlighting

Um Shader gut zu bearbeiten, braucht ihr ein GLSL Syntax Highlighting. Installiert dazu das Plugin "OpenGL Shading Language (GLSL)". Um nun die Syntax mit Dateiendungen (`.vert` und `.frag`, eventuell auch `.tesc`, `.tese`, `.geom` und `.comp`) zu assoziieren, öffnet eine Datei mit dieser Endung und klickt 'View' >> 'Syntax' >> 'Open all with current extension' >> 'OpenGL Shading Language' >> 'GLSL'. 

### Konfiguration

Öffnet eure (in JSON geschriebene) Konfigurationsdatei mit 'Preferences' >> 'Settings -- User'. Diese sollte noch (bis auf eventuell geschweifte Klammern) leer sein. Kopiert diesen Inhalt in eure Konfiguration und speichert ab:

```
{
    // Important: remove whitespaces and ensure single trailing newline
    "remove_trailing_whitespace_on_save": true,
    "ensure_single_trailing_newline": true,
    "ignore_whitespace_only_lines": false,
    "ignore_whitespace_on_current_line": false,

    // Important: check line length
    "rulers":
    [
        80,
        100
    ],

    // Important: the same settings for all attendees
    "tab_size": 4,
    "translate_tabs_to_spaces": true,

    // Personal preferences, explained below
    "auto_complete_commit_on_tab": true,
    "color_scheme": "Packages/Color Scheme - Default/Solarized (Dark).tmTheme",
    "enable_tab_scrolling": false,
    // "font_face": "Fira Code", // activate this after downloading the font

    // Sublime inserted this, don't mess with this :P
    "ignored_packages":
    [
        "Vintage"
    ]
}
```

Der erste Block an Konfigurationen ist wichtig, um gewisse Eigenschaften der Dateien permanent aufrecht zu erhalten. Der zweite Block fügt zwei leichte vertikale Linien nach 80 und nach 100 Zeichen hinzu, sodass es einfacher wird die maximale Zeichenlänge einzuhalten. Diese beiden Stil-Richtlinien werden beim Erstellen eines Pull-Requests automatisch geprüft.

Ein paar empfohlene Einstellungen, die aber nicht zwingend sind:

- `auto_complete_commit_on_tab`: Sobald diese Einstellung aktiviert ist, übernimmt man den Vorschlag der Autovervollständigung mit `[Tab]` statt mit `[Enter]`. Dies scheint zunächst einmal komisch, da es anders ist als in anderen Editoren, hat aber auf lange Sicht deutliche Vorteile (weniger Mehrdeutigkeit, bessere Erreichbarkeit, ...).
- `color_scheme`: [Solarized](http://ethanschoonover.com/solarized) ist ein Farbschema, das extra zum Programmieren und zum Schonen der Augen entwickelt wurde. Weitere Farbschemata können über 'Preferences' >> 'Color Scheme' eingestellt werden.
- `enable_tab_scrolling`: Wenn dies aktiviert ist, behalten die Tabs immer eine gewisse Mindestbreite, allerdings muss man aber eventuell durch die Tabs scrollen, da nicht alle Tabs sichtbar sind. Empfohlen mit `false` zu deaktivieren.
- `font_face`: Schriftarten sind wichtiger, als man denkt. Ich kann ["Fira Code"](https://github.com/tonsky/FiraCode), ["Inconsolata"](http://www.levien.com/type/myfonts/inconsolata.html) oder ["Source Code Pro"](https://github.com/adobe-fonts/source-code-pro) empfehlen. Diese müssen aber unter Umständen noch heruntergeladen und installiert werden ([Anleitung Ubuntu](https://wiki.ubuntuusers.de/Schriften/#Installation)). Ihr könnt auch bei der Standardschriftart bleiben, nur nutzt auf jeden Fall keine Schriftart mit variabler Breite!

### Auskommentieren aktivieren

Ein nützliches Shortcut muss leider erst aktiviert werden. Öffnet dazu 'Preferences' >> 'Key Bindings -- User' und kopiert diese Zeile zwischen die eckigen Klammern:

```
{ "keys": ["ctrl+shift+7"], "command": "toggle_comment", "args": { "block": false } }
```

# Weiteres

Es wird euch später helfen, euch mit den wichtigsten Shortcuts und Befehlen aus Sublime anzufreunden: [[Sublime Cheat Sheet]].