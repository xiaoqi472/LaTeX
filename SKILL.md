---
name: latex
description: Use this skill whenever the user needs help with LaTeX documents — including fixing compilation errors, setting up Chinese/CJK support, choosing the right compiler (pdfLaTeX vs XeLaTeX vs LuaLaTeX), debugging .log files, writing new .tex documents from scratch, configuring VSCode LaTeX Workshop, working with packages like listings/longtable/booktabs/hyperref, or formatting academic papers, reports, and reference sheets. Trigger this skill when the user mentions .tex files, LaTeX syntax errors, pdflatex, xelatex, \documentclass, Chinese in LaTeX, or asks to create/fix any LaTeX document.
license: Proprietary
---

# LaTeX Document Assistant

Help users write, fix, and compile LaTeX documents effectively. The most common issues involve compiler mismatch (wrong engine for the packages used), missing fonts, and encoding problems — so always diagnose the root cause before suggesting fixes.

## Diagnosing Problems

When something isn't compiling, the `.log` file is the ground truth. Look for:
- Lines starting with `!` — actual errors
- `LaTeX Error:` — package or syntax errors
- `Critical Package ... Error` — wrong compiler for the package
- `Font ... not loadable` — missing font files

**Key diagnostic pattern:**
```
! Critical Package xeCJK Error: The xeCJK package requires XeTeX to function.
```
This means the file uses `xeCJK` but is being compiled with pdfLaTeX. The fix is either to switch the compiler, or switch the CJK package.

Read the log before suggesting any fix — the error message tells you exactly what went wrong.

## Compiler Selection

The choice of compiler is fundamental and drives many other decisions:

| Compiler | Chinese Support | Packages | Font Access |
|----------|----------------|----------|-------------|
| **pdfLaTeX** | `CJKutf8` (needs TFM fonts installed) | `inputenc`, `fontenc` | TeX bitmap/type1 fonts only |
| **XeLaTeX** | `xeCJK` (uses system OTF/TTF directly) | no `inputenc`/`fontenc` | Any system font |
| **LuaLaTeX** | `luatexja` | no `inputenc`/`fontenc` | Any system font |

**For Chinese documents, XeLaTeX + xeCJK is almost always the best choice** — it uses system fonts directly (like Noto CJK), requires no special TeX font installation, and produces high-quality output.

### Forcing XeLaTeX in VSCode LaTeX Workshop

Add this magic comment at the very first line of the `.tex` file:
```latex
% !TEX program = xelatex
```
LaTeX Workshop respects this directive and will use XeLaTeX regardless of its default setting.

## Chinese/CJK Document Setup

### XeLaTeX + xeCJK (recommended)

```latex
% !TEX program = xelatex
\documentclass[a4paper,12pt]{article}
\usepackage{xeCJK}
\setCJKmainfont{Noto Serif CJK SC}   % or: Source Han Serif SC, SimSun, FandolSong
\setCJKsansfont{Noto Sans CJK SC}
\setCJKmonofont{Noto Sans CJK SC}
% Do NOT use \usepackage[utf8]{inputenc} or \usepackage[T1]{fontenc} with XeLaTeX
```

Check available CJK fonts on Linux with:
```bash
fc-list :lang=zh
```

### pdfLaTeX + CJKutf8 (only if XeLaTeX unavailable)

```latex
\documentclass[a4paper,12pt]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{CJKutf8}
% Wrap the entire document body:
\begin{document}
\begin{CJK}{UTF8}{gbsn}   % gbsn = AR PL UMing CN (must be installed)
...content...
\end{CJK}
\end{document}
```

**Warning:** `CJKutf8` requires TeX CJK font TFM files (`gbsn.tfm`, etc.) to be installed. If you see `Font ... not loadable: Metric (TFM) file not found`, the font package is missing — prefer XeLaTeX instead.

## Common Package Incompatibilities

| Problem | Cause | Fix |
|---------|-------|-----|
| `xeCJK requires XeTeX` | Using `xeCJK` with pdfLaTeX | Add `% !TEX program = xelatex` |
| `Unicode character U+XXXX` | Chinese chars with pdfLaTeX, no CJK package | Add `xeCJK` or `CJKutf8` |
| `Font TFM file not found` | `CJKutf8` without font package | Switch to XeLaTeX + `xeCJK` |
| `Environment CJK undefined` | `\begin{CJK}` without `CJKutf8` loaded | Add `\usepackage{CJKutf8}` or remove if using `xeCJK` |
| `inputenc` warning with XeLaTeX | `\usepackage[utf8]{inputenc}` under XeLaTeX | Remove `inputenc` and `fontenc` |

