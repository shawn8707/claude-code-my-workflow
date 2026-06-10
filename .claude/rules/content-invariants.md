---
paths:
  - "Quarto/**/*.qmd"
  - "Quarto/**/*.scss"
  - "scripts/R/**/*.R"
---

# Content Invariants (INV-1 through INV-12)

Numbered non-negotiable rules for content produced in this repository. Critic agents, reviewers, and audit agents should cite invariants by number (e.g., "violates INV-3") when flagging issues.

## Slide invariants

- **INV-1: Palette sync.** Colors are defined in `Quarto/theme-template.scss`. All slide content must use the CSS classes (`.emoryblue`, `.emorygold`, `.hi`, etc.) rather than hardcoded hex values.
- **INV-2: Notation consistency within .qmd files.** Every math symbol, variable name, and subscript must be used consistently across all slides in a single `.qmd` file.
- **INV-3: Quarto CSS override contract.** Styles that must override Bootstrap defaults go in `include-in-header` as a raw `<style>` tag, never in the SCSS file. SCSS is only for styles that do not need to beat Bootstrap's cascade.
- **INV-4: Image formats.** Use SVG or PNG for images in Quarto slides. Never embed `.pdf` images in `.qmd` slides.
- **INV-5: Single bibliography.** `Bibliography_base.bib` is the canonical bibliography. No per-lecture `.bib` files. All citations must resolve against this one file.

## Slide design invariants

- **INV-6: Use RevealJS fragments for incremental display.** When incremental reveal is needed, use Quarto/RevealJS fragment syntax (`::: fragment`) instead of hard-coding multiple slides. Do not use broken incremental approaches.
- **INV-7: Max 2 colored boxes per slide.** Overusing `keybox`, `methodbox`, or callout environments creates "box fatigue." Two per slide maximum.
- **INV-8: Motivation before formalism.** Every definition must be preceded by a motivating example, intuition, or real-world question. No unmotivated math.

## R script invariants

- **INV-9: `set.seed()` once at top.** Every R script that uses randomness must call `set.seed(N)` exactly once, at the top of the script, before any stochastic code. Never inside loops or functions.
- **INV-10: Relative paths only.** No absolute paths (`/Users/...`, `C:\...`, `~` expansion). All paths relative to the repository root. Use `file.path()` for cross-platform compatibility.
- **INV-11: White backgrounds for figures.** All `ggsave()` calls producing figures for slides must use `bg = "white"`.
- **INV-12: Project theme on all plots.** Every ggplot figure must use the project's custom theme. No default ggplot2 gray backgrounds should appear in any committed figure.
