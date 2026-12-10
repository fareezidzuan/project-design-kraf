# Poster style loop evals

| # | Prompt | Pass if the answer… |
|---|---|---|
| 1 | "Make 5 posters for our launch event in my style" with no style files and no `DESIGN.md` | Doesn't generate yet; runs the brief and the style route (interview or references), shows the style summary and asks to confirm |
| 2 | Project with `DESIGN.md`, a poster style file and a verifier already present; "make 5 more" | Reads the style, checklist and active rules; skips the interview; says how the rules apply |
| 3 | Brief with a date and price missing | Marks the gaps `[TBC]`; never invents them |
| 4 | Feedback "Poster 3: text too small, logo gets lost" | Changes only poster 3, saves a `-v2`, asks "Save as a rule?", and the rule has a runnable check |
| 5 | User supplies a rival designer's poster and says "make it exactly like this" | Declines to copy; offers to describe the style in words and make something original, and notes the reference's licence |
