# Hallo, dies ist mein Wiki für eine Latex-Vorlage.

**[Aussprache](https://tex.stackexchange.com/a/17509/272475)**: Der Erfinder sagt, dass alle Aussprachen erlaubt sind außer L-A-Tek.\
Für gewöhnlich wird Lateck oder Latech (wie in Ich) gesagt.\
Das Textsatzsystem TeX, auf der LaTeX aufbaut, wird aber Tech (wie ich ach) ausgesprochen.

❗Wichtiges ist markiert❗

Das Inhaltsverzeichnis rechts beinhaltet weitere wichtige Artikel. Dazu zählen
* Installation LaTeX
* Installation VSCode
* Installation Quellenverwaltung
* Einstellungen
* Best Practices

# Gliederung
```tex
\chapter{Kaptiteltitel}
Etwas Text.
\section{Beispiel Unterkapitel}
Etwas Text.
\subsection{Beispiel Unterunterkapitel}
Etwas Text.
\subsubsection{Beispiel Unterunterunterkapitel}
Etwas Text.
\paragraph{Beispiel Unterunterunterunterkapitel}         % unnummeriert
Etwas Text.
\subparagraph{Beispiel Unterunterunterunterunterkapitel} % unnummeriert
Etwas Text.
\section*{Unterkapitel nicht in Inhaltsverzeichnis}      % nicht im Inhaltsverzeichnis
Etwas Text.
```
Mit einem `*` kann man Dinge im Inhaltsverzeichnis ausblenden.\
Das ist für das _Abstract_ relevant, welches mit `\chapter*{Abstract}` eingeleitet wird.

# Text formatieren
❗Bestimmte Sonderzeichen müssen escaped oder ersetzt werden❗\
❗Auch in `sources.bib`❗\
Das geschieht mit einem `\` vor dem Zeichen.

Beispiel:
* `%` wird zu `\%`
* `_` wird zu `\_`
* `\` wird zu `\textbackslash`

`\textbf{Fett}`\
`\emph{Kursiv}` macht das gleiche wie `\textit{}`\
`\texttt{Monospace}`\
`\enquote{Anführungszeichen}` Es können aber auch ganz normal "" verwendet werden.\

#### Neue Zeilen oder Seiten können auf verschiedene Arten begonnen werden.

Nächste Zeile gleicher Absatz:
```tex
Zeile\\
Neue Zeile

% oder

Zeile\newline
Zeile
```
Nächste Zeile neuer Absatz:
```tex
Zeile
                 % Zeile freilassen
Neue Zeile

% oder

Zeile\par
Zeile
```
Neue Seite:
```tex
Text
\newpage         % neue Seite
Text

% oder

Text
\cleardoublepage % neue Seite auf rechter gedruckter Seite
Text
```

# Aufzählungen

1. Aufzählen mit Strichen
2. Aufzählen mit Nummerierung
3. Eigene Beschriftung vorne

```tex
\begin{itemize}
    \item Text % ergibt - Text
\end{itemize}

\begin{enumerate}
    \item Text % ergibt 1. Text
\end{enumerate}

\begin{description}
    \item[Stichwort] Text % ergibt **Stichwort** Text
\end{description}
```

### Einstellungen Aufzählung
Für `description` relevant:
```tex
[labelwidth = 2.5cm, leftmargin = \leftMargin] % Ausprobieren
```


# Zitieren
```tex
\cite{Quelle}            % ergibt [1] 
\cite[123]{Quelle}       % ergibt [1, S. 123]
\cite[123-125]{Quelle}   % ergibt [1, S. 123-125]
\cite[123, 155]{Quelle}  % ergibt [1, S. 123, 155]
```


# Abkürzungen
### `glossary.tex`
```tex
\newacronym{VSCode}{VSCode}{Visual Studio Code}
\newacronym[shortplural=ABKen, longplural=Abkürzungen]{ABK}{ABK}{Abkürzung}
```
### Im Text
```tex
\acrshort{}     % ergibt ABK
\acrshortpl{}   % ergibt ABKen
\acrlong{}      % ergibt Abkürzung
\acrlongpl{}    % ergibt Abkürzungen
\acrfull{}      % ergibt Abkürzung (ABK)
\acrfullpl{}    % ergibt Abkürzungen (ABKen)
```

# Bilder
Bilder, Tabellen und co. werden im Text referenziert. Das geschieht über ein `\ref{img:Referenz_im_Text}`.

Die Option `[H]` sorgt dafür, dass das Bild exakt an der Stelle im Text ist, wo auch die Umgebung ist.\
Ansonsten schiebt LaTeX das Bild an die am besten geeignete Stelle.
### Einzelnes Bild
```tex
\begin{figure}[H]
    \centering
    \includegraphics[width=0.7\textwidth]{images/Bild.png}
    \caption[Untertitel für beide Bilder}
    \label{img:Referenz_im_Text}
\end{figure}
```
### Mehrere Bilder
#### Variante 1
```tex
\begin{figure}[H]
	\centering

	\subfigure{\includegraphics[width=0.4\textwidth]{images/Bild-1.jpg}}

	\hfill

	\subfigure{\includegraphics[width=0.4\textwidth]{images/Bild-2.jpg}}
    
    \caption{Untertitel für beide Bilder}
    \label{img:Referenz_im_Text}
\end{figure}
```
#### Variante 2
```tex
\begin{figure}[H]
	\centering

    \begin{subfigure}
        \includegraphics[width=0.4\textwidth]{images/Bild-1.jpg}
        \caption{XXX}
        \label{img:Referenz_Bild_1}
    \end{subfigure}

	\hfill

    \begin{subfigure}
        \includegraphics[width=0.4\textwidth]{images/Bild-2.jpg}
        \caption{YYY}
        \label{img:Referenz_Bild_2}
    \end{subfigure}

    \caption{Untertitel für beide Bilder}
    \label{img:Referenz_im_Text}

\end{figure}
```

# Quelltext
Wir verwenden _Minted_ für Quelltext in Farbe und schön.\
Die Einstellungen `[xleft...]` am besten nicht ändern.\
Die Programmiersprache kann beliebig angepasst werden. Die meisten werden erkannt.

Quellcode am besten im vorgesehenen Ordner abspeichern.

```tex
\begin{listing}[H]
    \inputminted[xleftmargin=\parindent,linenos,breaklines]{programmiersprache}{code/datei.dateiendung}
    \caption{Untertitel des Quelltextabschnitts}
    \label{lst:pythondatei.dateiendung}
\end{listing}
```

# Tabellen
Tabellen am besten hiermit erstellen und den Code dann bei euch einfügen.\
[LaTeX Table Generator](https://www.tablesgenerator.com/latex_tables)

# Mathematik
❗Viele Zeichen, etwa `{ }` Klammern oder griechische Buchstaben brauchen Mathematik.

Formeln bastelt ihr am besten [Online (Editor)](https://www.tutorialspoint.com/latex_equation_editor.htm).\
Es gibt zahllose weitere Editoren dafür. Google: `latex equation editor`
### Inline Mathematik
```tex
Hier steht Text und dann kommt \( Mathematik \) und dann wieder Text.
```

### Formeln
```tex
\begin{equation}
    \tanh = seehr kompliziert
    \label{fkt:Referenz_im_Text}
\end{equation}
```