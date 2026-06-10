# CLAUDE.MD -- Academic Project Development with Claude Code

> Legacy reference only. This file belongs to the imported Claude Code template in `my-project/` and is not the active configuration for `AI 时代的学习与研究方式重构`. Use the repository root `AGENTS.md`, `.opencode/`, and `synthesis/00-project-memory.md` for current OpenCode work.

**Project:** AI 时代的学习与研究方式重构
**Institution:** [YOUR INSTITUTION]
**Branch:** main

---

## Core Principles

- **Plan first** -- enter plan mode before non-trivial tasks; save plans to `quality_reports/plans/`
- **Verify after** -- render and confirm output at the end of every task
- **Single source of truth** -- Quarto `.qmd` is authoritative; no Beamer track
- **Quality gates** -- nothing ships below 80/100
- **[LEARN] tags** -- when corrected, save `[LEARN:category] wrong → right` to [MEMORY.md](MEMORY.md)

Cross-session context lives in [MEMORY.md](MEMORY.md); past plans, specs, and session logs are in [quality_reports/](quality_reports/).

---

## Folder Structure

```
my-project/
├── CLAUDE.MD                    # This file
├── .claude/                     # Rules, skills, agents, hooks
├── Bibliography_base.bib        # Centralized bibliography
├── Figures/                     # Figures and images
├── Quarto/                      # RevealJS .qmd files + theme
├── raw/                         # Source material (lecture plans, clippings, articles)
├── docs/                        # GitHub Pages (auto-generated)
├── scripts/                     # Utility scripts + R code
├── quality_reports/             # Plans, session logs, merge reports, decision records
├── explorations/                # Research sandbox (see rules)
├── templates/                   # Session log, quality report templates
└── master_supporting_docs/      # Papers and existing slides
```

---

## Commands

```bash
# Preview Quarto slides (live reload)
quarto preview Quarto/AI_Era_Learning.qmd

# Render Quarto slides to HTML
quarto render Quarto/AI_Era_Learning.qmd --to revealjs

# Deploy Quarto to GitHub Pages
./scripts/sync_to_docs.sh AI_Era_Learning

# Quality score
python scripts/quality_score.py Quarto/AI_Era_Learning.qmd
```

**Palette contract:** Colors defined in `Quarto/theme-template.scss` as `$primary-blue`, `$primary-gold`, `$highlight-yellow`.

---

## Quality Thresholds (advisory)

| Score | Checkpoint | Meaning |
|-------|------|---------|
| 80 | Commit | Good enough to save |
| 90 | PR | Ready for deployment |
| 95 | Excellence | Aspirational |

Enforced by `/commit` (halts + asks for override); not enforced by a git pre-commit hook.

---

## Skills Quick Reference

| Command | What It Does |
|---------|-------------|
| `/deploy [file]` | Render Quarto + sync to docs/ |
| `/proofread [file]` | Grammar/typo/overflow review |
| `/visual-audit [file]` | Slide layout audit |
| `/pedagogy-review [file]` | Narrative, notation, pacing review |
| `/slide-excellence [file]` | Combined multi-agent review |
| `/validate-bib` | Cross-reference citations |
| `/devils-advocate` | Challenge slide design |
| `/commit [msg]` | Stage, commit, PR, merge |
| `/lit-review [topic]` | Literature search + synthesis |
| `/research-ideation [topic]` | Research questions + strategies |
| `/interview-me [topic]` | Interactive research interview |
| `/review-paper [file]` | Manuscript review (single-pass / `--adversarial` / `--peer <journal>` simulated pipeline) |
| `/respond-to-referees [report] [manuscript]` | R&R cross-reference + response draft |
| `/data-analysis [dataset]` | End-to-end R analysis |
| `/audit-reproducibility [paper]` | Enforce replication tolerance thresholds on paper ↔ code |
| `/learn [skill-name]` | Extract discovery into persistent skill |
| `/context-status` | Show session health + context usage |
| `/deep-audit` | Repository-wide consistency audit |
| `/permission-check` | Diagnose permission layers when prompts fire unexpectedly |
| `/seven-pass-review` | Seven-pass adversarial manuscript review (parallel forked subagents) |
| `/verify-claims [file]` | Chain-of-Verification fact-check (forked verifier, fresh context) |
| `/checkpoint [topic]` | Save a structured state snapshot (active plan, decisions, file pointers, next actions) before stopping or handing off |
| `/preregister [--style osf|aspredicted|aea-rct]` | Draft a preregistration document (OSF / AsPredicted / AEA RCT Registry) from a research spec |

---

## Quarto CSS Classes

| Class | Effect | Use Case |
| --- | --- | --- |
| `.keybox` | Gold background box with left border | Key points |
| `.highlightbox` | Yellow highlight box | Emphasis, alerts |
| `.methodbox` | Blue background box | Methodology descriptions |
| `.assumptionbox` | Gold border box | Assumptions |
| `.resultbox` | Gold border + shadow box | Results |
| `.quotebox` | Gold italic box with quote mark | Quotations |
| `.eqbox` | Blue-tinted equation box | Equations |
| `.smaller` | 85% font | Dense content |
| `.smallest` | 80% font | Very dense content |
| `.bigger` | 115% font | Emphasis |
| `.positive` | Green bold | Good/observed/identified |
| `.negative` | Red bold | Bad/problematic/bias |
| `.hi` | Blue bold highlight | Primary highlight |
| `.hi-gold` | Gold bold highlight | Secondary highlight |
| `.hi-yellow` | Yellow bold highlight | Alert highlight |
| `.hi-red` | Red bold highlight | Warning |
| `.footnote` | Small gray, bottom-aligned | Footnotes |
| `.col-left` / `.col-right` | Two-column layout | Side-by-side content |

---

## Current Project State

| Presentation | Quarto | Key Content |
| --- | --- | --- |
| AI Era Learning | `Quarto/AI_Era_Learning.qmd` | 27 slides, 60-min talk on AI-era research methods |