## Writing New LaTeX Documents

Use the **ElegantLaTeX** series for all new documents. Choose the template based on document type:

| Template | Use for |
|----------|---------|
| **ElegantNote** | Notes, logs, study records, technical references |
| **ElegantPaper** | Academic papers, formal reports with abstract/references |

### Setup: Copy .cls to Project Directory

The `.cls` files live in `~/ElegantLaTeX/`. Copy the relevant one to your project before compiling:

```bash
cp ~/ElegantLaTeX/elegantnote.cls /path/to/project/
# or
cp ~/ElegantLaTeX/elegantpaper.cls /path/to/project/
```

### ElegantNote Skeleton (Chinese)

```latex
% !TEX program = xelatex
\documentclass[cn, chinesefont=nofont, color=black, device=normal, 11pt]{elegantnote}

% 中文字体（使用系统 Noto CJK 字体）
\setCJKmainfont[AutoFakeSlant=0.2]{Noto Serif CJK SC}
\setCJKsansfont{Noto Sans CJK SC}
\setCJKmonofont{Noto Sans CJK SC}

\title{文档标题}
\author{作者}
\date{\today}

\begin{document}
\maketitle

\section{第一节}
内容...

\end{document}
```

**Common options:**

| Option | Values | Note |
|--------|--------|------|
| `color` | `black`, `blue`, `green`, `cyan`, `sakura`, `brown` | Default to `black` |
| `device` | `pc`, `pad`, `kindle`, `normal`, `screen` | `normal` for A4 paper (default) |
| `chinesefont` | `nofont`, `ctexfont`, `founder` | Use `nofont` + manual font set |
| `lang` | `cn`, `en` | `cn` for Chinese |

> ElegantNote internally loads `amsmath`, `graphicx`, `booktabs`, `enumitem`, `xcolor`, `hyperref`. Do **not** add these again.

> **Font warning fix:** `Noto Serif CJK SC` has no true italic — always add `AutoFakeSlant=0.2` to `\setCJKmainfont` to suppress the warning.

### ElegantPaper Skeleton (Chinese)

```latex
% !TEX program = xelatex
\documentclass[cn, chinesefont=nofont, color=black]{elegantpaper}

\setCJKmainfont[AutoFakeSlant=0.2]{Noto Serif CJK SC}
\setCJKsansfont{Noto Sans CJK SC}
\setCJKmonofont{Noto Sans CJK SC}

\title{论文标题}
\author{作者}
\date{\today}

\begin{document}
\maketitle

\begin{abstract}
摘要内容...
\end{abstract}

\section{引言}
正文...

\end{document}
```

### Code Listings (ElegantNote/ElegantPaper)

Neither template loads `listings` — add it manually:

```latex
\usepackage{listings}
\definecolor{backcolour}{rgb}{0.95,0.95,0.92}

\lstdefinestyle{mystyle}{
  backgroundcolor=\color{backcolour},
  basicstyle=\ttfamily\small,
  breaklines=true,
  numbers=left,
  numbersep=5pt,
  showstringspaces=false,
  tabsize=4
}
\lstset{style=mystyle}
```

> Avoid Chinese characters directly inside `lstlisting` — place explanations in surrounding paragraphs instead.

### Tables

Both templates load `booktabs`. For multi-page tables, add `longtable` manually:

```latex
\usepackage{longtable}

\begin{longtable}{lp{8cm}}
\toprule
\textbf{命令} & \textbf{说明} \\
\midrule
\endhead
\texttt{example} & 示例说明 \\
\bottomrule
\end{longtable}
```

`longtable` often needs 2–3 compilation passes — "Column widths have changed, rerun LaTeX" warnings are normal.

## VSCode LaTeX Workshop Tips

- **Magic comment** `% !TEX program = xelatex` overrides the default compiler per-file
- **Log viewer**: Errors appear in the "Problems" panel; click to jump to line
- **Auto-clean**: Workshop auto-compiles on save; multiple passes handle cross-references
- **Rerun warnings**: Warnings like "Rerun to get outlines right" are expected on first compile — Workshop handles reruns automatically

## Rerun Warnings (Normal Behavior)

These are **not errors** — they disappear after one more compilation:
- `Package hyperref: Rerun to get /PageLabels entry`
- `Package longtable: Table widths have changed. Rerun LaTeX`
- `Package rerunfilecheck: File ... has changed. Rerun to get outlines right`

LaTeX Workshop typically runs multiple passes automatically to resolve these.
