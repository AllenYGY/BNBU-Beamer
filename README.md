# BNBU Beamer Template

BNBU-only beamer template for Beijing Normal-Hong Kong Baptist University presentations.

This template is designed for:

- Overleaf with `XeLaTeX`
- Texifier with the built-in `TexpadTeX`

Chinese slides on Overleaf should use:

```tex
\usepackage[bnbu,zh]{collegeBeamer}
```

Chinese slides on Texifier should use:

```tex
\usepackage[bnbu,zh,texifier]{collegeBeamer}
```

English slides should use:

```tex
\usepackage[bnbu,en]{collegeBeamer}
```

`bnbu` is kept as a compatibility alias. The template now targets BNBU only.

## Features

- BNBU logo, colors, and cover background built in
- Cover background on the title page auto-aligned to the right page edge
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

- [pre.tex](pre.tex): English feature demo
- [pre-zh.tex](pre-zh.tex): Public Chinese demo deck

Minimal Chinese example:

```tex
\documentclass{beamer}
\usepackage[bnbu,zh]{collegeBeamer}
% \presentermode[right] % uncomment for presenter export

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
- Recommended Chinese entry:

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
- `\presentermode[right]`
- `\audiencemode`
- `\notespdfmode`
- `\notesonlymode`

These commands control PDF output/layout. Whether you get a true presenter console depends on the PDF viewer.
The default note-page layout is tuned for Pympress: Chinese notes use a compact readable layout, English notes use a denser layout, and the embedded slide thumbnail is omitted because the presenter view already shows the slide separately.
Standalone note pages are labeled as `notes:<framenumber>` so tools such as Pympress can auto-detect them more reliably.

For version switching, keep `\presentermode[right]` commented out when exporting the audience PDF, and uncomment that single line when exporting the presenter PDF.
Place the toggle after `\usepackage{collegeBeamer}` and before `\begin{document}`.

## Assets

BNBU assets are stored in [src/BNBU](src/BNBU):

- logo files
- cover background
- sample image used by the demo

## More Documentation

See [docs/USAGE.md](docs/USAGE.md) for detailed usage notes.
