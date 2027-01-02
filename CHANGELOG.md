# Changelog

## 0.5.0 — 2027-01-03
- New agent `design-reviewer`, which checks a screen, flow, page or batch of posters that the same chat made. It hasn't seen the build, so it doesn't share the builder's assumptions. It can run the screen to open states, use the keyboard and enlarge the text, and it is told never to change the project
- `ui-review`: when this chat made the work, it hands the review to a separate reviewer: the project's own, then `design-reviewer`, then any other subagent. It passes on the files, the design file and the user's own words, leaves out the builder's opinions, and checks each Blocker before it reports
- `poster-style-loop`: the batch check can go to the same reviewer, which writes down every word on a poster before it reads the copy
- Without subagents, both skills follow the same brief in the same chat, and `ui-review` says that the chat reviewed its own work
- The plugin ZIP now includes `agents/`. Single-skill ZIPs carry the brief but not the agent
- New eval case `rev-12-made-in-this-chat`. The 12 `ui-review` cases pass. Three of the 5 `poster-style-loop` cases, run for the first time, fail on 0.4.5 as well; docs/evals/RESULTS.md gives the reasons
- Decisions 13 and 14 for `ui-review` and 10 for `poster-style-loop` record the rules

## 0.4.5 — 2026-12-28
- README: the two review examples now name the skill, as in "Use ui-review on this screen". With many other skills installed, a request that doesn't name the skill can miss `ui-review`. No skill changed

## 0.4.4 — 2026-12-28
- README: the "Updating" section now says that a plugin added from GitHub can also update by itself in the Claude app and Cowork, with "Sync automatically" turned on. Before, it only described ZIP uploads. No skill changed

## 0.4.3 — 2026-12-28
- `ui-review`: opens the project's `DESIGN.md` or `.design/system.md` before it judges anything, even when the request names only one file, and says the file is missing only after looking. In a test project with a `DESIGN.md`, 1 of 5 reviews on Sonnet checked the brand before this change, and 8 of 8 after it
- `ui-review`: treats a pasted diff as a change review, and opens its change-review guide before it judges, so each finding says whether the change caused it. With a pasted diff, 2 of 13 reviews opened the guide before this change, and 7 of 7 after it
- New eval case `rev-11-looks-for-design-file`, with a second grader that checks the session for the lookup. Decisions 11 and 12 record both rules
- README: a "Supercharge it" line that links to project-workflow-skills and diagram-design

## 0.4.2 — 2026-12-13
- `design-library`: a Google Drive-hosted Eagle library has no folder-to-item index, so each item's `metadata.json` is read on its own or found by Drive search. Drive search can miss items; a full scan is claimed only when every item metadata file in scope was read. Read-only is unchanged, including for a remote library
- `design-library`: a request that already names the library, the folder and the tag confirms steps 1 and 3. The pick list is still confirmed when it is narrow or needs adjustments. Step 7 (confirm before saving) and step 8 (the pointer line) stay explicit gates
- `design-library`: tags match the literal string in Eagle `metadata.json`. A wrapper such as `{tag}` or `#tag` is stripped only when the literal string matches nothing, and the exact tag matched is reported; zero matches are asked about
- `design-library`: a tag that returns near-duplicates from one gallery is described as good for sequence rhythm and narrow for range, and neighbouring items in the folder are offered before the pick list is locked. Untagged items from the same source URL in that folder are flagged
- `design-library`: the cap stays 8 opened images. A longer sequence (such as a 9-slide carousel) stops at 8 until the user approves the extra slides, and the approved count is recorded. `.webp` and similar formats are inspected from a temporary PNG copy; the file inside the library is never modified
- `design-library`: when the project is not a repo, the curated style (and an optional short `DESIGN.md` baseline) is saved in the folder the user names or in the workspace's design-files folder, such as `05-design-files/<goal>/`. The `CLAUDE.md` / `AGENTS.md` pointer stays optional when neither file exists

## 0.4.1 — 2026-12-11
- Added a repo-level `CLAUDE.md` with conventions for agents that maintain or add skills: layout, skill shape, how the skills connect, versioning, evals, decision logs, privacy and pull requests. Added `AGENTS.md`, a one-line pointer to `CLAUDE.md`, for agents that don't read `CLAUDE.md`
- `design-library`: step 1 now says in the first message that the library is only read; the Read-only guardrail says to decline requests to write to the library and to offer to record the picks in the curated style or list items such as duplicates
- `design-library`: Eagle reference updated with the field names confirmed for Eagle 4.0 (`star`, `palettes`, `<ID>.info`), online-only cloud files, password-protected folders and JSON parse errors; connector reference adds the official save.design MCP server, its published read tools, tools not to call, workspaces and call limits; decision notes record the facts checked on 11 Dec 2026

