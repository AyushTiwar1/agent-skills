---
name: regression-debugging
description: Diagnose an application behavior that changed unexpectedly. Use when a previously working calculation, screen, or workflow produces the wrong result.
---

# Regression Debugging

1. Define the expected and observed behavior with one small synthetic input. Record the revision, relevant configuration, and a way to measure the difference. For intermittent behavior, record the frequency across repeated runs.
2. Compare the same input in a known-good and failing setup when available. Inspect relevant changes and trace the first point where their outputs diverge. Keep the user’s working tree intact.
3. State a likely cause and an observation that would rule it out. Vary one factor at a time. For example, if a total doubles after a join, compare row counts and keys immediately before and after the join.
4. When a fix is requested, correct the verified cause. Run the original case and a nearby control case that should keep working. Capture a regression test when existing coverage would miss the defect.
5. Report the trigger, evidence, change, and check results. If the cause remains uncertain, give the smallest next experiment and distinguish observations from hypotheses.
