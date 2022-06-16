❗Sieh dir die Struktur der Vorlage nebenbei an. ❗\
Es gibt eine Hauptdatei. Diese ist im Hauptordner und lautet `MeinTitel.tex`.

Alle anderen Dateien sind bestenfalls in einem separaten Ordner zu speichern.
Speichert also Kapitel in `text`➡️`chapters` und so weiter.

Der Ordner `backend` beinhaltet das Abkürzungsverzeichnis `glossary`, die Pakete und Befehle und die Literatur `sources`.

# Hauptdatei
Hier muss eigentlich nichts geändert werden.

### Optionen
* `\parskip 2mm` ist der Abstand zwischen zwei Absätzen.
* `\nocite{*}` sorgt dafür, dass alle Quellen aus `sources.bib` angezeigt werden, auch wenn nicht zitiert.

### Arten von Listen
Selbstständig auskommentieren
* `\tableofcontents` Inhaltsverzeichnis
* `\listoffigures` Abbildungsverzeichnis
* `\listoftables` Tabellenverzeichnis
* `\listoflistings` Quelltextverzeichnis
* `\printnoidxglossaries` Abkürzungsverzeichnis

Wenn das Inhaltsverzeichnis auf der linken Seite beginnen soll, weil es mehrseitig ist und alles sichtbar sein soll.
```tex
% Statt

\tableofcontents

% setze

\KOMAoptions{open=left}
\tableofcontents				% Inhaltsverzeichnis
\KOMAoptions{open=right}

```