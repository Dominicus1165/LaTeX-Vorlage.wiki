# Hallo, dies ist mein Wiki für eine Latex-Vorlage.

**Aussprache**: Der Erfinder sagt, dass alle Aussprachen erlaubt sind außer L-A-Tek.\
Für gewöhnlich wird Latek oder Latech (wie in Ich) verwendet.\
Das Textsatzsystem TeX, auf der LaTeX aufbaut, hat aber als Aussprache Tech (wie ich ach).

❗Wichtiges ist markiert❗

# Editor
Dieses Handbuch ist für die Verwendung von **Visual Studio Code** ([Download](https://code.visualstudio.com/Download)) ausgelegt.\
Theoretisch geht auch Overleaf oder TexStudio, aber alle Einstellungen und Tipps werden nicht möglich sein.

Gute / <u>Zwingend benötigte</u> Addons sind:
* Better Commands
* German Language Pack
* GitLens
* <u>LaTeX Workshop</u>
* <u>LTeX – LanguageTool</u>
* Material Icon Theme

Über `Strg + ,` könnt ihr Einstellungen öffnen.\
Über `Strg + Shift + P` könnt ihr Befehle eingeben.\
Die wichtigsten Einstellungen habe ich bereits getätigt. Diese sind im Ordner `.vscode` zu finden.


# Dateistruktur
❗Sieh dir die Struktur der Vorlage nebenbei an. ❗\
Es gibt eine Hauptdatei. Diese ist im Hauptordner und lautet `MeinTitel.tex`.

Alle anderen Dateien sind bestenfalls in einem separaten Ordner zu speichern.
Speichert also Kapitel in `text`➡️`chapters` und so weiter.

Der Ordner `backend` beinhaltet das Abkürzungsverzeichnis `glossary`, die Pakete und Befehle und die Literatur `sources`.

# Einstellungen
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

# Gliederung

`\chapter{Kaptiteltitel}`\
Etwas Text.\
`\section{Beispiel Unterkapitel}`\
Etwas Text.\
`\subsection{Beispiel Unterunterkapitel}`\
Etwas Text.\
`\subsubsection{Beispiel Unterunterunterkapitel}`\
Etwas Text.\
`\paragraph{Beispiel Unterunterunterunterkapitel} % unnummeriert`\
Etwas Text.\
`\subparagraph{Beispiel Unterunterunterunterunterkapitel} % unnummeriert`\
Etwas Text.\
`\section*{Unterkapitel nicht in Inhaltsverzeichnis}`\
Etwas Text.

Mit einem `*` kann man Dinge im Inhaltsverzeichnis ausblenden.\
Das ist für das _Abstract_ relevant, welches mit `\chapter*{Abstract}` eingeleitet wird.