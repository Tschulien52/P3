# KIT Physics Laboratory LaTeX Template P3/P4

This LaTeX template is intended for the Advanced Physics Laboratory P3 (P3-T1) and the Master's Laboratory P4 (P3-T2) at the KIT Department of Physics. Using Overleaf is recommended.

For questions or problems, contact soeren@fachschaft.physik.kit.edu.

## Importing the template

1. Set up your working environment. You can use a local LaTeX compiler, but Overleaf is recommended.
   1. Click **Log In**.
   2. Scroll down and click **Log in through your institution**.
   3. Enter your KIT address in the format `uXXXX@student.kit.edu`.
   4. Sign in with your KIT account, as you would for services such as ILIAS.
2. Download the project as a ZIP file using the green **Code** button and then **Download ZIP**.
3. In **Overleaf**, click **New project**, choose **Upload project**, and upload the downloaded ZIP file.

## Usage

1. Do not write report content in `main.tex`. Use it only to add required packages or import additional chapters/tasks.
2. Fill in your information in `chapters/Deckblatt.tex`.
3. Write your experiment preparation in `chapters/Vorbereitung.tex`. The preparation chapter is intentionally unnumbered in the table of contents to comply with the department's report requirements.
4. According to the department's guidelines, the first chapter should explain the theoretical background of the experiment. This often overlaps with the experiment preparation; in that case, the separate preparation chapter can be removed.
5. The second chapter contains the experimental setup, the third the procedure, and the fourth the evaluation including uncertainty analysis.
6. Put appendices such as graphics or the measurement record in the `include` directory. It can be useful to create a separate subdirectory for each chapter to keep files organized.
7. Replace `Aufgabenblatt.pdf` and `Messprotokoll.pdf` with the appropriate assignment sheet and your scanned, signed measurement record.

## Useful LaTeX snippets

The following examples cover common tasks and may be especially useful if you are new to LaTeX.

### Inserting images/graphics

```latex
\begin{figure}[h] % h = here; t = top; b = bottom; ! overrides LaTeX's internal float-placement parameters
\centering % Center the graphic horizontally on the page
    \includegraphics{include/Foto.png} % Load Foto.png from the include directory
    \caption{} % Figure caption
    \label{} % Label for references using \ref{}
\end{figure}
```

Supported file formats: `*.png`, `*.jpg`, `*.jpeg`, `*.pdf`

### Inserting tables

```latex
\begin{table}[!htb] % h = here; t = top; b = bottom; ! overrides LaTeX's internal float-placement parameters
    \centering % Center the table on the page
    \caption{} % Tables have captions
    \label{} % Label for references using \ref{}
    \bigskip % Prevent the caption from sitting too close to the table
     \begin{tabular}{ccc} % Table with three centered columns
    \toprule
    Text & Text & Text\\ % Column headings
    \midrule
    Text & Text & Text\\ % Table content
    \hline
    Text & Text & Text\\ % Table content
    \hline
    Text & Text & Text\\ % Table content
    \bottomrule
    \end{tabular}
\end{table}
```

If your data already exists in a `*.csv` file, you can read and display it using a snippet such as this:

```latex
\begin{table}[]
    \centering
    \caption{} % Table caption
    \label{} % Label for references
    \bigskip % Keep the caption from touching the table
    \pgfplotstabletypeset[
        columns={Nr,Length(um),Depth(nm)}, % Columns to import from the CSV file
        % The following parameters configure each column:
        % column name={displayed column name}
        % precision=number of digits to display
        % fixed zerofill -> pad with zeros if required by precision
        % fixed -> round numbers to the selected precision
        % column type = {r} -> alignment (r: right, l: left, c: center)
        display columns/0/.style={column name={No.}, precision=0, fixed zerofill, column type = {r}},
        display columns/1/.style={column name={Length $l$ ($\si{\micro\meter}$)}, precision=1, fixed, fixed zerofill, column type = {r}},
        display columns/2/.style={column name={Depth $t$ ($\si{nm}$)}, precision=0, fixed zerofill, column type = {r}},
        ]{Daten.csv} % Read the data from Daten.csv
\end{table}
```

### References within the document

To reference an object, add a `\label{ExampleName}` at the location you want to reference and use `\ref{ExampleName}` elsewhere. Each label name may only be defined once, otherwise LaTeX cannot identify the reference unambiguously.

```latex
This is example text referring to the example image in Figure \ref{ExampleName}.
```

### Equations

```latex
\begin{equation} % The equation environment is used for single-line equations
  a^2 + b^2 = c^2
  \label{} % Label for references using \ref{}
\end{equation}
```

The `align` environment is used for multi-line equations. Equations are aligned at the equals sign using `&=`.

```latex
\begin{align}
  a^2 + b^2 &= c^2\\
  c^2 &= a^2 + b^2
  \label{} % Label for references using \ref{}
\end{align}
```

A detailed overview of mathematical symbols can be found in standard LaTeX symbol references, for example the Wikipedia list of mathematical symbols.

### Reporting numerical values

Either:

```latex
\begin{equation}
  \mathrm{Name} = \SI{Value}{Unit}
\end{equation}
```

or:

```latex
\begin{equation}
  \mathrm{Name} = Value\,\mathrm{Unit}
\end{equation}
```

#### Reporting uncertainty-analysis results

Report uncertainty-analysis results using the following structure:

> Result = measured value +/- statistical uncertainty +/- systematic uncertainty

```latex
\begin{equation}
  \mathrm{Name} = Value \pm Value \mathrm{(\delta_{stat})} \pm Value \mathrm{(\delta_{sys})}\mathrm{Unit}
\end{equation}
```

### Footnotes

A footnote marker appears in the text and the footnote content appears at the bottom of the page.

```latex
\footnote{Source}
```

### Lists

#### Unnumbered lists

```latex
\begin{itemize}
\item List item 1
\item List item 2
\end{itemize}
```

#### Numbered lists

```latex
\begin{enumerate}
    \item One item
    \item Another item
\end{enumerate}
```
