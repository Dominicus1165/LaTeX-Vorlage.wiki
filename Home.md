# Hallo, dies ist mein Wiki für eine Latex-Vorlage.

**Aussprache**: Der Erfinder sagt, dass alle Aussprachen erlaubt sind außer L-A-Tek.\
Für gewöhnlich wird Latek oder Latech (wie in Ich) verwendet.\
Das Textsatzsystem TeX, auf der LaTeX aufbaut, hat aber als Aussprache Tech (wie ich ach).

❗Wichtiges ist markiert❗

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

# Text formatieren
❗Bestimmte Sonderzeichen müssen escaped oder ersetzt werden❗\
Das geschieht mit einem `\` vor dem Zeichen.\

Beispiel:
* `%` wird zu `\%`
* `_` wird zu `\_`
* `\` wird zu `\textbackslash`

`\textbf{Fett}`\
`\emph{Kursiv}` macht das gleiche wie `\textit{}`\
`\texttt{Monospace}`\
`\enquote{Anführungszeichen}` Es können aber auch ganz normal "" verwendet werden.\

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