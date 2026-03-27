# Usage Guide

## Scope

This template is now a BNBU-only template. It is not intended to be a multi-school beamer framework.

## Supported Compilation Paths

### 1. Overleaf

- Use `XeLaTeX`
- Chinese mode:

```tex
\usepackage[bnbu,zh]{collegeBeamer}
```

### 2. Texifier

- Use the built-in `TexpadTeX`
- The same Chinese source should work without changing package options
- Legacy fallback is still supported:

```tex
\usepackage[bnbu,zh,texifier]{collegeBeamer}
```

## Language Behavior

### `zh`

- Intended for Chinese slides with mixed Chinese and English text
- Loads `xeCJK` under `XeLaTeX`
- Uses `CJKutf8` fallback under Texifier `TexpadTeX`

### `en`

- Uses English template strings
- Does not configure Chinese typesetting on its own

## Package Options

### Core

- `bnbu`
- `en`
- `zh`

### Layout and Navigation

- `progressbar`
- `sectionpages`
- `subsectionpages`
- `autoframesubtitle`

Default behavior:

- section divider pages: off
- subsection divider pages: off
- automatic frame subtitle from current section: off

### Optional Dependencies

- `biblatex`
- `physics`
- `siunitx`
- `mathops`

## Runtime Toggle Commands

These commands can be used in the preamble after loading the package.

### Navigation

```tex
\enablesectionpages
\disablesectionpages
\enablesubsectionpages
\disablesubsectionpages
\enableframesubtitle
\disableframesubtitle
```

### Footline

```tex
\setfootinfo{Title}{Dept}{Name}
\enableprogressbar
\disableprogressbar
```

### Q&A Page

```tex
\setqatitle{Q\&A}
\setqatext{感谢聆听，欢迎交流}
\setqaimage{src/wechat.jpg}
\setqaimagewidth{0.24\textwidth}
\clearqaimage
```

Then render the end page with:

```tex
\QApage
```

If no image is configured, `\QApage` produces a text-only end page.

## Bibliography

`\bibliographpage` is opt-in.

You must:

1. Enable the package option:

```tex
\usepackage[bnbu,zh,biblatex]{collegeBeamer}
```

2. Add your bibliography resource:

```tex
\addbibresource{refs.bib}
```

3. Render the bibliography page:

```tex
\bibliographpage
```

If `biblatex` is not enabled, the template raises a clear error instead of silently failing.

## Presenter Notes

The template exposes beamer notes helpers and a simple notes page style.

### Commands

```tex
\shownotes
\shownotesonly
\shownotesonsecondscreen[right]
\shownotesonleft
\shownotesonright
\hidenotes
```

### Writing Notes

Add notes inside a frame with standard beamer syntax:

```tex
\begin{frame}{Notes Example}
    Slide content
    \note{
        First speaking point.
        Second speaking point.
    }
\end{frame}
```

### What the Template Provides

- slide thumbnail on the note page
- frame title
- page number
- note body

### Important Limitation

The template can generate note pages and second-screen layouts in the PDF output, but a true presenter console still depends on the viewer you use.

Practical viewer choices:

- Pympress
- pdfpc

## Asset Layout

BNBU assets live in [src/BNBU](/Users/allenygy/TexSpace/BNBU-beamer/src/BNBU):

- `background.png`
- `color-logo.*`
- `trans-logo.*`
- `sample-image.jpg`

## Example Files

- [pre.tex](/Users/allenygy/TexSpace/BNBU-beamer/pre.tex): English feature demo
- [slides.tex](/Users/allenygy/TexSpace/BNBU-beamer/slides.tex): Local Chinese sharing deck, currently ignored from git

## Known Practical Notes

- Overleaf support is only guaranteed with `XeLaTeX`
- Texifier support is aimed at the built-in `TexpadTeX`
- Texifier Chinese fallback may disable bookmarks for stability
- Some PDF viewers do not fully support second-screen presenter layouts
