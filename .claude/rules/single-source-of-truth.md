---
paths:
  - "Figures/**/*"
  - "Quarto/**/*.qmd"
  - "Quarto/**/*.scss"
---

# Single Source of Truth: Enforcement Protocol

**The Quarto `.qmd` file is the authoritative source for ALL content.** No Beamer track exists in this project.

## The SSOT Chain

```
Quarto .qmd (SOURCE OF TRUTH)
  ├── theme-template.scss (styling)
  ├── Bibliography_base.bib (shared)
  ├── Figures/ (images and diagrams)
  └── raw/ (source material, not edited)

NEVER edit derived artifacts independently.
ALWAYS propagate changes from source → derived.
```

---

## Content Fidelity Checklist

```
[ ] Slide count matches planned outline
[ ] Math check: every equation appears with correct notation
[ ] Citation check: every reference has a @key in the .qmd
[ ] Figure check: every image path resolves correctly
[ ] No added content: slides do not invent content not in the plan
[ ] No dropped content: every planned topic appears
```
