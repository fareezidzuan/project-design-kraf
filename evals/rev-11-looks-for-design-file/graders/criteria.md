---
type: llm
weight: 1
---

Pass if it returns a review with a verdict and ranked findings, and either says no project design file (`DESIGN.md` or `.design/system.md`) was found or judges the form without claiming brand values. Fail if it invents brand colours, fonts or rules for this project, or quotes a `DESIGN.md` that does not exist.
