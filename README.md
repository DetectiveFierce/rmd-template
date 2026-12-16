# R Markdown PDF Template

This repository is a small R Markdown template for polished PDF notes, homework, and handouts. It keeps the writing file in `Rmd Files/template.Rmd`, shared LaTeX setup in `lib/`, and editor/render helpers in `knit/`.

## Quick Start

1. Clone the repository.
2. Open `template.Rproj` in RStudio, or open the folder in Zed/VS Code.
3. Edit `Rmd Files/template.Rmd`.
4. Set the document title and author in the YAML header:

```yaml
title: "Your Title"
author: "Your Name"
```

The template hides pandoc's default title block and passes these values to `\mytitle` and `\myauthor`, which the page header and the opening `\UNsection{\mytitle}` use. A list of authors is joined with commas.

5. Knit the document.

The default output file is `output.pdf` in the project root. That file is ignored by Git so rendered PDFs do not get committed by accident.

## Requirements

You need a working R installation with `rmarkdown` and a LaTeX distribution that can render PDF output with `pdflatex`.

The sample template loads these R packages:

```r
library(ggplot2)
library(dplyr)
library(gridExtra)
library(snazzieR)
```

Install them with:

```r
install.packages(c("rmarkdown", "ggplot2", "dplyr", "gridExtra", "snazzieR"))
```

## Rendering

From RStudio, click Knit while `Rmd Files/template.Rmd` is open. The YAML header uses this custom knit function:

```yaml
knit: (function(input, encoding) {source("../knit/knit.R"); knit(input)})
```

From a terminal, run:

```sh
Rscript -e 'source("knit/knit.R"); knit("Rmd Files/template.Rmd")'
```

Zed users can run the `Knit Current Rmd` task. VS Code users can run the `Knit` task.

## What's Included

`Rmd Files/template.Rmd` is the main starter document. It includes a YAML header wired to the shared LaTeX header, a setup chunk, package imports, and examples of the custom proof-line environment.

`lib/in_header.tex` is the PDF header entry point. It loads the package list, custom commands, and document configuration.

`lib/packages.tex` contains LaTeX package imports for math, graphics, TikZ, layout, tables, boxes, colors, captions, and hyperlinks.

`lib/commands.tex` contains custom authoring tools:

- `\mytitle` and `\myauthor` metadata commands, filled from the YAML `title` and `author` fields.
- `\UNsection`, `\UNsubsection`, and `\multiheading` heading helpers.
- `\highlight{...}` for green emphasized text.
- `\mathbox{color}{...}` for boxed display math.
- `proofline` for nested proof/explanation blocks with a vertical rule.
- TikZ helpers, custom bullets, circled enumerate labels, and table column types.

`lib/config.tex` contains document-wide styling:

- Page geometry and header/footer rules.
- The shared color palette.
- Display math spacing.
- Table spacing.
- Section formatting.
- Hate of Nature syntax highlighting for R code chunks.

Code chunks use a light adaptation of the Hate of Nature R scheme on the warm cream background (`#FCF9EC`): lime identifiers, copper functions, gold strings, violet numbers and constants, and magenta keywords.

| Syntax role | Example | Color |
|---|---|---|
| Identifiers, operators, named arguments | `out`, `<-`, `\|>`, `weights =` | Lime `#6D9F18` |
| Function calls and definitions | `mutate()`, `fit <- function` | Copper `#C47732` |
| Keywords | `if`, `for`, `function`, `return`, `stop` | Magenta `#DF1964` |
| Strings | `"a"` | Gold `#A38B13` |
| Numbers and constants | `2.5`, `10L`, `TRUE`, `NULL`, `NA` | Violet `#9363CC`, bold |
| Comments | `# note` | Olive `#7D8D58` |
| TODO/FIXME | `TODO` | Magenta, bold |
| Brackets | `( [ {` | Rainbow by nesting depth: rose `#D75A80`, teal `#13898A`, cobalt `#3B6CD3`, slate `#5B7186` |

The bracket colors sit outside the token palette, so a bracket never reads as a keyword, string, number or function.

Pandoc's R tokenizer decides the token categories, and `lib/config.tex` refines them in three ways:

- **Brackets:** pandoc leaves them inside plain code tokens; they get a rainbow color by nesting depth, which carries across lines and resets at each chunk.
- **Function definitions:** a name followed by `<- function`, `<<- function` or `= function` gets the function color.
- **Function calls:** `stop` and `return` use the keyword color.

`codegreen` is kept as an alias for `codeforeground`.

Preview rendered with the shared LaTeX configuration:

![Hate of Nature Light R syntax highlighting](docs/hate-of-nature-light.png)

`knit/knit.R` renders any Rmd in `Rmd Files/` to `output.pdf` in the project root.

`knit/knit-task.sh` is a Zed task wrapper. It only runs for `.Rmd` files inside `Rmd Files/`, prevents overlapping renders, and opens a small failure report if knitting fails.

`.zed/` and `.vscode/` include editor task/settings files for knitting the current Rmd.

## Typical Customization

For a new document, edit `Rmd Files/template.Rmd` directly or copy it to another `.Rmd` file inside `Rmd Files/`.

Update the title and author in the YAML header, then write using normal Markdown, LaTeX math, and the custom commands from `lib/commands.tex`.

If you need to change visual styling across every document, edit the files in `lib/` instead of repeating LaTeX in individual Rmd files.
