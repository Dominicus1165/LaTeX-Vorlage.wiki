# Vorbereitung
❗Wenn Schritt 3 nicht geht, dann `App Installer` im Windows Store aktualisieren.\
Wenn du das nicht möchtest, kannst du dir auch alle Tools selbst installieren. 
1. PowerShell oder neues Terminal öffnen
2. [MikTeX Download](https://miktex.org/download) ❗Nur für dich installieren❗
3. Befehle eingeben
```PowerShell
winget install -e --id StrawberryPerl.StrawberryPerl                # Sprache Perl (für Latex Workshop)
winget install -e -s winget --id JabRef.JabRef                      # Quellenverwaltung
winget install -e -s winget --id Microsoft.VisualStudioCode         # VSCode
winget install -e -s winget --id Python.Python.3                    # für Quelltext
```
4. ❗Wenn SVG Dateien verwendet werden, wird Inkscape ([Download](https://inkscape.org/release)) benötigt
5. ❗Funktioniert Python? `PowerShell öffnen`➡️`python --version` sollte funktionieren.\
Nein?
# Quellenverwaltung
JabRef ist ein einfaches Tool, um Quellen zu verwalten.\
❗Solltest du **nicht** den Befehl oben verwenden, dann hier.
### [JabRef Download](https://www.fosshub.com/JabRef.html)
Einfach die `sources.bib` Datei öffnen.\
Unter `Optionen`➡️`Einstellungen`➡️`Allgemein`➡️`Standard-Bibliotheksmodus` muss `biblatex` ausgewählt werden.

In der Datei `sources.bib` muss ganz unten folgendes stehen:
```
@Comment{jabref-meta: databaseType:biblatex;}
```

# Visual Studio Code
❗Solltest du **nicht** den Befehl oben verwenden, dann hier.
### [Visual Studio Code Download](https://code.visualstudio.com/Download)
Die restlichen Schritte sind im Kapitel [Editor](Editor).