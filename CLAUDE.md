# CLAUDE.md

Guidance for AI agents working **on** this repository: maintaining the skills and adding new ones. It is not for people who install and use the skills; they read [README.md](README.md).

## What this repo is

- `project-design-kraf` is a Claude plugin of seven design-craft skills: `design-library`, `design-direction`, `typography`, `motion`, `ui-review`, `fintech-review` and `poster-style-loop`. It also has one agent, `design-reviewer`.
- The skills are pure Markdown: no scripts, hooks or installers inside `skills/`.
- Licence: Apache-2.0 (`LICENSE`). Guidance rewritten from other projects is credited in `NOTICE.md`, with the source licences in `licenses/`.
- It pairs with [project-workflow-skills](https://github.com/fareezidzuan/project-workflow-skills): `brand-style-profile` writes the `DESIGN.md` these skills read, and `project-repo-setup` creates `CLAUDE.md` and `AGENTS.md` in a user's project.
- Current version: 0.5.0.

## Layout

```
.claude-plugin/plugin.json        plugin manifest; holds the version
.claude-plugin/marketplace.json   marketplace entry (no version field)
agents/design-reviewer.md         the one agent; its instructions are the briefs in two skills
skills/<skill>/SKILL.md           one folder per skill
skills/<skill>/references/*.md    detail a skill links to (fintech-review has none)
evals/<case>/prompt.md            runnable eval case
evals/<case>/graders/criteria.md  its LLM grader
docs/decisions/<skill>.md         decision log, one per skill
docs/evals/<skill>.md             readable table of that skill's eval cases
docs/evals/RESULTS.md             recorded eval results and how to run them
scripts/build-skill-zips.sh       builds one ZIP per skill plus the plugin ZIP into dist/
.github/workflows/release-zips.yml  builds and attaches the ZIPs when a release is published
CLAUDE.md                         these conventions, for agents maintaining the repo
AGENTS.md                         one-line pointer to CLAUDE.md, for agents that read AGENTS.md
README.md  CHANGELOG.md  NOTICE.md  LICENSE  licenses/
```

`evals/results/` and `dist/` are gitignored.

## Skill-authoring conventions

Every skill today:

- Frontmatter has only `name` and `description`. `name` matches the folder name.
- The body opens with a `#` title and a short intro, then numbered steps. Most skills start at `## 0.`, which loads what the project already decided.
- Everything is written in English, with no emoji.
- Detail goes in `references/`, linked from `SKILL.md` with relative links.

**Required for every new skill:** numbered steps from `## 0.` to `## N.`, followed by `## Plain language`, `## Guardrails` and `## Output`. The two newest skills, `poster-style-loop` (0.3.0) and `design-library` (0.4.0), already follow it.

The five older skills predate this rule and end differently: `design-direction` stops at its last step; `typography` and `motion` end with platform and review sections; `ui-review` ends with `## Plain language` and `## Report format`; `fintech-review` ends with `## Severity` and `## Report`. `ui-review` starts at `## 1.`, not `## 0.`. Keep these five as they are unless asked to change them.

## How the skills connect

- `design-library` is the only skill that searches a reference library. It writes `docs/design/curated-style.md`, or `curated-style.md` in the design-files folder the user names when the project is not a repo.
- `design-direction`, `typography`, `motion`, `poster-style-loop` and `ui-review` read `docs/design/curated-style.md` when it exists. `fintech-review` does not.
- `DESIGN.md` (or `.design/system.md`) holds the brand and the project's own decisions, and **wins over the curated style**. A project's own type system or motion tokens also win over curated direction and over skill defaults.
- `design-direction` and `poster-style-loop` suggest running `design-library` when the curated style is missing and the user keeps a library, and carry on if the user declines.
- `ui-review` treats a departure from the curated style as Polish, or Major at most, never a Blocker. It uses the `typography` and `motion` review checklists, and adds `fintech-review` for money screens.
- `fintech-review` adds money checks on top of `ui-review` and reads the project's Banking rules from `DESIGN.md`.
- `poster-style-loop` takes its style from the curated style first. Brand work goes to `brand-style-profile`.
- `design-library` may add one pointer line to an existing `CLAUDE.md` or `AGENTS.md` in the user's project, only after the user approves, and never creates those files.
- `design-reviewer` is started by `ui-review` and `poster-style-loop` when the same chat made the work. What it must do is in each skill's `references/reviewer-brief.md`, so that tools without plugin agents can follow it too. Change the brief, not the agent file.
- Suggested order (README): `design-library`, `design-direction`, `typography` and `motion`, then `ui-review`. Each skill also works alone.

## Adding or changing a skill: checklist

The last two skill additions (0.3.0 and 0.4.0) touched these files:

1. `skills/<skill>/SKILL.md` and its `references/`.
2. `docs/decisions/<skill>.md` and `docs/evals/<skill>.md`.
3. Eval cases in `evals/<prefix>-NN-<slug>/`.
4. `README.md`: the skill table, install links and suggested order.
5. `CHANGELOG.md`: a new `## <version> — <date>` section.
6. `NOTICE.md` if the skill is original or uses a new source.
7. `.claude-plugin/plugin.json` version (see Versioning), and the descriptions in `plugin.json` and `marketplace.json` if the skill list changes.
8. Any other skill whose behaviour changes. For example, 0.4.0 updated five other skills to read the curated style.

`scripts/build-skill-zips.sh` picks up every folder in `skills/` and every file in `agents/` automatically. Only the plugin ZIP carries the agents.

## Versioning

- The version lives only in `.claude-plugin/plugin.json` (`"version"`).
- **Every change gets a version bump and a `CHANGELOG.md` entry**, including fixes, updates and documentation-only changes.
  - **Minor bump** (for example 0.4.1 to 0.5.0) for a new skill or agent.
  - **Patch bump** (for example 0.4.0 to 0.4.1) for fixes, updates and documentation changes.
- Update the version in `plugin.json` and add a `## <version> — <date>` section at the top of `CHANGELOG.md` in the same change.
- History: 0.1.0, 0.2.0, 0.3.0, 0.4.0, 0.4.1, 0.4.2, 0.4.3, 0.4.4, 0.4.5, 0.5.0.
- `CHANGELOG.md` lists changes per version, newest first, headed `## <version> — <date>`.
- Tagged: `v0.1.0`, `v0.4.1`, `v0.4.2`, `v0.4.3` and `v0.4.5`.

## Evals

- A case is a folder `evals/<prefix>-NN-<slug>/` with `prompt.md` (frontmatter `max_turns`, `allowed_tools`, then the prompt) and `graders/criteria.md` (frontmatter `type: llm`, `weight: 1`, then "Pass if...").
- Prefixes in use: `design-lib`, `dir`, `fin`, `motion`, `poster`, `rev`, `type`. There are 54 cases. `rev-11` also has a `regex` grader that reads the session record, to check that Claude looked for the design file.
- `docs/evals/<skill>.md` repeats the cases as a table: `# | Prompt | Pass if the answer…`.
- Run from the repo root (from `docs/evals/RESULTS.md`):

  ```bash
  claude plugin eval . --runs 2 -j 4
  ```

  For release checks, grade with a stronger judge, because the default Haiku judge sometimes fails correct answers:

  ```bash
  claude plugin eval . --runs 2 -j 4 --judge-model sonnet
  ```

  Each run uses your own Claude usage.
- Record results in `docs/evals/RESULTS.md`. The latest full run covers the 42 cases from 0.2.0. The 12 `ui-review` cases and the 5 `poster-style-loop` cases were run at 0.5.0: `poster-02`, `poster-03` and `poster-04` fail, and they fail on 0.4.5 too. The 5 `design-library` cases have not been run yet.
- Run one skill's cases with `--case '<prefix>-*'`, such as `--case 'rev-*'`. Each case also runs once more without the plugin unless you add `--ablation none`. `rev-12` writes a page, so it needs `--allow-tools Write Edit`. Add `--no-publish` to keep the report on your computer.
- **Evals must pass before a PR is merged.**

## Decision log

- One file per skill: `docs/decisions/<skill>.md`.
- Skills built from outside sources open with "where sources disagree and what we chose" and a `Sources:` line pointing to the commits pinned in `NOTICE.md`. Their table is `# | Topic | What sources say | Our rule | Why`.
- Original skills (`fintech-review`, `poster-style-loop`, `design-library`) are titled "<Skill>: decisions", say they are original, and use `# | Topic | Our rule | Why`.
- "Our rule" is in bold. Newer files may end with a "Facts checked (<date>)" table of claims and sources, plus a "Not verified" line.
- Record a rule change as a new or updated row, with the reason.

## Privacy and content rules

- Never commit personal paths, user names, or links to private files. Use placeholders such as `~/.../Design Library.library`. The one absolute path in the repo, `/Users/alex/...` in `evals/design-lib-04-public-path`, is a made-up test fixture.
- The curated style that `design-library` writes must hold no absolute paths or user names, because the user's repo may be public.
- Keep client-specific rules in the client's own repo, not here (README, Project config).
- Keep the skills as Markdown only. Don't add scripts, hooks or installers to `skills/`.

## Pull requests

Changes reach `main` through pull requests: #1 (0.2.0), #2 (`poster-style-loop`, 0.3.0) and #3 (`design-library`, 0.4.0) were all merged. The repo has no CONTRIBUTING file, and there are no branch naming or PR template rules yet.

1. Create a new branch for the change.
2. Open a PR against `main`.
3. Make sure the evals pass.
4. Merge the PR into `main`. Don't push to `main` directly.
