Vor diesem Tutorial auf jeden Fall erst [[Allgemeines Einrichten von Sublime Text]] durchführen!

### Tools testen
Die Sublime Plugins nutzen Tools, die schon auf eurem PC installiert sein sollten. Testet bitte das bitte kurz:

- `$ rustfmt -V` sollte eine Version wie `0.5.0` ausgeben
- `$ racer complete std::io::B` sollte ein paar Vorschläge anzeigen (z.B. `BufReader`)

### Plugin "Anaconda Rust"
Installiert zuerst das Plugin "Anaconda" und danach das Plugin "anaconda_rust" auf gewohntem Wege. Nun bearbeitet eure Shortcuts mit 'Preferences' >> 'Key Bindings -- User' und fügt folgendes zum bisherigen Inhalt ein (Achtung: eventuell Kommata hinzufügen, um gültiges JSON zu erhalten):

```json
    {
        "command": "rust_goto", "keys": ["ctrl+.", "ctrl+g"], "context": [
            {"key": "selector", "operator": "equal", "operand": "source.rust"}
        ]
    },
    {
        "command": "rust_doc", "keys": ["ctrl+.", "ctrl+d"], "context": [
            {"key": "selector", "operator": "equal", "operan": "source.rust"}
        ]
    }
```
