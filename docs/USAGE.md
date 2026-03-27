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
- Recommended Chinese entry:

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
\presentermode[right]
\audiencemode
\notespdfmode
\notesonlymode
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

For a simple export toggle, keep `\presentermode[right]` commented out in the preamble for the audience version, and uncomment that one line when you want the presenter version.
Place that line after `\usepackage{collegeBeamer}` and before `\begin{document}`.

### What the Template Provides

- frame title
- page number
- language-aware compact note layout tuned for Pympress
- no embedded slide thumbnail by default
- `notes:<framenumber>` page labels on standalone note pages for viewer auto-detection

### Important Limitation

The template can generate note pages and second-screen layouts in the PDF output, but a true presenter console still depends on the viewer you use.

Practical viewer choices:

- Pympress

## Asset Layout

BNBU assets live in [src/BNBU](../src/BNBU):

- `background.png`
- `color-logo.*`
- `trans-logo.*`
- `sample-image.jpg`

The title-page background is scaled to `height=\paperheight` and automatically aligned so its right edge stays flush with the page's right edge by default.

## Example Files

- [pre.tex](../pre.tex): English feature demo
- [pre-zh.tex](../pre-zh.tex): Public Chinese demo deck
- [slides.tex](../slides.tex): Local private working deck, currently ignored from git

## Known Practical Notes

- Overleaf support is only guaranteed with `XeLaTeX`
- Texifier support is aimed at the built-in `TexpadTeX`
- Texifier Chinese fallback may disable bookmarks for stability
- Some PDF viewers do not fully support second-screen presenter layouts
