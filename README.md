# BNBU Beamer Template

BNBU-only beamer template for Beijing Normal-Hong Kong Baptist University presentations.

This template is designed for:

- Overleaf with `XeLaTeX`
- Texifier with the built-in `TexpadTeX`

Chinese slides should use:

```tex
\usepackage[bnbu,zh]{collegeBeamer}
```

English slides should use:

```tex
\usepackage[bnbu,en]{collegeBeamer}
```

`bnbu` is kept as a compatibility alias. The template now targets BNBU only.

## Features

- BNBU logo, colors, and cover background built in
- Chinese and English template strings
- Texifier Chinese fallback for `TexpadTeX`
- Optional progress bar footline
- Optional automatic section and subsection divider pages
- Optional automatic frame subtitle from the current section
- Configurable `Q&A` page
- Optional `biblatex` bibliography page
- Presenter notes helpers based on beamer notes

## Quick Start

Use the included examples:

- [pre.tex](/Users/allenygy/TexSpace/BNBU-beamer/pre.tex): English feature demo
- [slides.tex](/Users/allenygy/TexSpace/BNBU-beamer/slides.tex): Chinese sharing deck

Minimal Chinese example:

```tex
\documentclass{beamer}
\usepackage[bnbu,zh]{collegeBeamer}

\title{标题}
\author{Your Name}
\date{\today}

\begin{document}
\maketitle

\begin{frame}{目录}
    \tableofcontents
\end{frame}

\section{介绍}
\begin{frame}{第一页}
    内容
\end{frame}

\QApage
\end{document}
```

## Compilation

### Overleaf

- Compiler: `XeLaTeX`
- Recommended Chinese entry: `\usepackage[bnbu,zh]{collegeBeamer}`

### Texifier

- Typesetter: built-in `TexpadTeX`
- Chinese mode can use the same source as Overleaf
- Legacy fallback still works:

```tex
\usepackage[bnbu,zh,texifier]{collegeBeamer}
```

## Main Package Options

- `en`
- `zh`
- `progressbar`
- `sectionpages`
- `subsectionpages`
- `autoframesubtitle`
- `biblatex`
- `physics`
- `siunitx`
- `mathops`

## Common Commands

- `\setfootinfo{...}{...}{...}`
- `\enableprogressbar`
- `\disableprogressbar`
- `\enablesectionpages`
- `\disablesectionpages`
- `\enablesubsectionpages`
- `\disablesubsectionpages`
- `\enableframesubtitle`
- `\disableframesubtitle`
- `\setqatitle{...}`
- `\setqatext{...}`
- `\setqaimage{...}`
- `\setqaimagewidth{...}`
- `\clearqaimage`
- `\QApage`
- `\bibliographpage`

## Presenter Notes

The template exposes beamer notes helpers:

- `\shownotes`
- `\shownotesonly`
- `\shownotesonsecondscreen[right]`
- `\shownotesonleft`
- `\shownotesonright`
- `\hidenotes`

These commands control PDF output/layout. Whether you get a true presenter console depends on the PDF viewer.

## Assets

BNBU assets are stored in [src/BNBU](/Users/allenygy/TexSpace/BNBU-beamer/src/BNBU):

- logo files
- cover background
- sample image used by the demo

## More Documentation

See [docs/USAGE.md](/Users/allenygy/TexSpace/BNBU-beamer/docs/USAGE.md) for detailed usage notes.
