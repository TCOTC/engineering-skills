---
name: performance-research
description: 设计性能实验、核查基准测试和加速结论，或围绕单项指标持续优化。
license: MIT
---

# Explain the Number

- Write the decision before you run. Name the result that would change it, and the noise floor. Stop when the run-to-run spread is larger than the effect.
- Ask "why not double?" Name the resource or code path that bounds the result, from a profile or counters taken during a run. A guess from reading the code is not a limiter.
- List what else the number could be measuring (errors, skipped or cached work, code that never ran, an untuned side, noise, a piece too small to matter) and rule out each one with evidence.
- Keep the run count, the spread, and the limiter with the number.

Before reporting or acting on a performance measurement, use the [benchmark checklist](references/benchmark-checklist.md). For an eval result, ask whether every run did the task, whether the gap holds across trials and models, and whether the scenario matters.

For sustained improvement of a single measured target, use the [hillclimb workflow](references/hillclimb.md). Use the checklist alone for a one-off comparison.