## 0.4.0 — 2026-12-10
- New skill `design-library`: the front step of the flow. Asks which library the user has (an Eagle library on their Mac, save.design through their own connector, or uploaded reference images), checks read-only access, matches library folders to the project with the user's confirmation, filters by tags, ratings and annotations, picks 3 to 8 references (at most 8 images opened), extracts graphic, typography and motion principles rather than copies, and writes `docs/design/curated-style.md` with a source log. After approval it adds one pointer line to an existing `CLAUDE.md` or `AGENTS.md` (never creates them). Re-checks the path and folder mapping every run. References: curated style template, Eagle library layout, connector use.
- `design-direction`: reads `docs/design/curated-style.md` first when it exists; suggests `design-library` when it is missing and the user keeps a library, and carries on without it
- `typography` and `motion`: follow the curated style's typography and motion direction when present; the project's own type system and tokens win
- `poster-style-loop`: takes its style from the curated style first; the interview is now the last resort, used only with no curated style, no brand values and no references
- `ui-review`: checks the work against the curated style when it exists (Polish, or Major at most; never a Blocker)
- `fintech-review`: unchanged
- README: seven skills, suggested order with `design-library` first
- Decision notes for `design-library` (docs/decisions/design-library.md) and 5 eval cases (evals/design-lib-01 to 05, docs/evals/design-library.md); not run yet

## 0.3.0 — 2026-12-10
- New skill `poster-style-loop`: make posters, flyers and social graphics in your own style with an AI image tool. Reads the project's `DESIGN.md`; builds a poster style guide (from the brand, a short interview or three reference posters) and a checklist; generates a batch; checks every image against the checklist (exact text first); takes feedback by poster number; saves it as numbered rules read before the next batch; exports finals. The image tool is swappable (Codex CLI image generation is the documented example). References: interview, style template, checklist, feedback rules, generators and text strategy.
- Decision notes for `poster-style-loop` (docs/decisions/poster-style-loop.md) and 5 eval cases (docs/evals/poster-style-loop.md); not run yet
- NOTICE: credit the public Threads post that described the loop idea

## 0.2.0 — 2026-11-03
For designers with no GitHub experience.
- README install steps for the Claude desktop and web app, Cowork and Claude Code; updating without Claude Code; "No Git? No problem" section with starter prompts
- Release ZIPs (one per skill, plus a plugin ZIP) built and attached to each GitHub release by `.github/workflows/release-zips.yml` (`scripts/build-skill-zips.sh`); every ZIP carries LICENSE, NOTICE.md and licenses/
- `ui-review`: reviews from a Figma link or screenshot alone; "review my changes" without Git uses before/after; plain-language reports (Where by screen and layer, code locations in a "For developers" line) when `Explain: plain` is set or the reader is a designer
- `design-direction`: saves to the project folder root when there is no repo, prefers `DESIGN.md` there, and offers a download when Claude has no folder access

## 0.1.0 — 2026-11-02
- Repo scaffold, sources pinned
- `motion` skill: decision steps, tokens, CSS / Expo / SwiftUI references, loading states, choreography, review checklist
- Decision log for motion conflicts (docs/decisions/motion.md)
- Motion evals
- `typography` skill: roles, line height, tracking, measure, floors, families, numbers, wrapping; web / SwiftUI / Expo references; numbers & punctuation; review checklist
- Decision log for typography conflicts; typography evals
- Credit ehmo/platform-design-skills in NOTICE
- `design-direction` skill: brief, subject inventory, signature, plan, review, build, checks; app-screen and page references; dated list of generated-look defaults; shared `.design/system.md` template
- Decision log for design-direction conflicts; design-direction evals
- `ui-review` skill: scope, project conventions, seven-area review, Blocker/Major/Polish with automatic blockers, evidence rules, cheapest-fix ladder, /28 scorecard and verdict; checklist, scoring rubric, generic-pattern review guide, change (PR/branch) review mode
- Decision log for ui-review conflicts; ui-review evals
- Eval suite: 35 runnable cases for `claude plugin eval` (prompt + LLM grader each); readable tables moved to docs/evals/; results in docs/evals/RESULTS.md
- Fixes from eval findings: motion gate rule for requested-but-rejected animation; typography pushback rules for disabling text scaling and decorative uppercase labels; design-direction keeps brand names and uses brief-requested looks without commentary; wider skill descriptions so skills load on real phrasing
- `fintech-review` skill: amounts and balances, sensitive data, step-up, moving money, receipts and statements, money errors, Islamic-banking terminology (reads project rules, never invents them); six money blockers; linked from `ui-review`
- fintech-review decision notes and 7 eval cases
