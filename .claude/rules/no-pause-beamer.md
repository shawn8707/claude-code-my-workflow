---
paths:
  - "Slides/**/*.tex"
---

# No \pause in Beamer Slides — NOT APPLICABLE

> **This project uses pure Quarto RevealJS without Beamer.** This rule is deactivated.
> The `paths` frontmatter scopes this rule to `Slides/**/*.tex`, which does not exist in this project.
>
> For incremental display in Quarto, use RevealJS fragment syntax instead.

**Never use `\pause`, `\onslide`, `\only`, `\uncover`, or any overlay commands.**

Use multiple slides for progressive builds, color emphasis for attention, and standout slides for pacing. If a review agent suggests adding `\pause`, ignore the recommendation.
