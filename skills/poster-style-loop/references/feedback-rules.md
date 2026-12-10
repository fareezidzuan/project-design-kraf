# Feedback by poster number, and feedback rules

Used by `poster-style-loop` steps 6 and 7. Every correction can become a numbered rule that is read before every later batch, so the same mistake doesn't come back.

## How the user gives feedback
One line per problem, with the poster number and what is wrong:
- "Poster 3: text too small, logo gets lost."
- "Poster 1: too much empty space at the bottom."
- "All: no gradients."

If a note is vague ("make it better"), ask which poster and what feels wrong; don't guess.

## What the agent does with each note
1. Change only the posters named. If a fix would affect others, say so and ask first.
2. Save the new image as a version (`poster-03-v2.png`); never overwrite.
3. Reply with a table: Poster · Note · What changed. Say if a note couldn't be fixed and why.
4. For each correction ask: **"Save as a rule?"** (yes, no, reword).

## Rule format (`posters/feedback-rules.md`)
```md
# Poster feedback rules: <project>
Read before every batch. Newest last. Numbers are never reused.

## R03: Small print stays readable
From: batch-01 poster 3 ("tulisan kecil, logo tenggelam")
Rule: no text under 28 px on a 1080 px wide poster; the logo is at least 160 px wide.
Check: measure the smallest text and the logo on each poster.
Status: Active
Added: <date>
```

Keep rules short, testable and numbered, each with a `Check` the agent can really run. A rule that can't be checked is a wish; reword it with the user. Copy each saved rule into `verifier.md` as a line (`R03: …`).

## Maintaining the rules
- **Retire only after the user says yes.** Mark `Status: Retired` with a reason and date; don't delete.
- **Contradictions:** show both rules and ask which wins; keep one and retire the other.
- **Style drift:** three or more rules about one topic: offer to fold them into `poster-style.md` and mark them `Retired (merged into poster-style.md vNN)`.
- **Brand-level rules** (colour, font, logo): offer to record them in `DESIGN.md` too.
- **Before each batch:** list the active rules and how each new poster meets them.
