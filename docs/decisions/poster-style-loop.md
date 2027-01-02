# Poster style loop: decisions

This skill is original to project-design-kraf. The loop (style guide and checklist, generate, verifier, feedback saved as rules, next batch) comes from a public Threads post by Mohamad Hamiddi ([@hamiddi_](https://www.threads.com/@hamiddi_/post/DgovOUdAoIA)); only the idea is used. Brand values stay in `DESIGN.md`, written by `brand-style-profile` in project-workflow-skills.

| # | Topic | Our rule | Why |
|---|---|---|---|
| 1 | Brand values | **Read `DESIGN.md`; never copy it into the poster style file.** No brand yet: hand off to `brand-style-profile` or `design-direction`. | One source of truth; two copies drift. |
| 2 | Image tool | **Swappable.** Codex CLI image generation is the documented example, not a requirement. | Tools, plans and limits change; the files and checks stay the same. |
| 3 | Text on posters | **Every word is checked against the supplied copy. Small, long, multi-script or numeric text is added in a design tool, not generated.** | Image models can misspell or distort text. |
| 4 | Facts and proof | **The user supplies every fact; gaps stay `[TBC]`.** Generated QR codes are decoration until scanned. | Same rule as invented testimonials in `ui-review`. |
| 5 | Verifier | **The agent looks at each image and answers Pass, Fail or Not verified.** Two retries per poster, then show it with the failed check. | A checker that never says "can't tell" hides problems; endless retries burn image quota. |
| 6 | Feedback | **Per poster number, saved as numbered rules with a runnable check, after the user says yes.** Retire, never delete. | Vague rules don't change the next batch. |
| 7 | Reference posters | **Exactly three, used to describe a style in words; never reproduced, never an artist's name in a prompt.** | Teaches a look without copying someone's work. |
| 8 | Cost | **State how many images before a batch; ask above about ten.** | Image generation can use plan limits faster than chat (see below). |
| 9 | Publishing | **The agent never posts or uploads.** | Same as every other skill here: outward actions are the user's. |
| 10 | Who checks the batch | **A separate reviewer where the app has subagents. It writes down every word on a poster before it reads the copy. Otherwise this chat follows the same brief.** | The chat that wrote the prompts knows what each poster should say. In our own tests we measured no gain: both ways found every planted mistake, in 3 of 3 batches each. On Sonnet the separate check took 88 and 100 seconds against 35 and 63, cost about 1.5 times as much, and left the main chat only slightly shorter. |

## Facts checked (10 Dec 2026)

| Claim in the skill | Source |
|---|---|
| Codex built-in image generation uses `gpt-image-2`, needs no API key, and `$imagegen` invokes it explicitly | [Codex image generation](https://developers.openai.com/codex/image-generation); [imagegen SKILL.md](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/imagegen/SKILL.md) |
| Image generation counts toward Codex usage limits, 3 to 5 times faster than similar turns, draws from credits afterwards, and isn't available on the Free plan | [Codex pricing](https://developers.openai.com/codex/pricing) |
| `codex login` signs in through the browser; the built-in tool saves under `$CODEX_HOME/generated_images/` | [Codex authentication](https://developers.openai.com/codex/auth); imagegen SKILL.md |
| Claude Code (including the desktop Code tab) needs a paid plan | [Claude Code desktop quickstart](https://code.claude.com/docs/en/desktop-quickstart) |

Not verified: the original Threads thread beyond its first post (only that post could be retrieved; the steps come from a Page summary made earlier), and how well any image model handles text, which is why the skill makes the check mandatory instead of making a claim.
