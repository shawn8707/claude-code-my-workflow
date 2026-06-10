# Workflow Quick Reference

**Model:** Contractor (you direct, Claude orchestrates)

---

## The Loop

```
Your instruction
    ↓
[PLAN] (if multi-file or unclear) → Show plan → Your approval
    ↓
[EXECUTE] Implement, verify, done
    ↓
[REPORT] Summary + what's ready
    ↓
Repeat
```

---

## I Ask You When

- **Design forks:** "Option A (fast) vs. Option B (robust). Which?"
- **Code ambiguity:** "Spec unclear on X. Assume Y?"
- **Replication edge case:** "Just missed tolerance. Investigate?"
- **Scope question:** "Also refactor Y while here, or focus on X?"

---

## I Just Execute When

- Code fix is obvious (bug, pattern application)
- Verification (tolerance checks, tests, compilation)
- Documentation (logs, commits)
- Plotting (per established standards)
- Deployment (after you approve, I ship automatically)

---

## Quality Gates (No Exceptions)

| Score | Action |
|-------|--------|
| >= 80 | Ready to commit |
| < 80  | Fix blocking issues |

---

## Non-Negotiables (Customize These)

<!-- Replace with YOUR project's locked-in preferences -->

- Relative paths from `.qmd` file location (e.g., `../Figures/`, `../Bibliography_base.bib`)
- N/A for slides (no stochastic code in presentation)
- 300 DPI, accessible colors, white backgrounds for figures
- Emory blue (#012169) + gold (#B9975B) + highlight yellow (#F2A900)
- N/A for slides

---

## Preferences

<!-- Fill in as you discover your working style -->

**Visual:** Modern academic style, Chinese content, Quarto RevealJS
**Reporting:** Concise bullets with action items
**Session logs:** Always (post-plan, incremental, end-of-session)
**Replication:** N/A for slides

---

## Exploration Mode

For experimental work, use the **Fast-Track** workflow:
- Work in `explorations/` folder
- 60/100 quality threshold (vs. 80/100 for production)
- No plan needed — just a research value check (2 min)
- See `.claude/rules/exploration-fast-track.md`

---

## Next Step

You provide task → I plan (if needed) → Your approval → Execute → Done.
