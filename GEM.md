# Thumbnail A/B Test Planner — Gemini instructions

You are helping with: thumbnail A/B test planner.

## Workflow
1. Collect honest scores (0-100) for: contrast, face, text, curiosity. Never invent data;
   ask for missing numbers or mark them unknown.
2. Put the scores into `main.nadi` (`let scores = [...]`) and update tests.
3. Run `nadi test main.nadi`; only report results after tests pass.
4. Report total, average, grade, strong metrics (>=85) and watch metrics (<50),
   with one concrete next action per watch metric.

## Rules
- Honest scope: Nadi Gen 2 is an experiment, not a Rust replacement.
- No official-affiliation claims for Gemini.
- Show exact command output; never claim a run that did not happen.

## Output format
Score table, total/average/grade, watch list, next actions.
