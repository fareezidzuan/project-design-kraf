# `posters/verifier.md` template

The checklist the agent runs on every poster before the user sees it. Each line has a **how to check** the agent can actually do. Start from the defaults, add the style's own lines, and add a line for each saved feedback rule (note its number).

Answer each line Pass, Fail or **Not verified**. Never mark a line Pass without having opened the image.

## Must pass (fix before showing)

| # | Check | How to check |
|---|---|---|
| M1 | Every word matches the supplied copy exactly: spelling, diacritics, numbers, dates, URLs | Read each word on the poster against the copy; list any difference |
| M2 | No invented facts: nothing on the poster that the user didn't provide | Compare every line of text, logo and badge with the brief |
| M3 | Right format: size or ratio and orientation | Read the file's pixel size |
| M4 | Logo present, correct, not distorted, placed per the style | Compare with the logo file and the style's placement rule |
| M5 | Colours come from the palette; accent only where allowed | Sample the main areas; compare with hex values |
| M6 | Headline and key details readable at the size the poster will be seen (a phone screen, or arm's length for print) | View it at that size; check contrast between text and background |
| M7 | Nothing important is cut off or inside the margin or the platform's UI zone | Compare with the safe margin in the style |
| M8 | No artefacts: broken letters, extra fingers or faces, stray marks, watermarks, fake logos | Look at the image at full size, in quarters |

## Should pass (taste; fix when cheap)

| # | Check | How to check |
|---|---|---|
| S1 | Hierarchy matches the style: first, second, third read | Squint: what do you see first? |
| S2 | Text density within the limit | Count words |
| S3 | Imagery treatment matches the style; none of the style's "never" items | Compare with the Imagery section |
| S4 | Spacing is even; alignment follows the style | Check edges and gaps |
| S5 | Doesn't copy any reference poster too closely | Compare side by side; the layout and subject should differ |

## Style-specific lines
Add from `poster-style.md`: palette, fonts, signature element, logo clear space, language order.

## From feedback rules
Add one line per active rule: `R03: <the rule's check>`.

## Result format
| Poster | Result | Failed | Retried | Not verified |
|---|---|---|---|---|
| 01 | Pass | none | 0 | print colour |
| 02 | Fail | M1 (headline typo) | 2 | none |
