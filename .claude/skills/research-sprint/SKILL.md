---
name: research-sprint
description: Runs the full research team end to end on a niche or open question - trends and fashion in parallel, then products, then competitors - and writes one brief with recommendations. Use when the user says "research sprint", "run the team", or wants a full picture of a niche.
---

# Research sprint

Run the researcher agents as a pipeline. The user may give a niche ("women's accessories", "winter streetwear") or nothing (then explore broadly).

## Steps

1. **Discover (parallel):** launch `trend-scout` and `fashion-researcher` at the same time, each with the niche and today's date.
2. **Products:** give their report paths to `product-researcher` and ask for a ranked shortlist.
3. **Competition:** for the top 3 products, launch `competitor-researcher` (one run per product, in parallel).
4. **Brief:** read all reports and write `docs/briefs/YYYY-MM-DD-<niche>.md`:
   - **Bottom line** (3 lines max): what to test first and why
   - Top 3 products: price, cost, margin, score, biggest risk
   - What we'd need to do next (store, supplier samples, ads)
   - Links to every report used
5. **Backlog:** add the concrete next steps to the bottom of `TODO.md`.
6. Reply with the bottom line and the brief's path.

## Rules

- Don't spend money, sign up for anything or contact suppliers. List those as next steps for the user.
- If the research says the niche is weak, the brief says so plainly.
