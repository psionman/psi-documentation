# LaTeX #

## Installation ##

```bash
pacman -S texlive-most
```

## vs code ##

Add extensions *LaTeX* and *LaTeX Workshop*

Use *run* icon (green arrow) to generate output and *display* icon (page with magnifying glass) to  view output


## Basic Document ##

See [Overleaf Learn LaTeX in 30 minutes](https://www.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes#What_is_LaTeX.3F) or [LaTeX-Tutorial.com](https://latex-tutorial.com/quick-start/)

```LaTeX
\documentclass{article}

\title{My first document}
\date{2013-09-01}
\author{John Doe}

\begin{document}
  \pagenumbering{gobble}
  \maketitle
  \newpage
  \pagenumbering{arabic}

  Hello World!
\end{document}
```

NB *gobble* implies no page numbering

## Main Decorations

```latex
Some of the \textbf{greatest}
discoveries in \underline{science}
were made by \textbf{\textit{accident}}.
```

## Main Structural Elements ##

```latex
%
\section{Text goes here} % On top of document hierarchy; automatically numbered
\subsection{}
\subsubsection{}
\paragraph{} % Paragraphs have no numbering
\subparagraph{}
\author{Claudio Vellage} % The authors name
\title{A quick start to \LaTeX{}} % The title of the document
\date{\today{}} % Sets date you can remove \today{} and type a date manually
\maketitle{} % Generates title
\tableofcontents{} % Generates table of contents from sections and subsections
\\ % Linebreak
\newpage{} % Pagebreak
```

## Images ##

```latex
\begin{figure}
\includegraphics[width=\textwidth]{picture.png}
\caption{This figure shows the logo of my website.}
\end{figure}
```

## Code Listing ##

See [Overleaf page](https://www.overleaf.com/learn/latex/Code_listing)

```latex
\usepackage{listings}
...
\begin{lstlisting}[language=Python},caption=Adding pictures in \LaTeX{}.,breaklines=true,frame=single]
...
\end{lstlisting}
```

## Citations ##

See [Bibliography management in LaTeX](https://www.overleaf.com/learn/latex/Bibliography_management_in_LaTeX)
