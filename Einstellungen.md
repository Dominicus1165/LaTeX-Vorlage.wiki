Einstellungen zu VSCode sind in `.vscode`.\
Einstellungen zu LaTeX sind in `packages.tex` und `commands.tex`.

Neue Pakete und Befehle entsprechend einsortieren.\
❗Die Reihenfolge **kann** wichtig sein.❗

## commands.tex
In `commands.tex` müsst ihr euren Titel, Autor, Thema, ... setzen.

`\KOMAoption{listof}{chapterentry}` hat Einfluss auf die Darstellung von Abbildungsverzeichnis und co.
Wenn euch die Darstellung nicht gefällt, einfach auskommentieren/löschen.

## VSCode
❗`Datei`➡️`Automatisch Speichern` unbedingt setzen

## Umgebungen
Viele Umgebungen haben eigene Einstellungen.
```tex
\begin{Umgebung}[einstellungen=wert]
    Inhalt
\end{Umgebung}
```

## Einheiten
Die wichtigsten Einheiten für Abstände sind:
* `cm`: Zentimeter
* `em`: Breite eines großen "M" in der aktuellen Schriftart
* `mm`: Millimeter
