# project-design-kraf

Design craft for AI agents. Seven skills that take UI from "works" to "well made":

| Skill | What it does |
|---|---|
| `design-library` | Pulls inspiration from your own library (Eagle, save.design or uploaded images), matches it to the project and writes a curated style the other skills follow |
| `design-direction` | Commits to a clear visual direction before any code |
| `typography` | Type scale, line height, measure and font loading by role |
| `motion` | Easing, durations, springs and loading states for CSS, Expo and SwiftUI |
| `ui-review` | One scored review, findings ranked by severity |
| `fintech-review` | Extra checks for screens that show or move money: balances, masking, step-up, transfers, receipts, and the project's own banking rules |
| `poster-style-loop` | Posters and social graphics in your own style with an AI image tool: style guide, checklist, batch, verifier pass, feedback saved as rules |

**Plus one agent, `design-reviewer`:** when the same chat made the screen or the posters, `ui-review` and `poster-style-loop` can hand the check to a separate reviewer that hasn't seen the build. It opens and uses the work, compares it with your `DESIGN.md`, and is told never to change your files. It comes with the plugin. A skill uploaded on its own follows the same brief with another subagent, or in the same chat if the app has none.

**Supercharge it:** [Project Workflow Skills](https://github.com/fareezidzuan/project-workflow-skills) writes the `DESIGN.md` these skills read, and [Diagram Design](https://github.com/cathrynlavery/diagram-design) draws your flows in the same brand. [See all three together](https://github.com/fareezidzuan/project-workflow-skills#supercharge-it).

**Suggested order:** `design-library` first (if you keep a library of references), then `design-direction`, then `typography` and `motion` while you build, and `ui-review` before you ship. `poster-style-loop` starts from the same curated style for posters and social graphics. Each skill also works on its own, and nothing requires a library.

Pure Markdown: no scripts, hooks or installers.

## Install

**New to GitHub?** You don't need an account, Git, or the terminal. Pick the Claude app you use. Download links work once a release has been published.

| Download | Use it for |
|---|---|
| [All seven skills (plugin)](https://github.com/fareezidzuan/project-design-kraf/releases/latest/download/project-design-kraf-plugin.zip) | Cowork, or any Claude app that installs plugins. Includes the `design-reviewer` agent |
| [design-library](https://github.com/fareezidzuan/project-design-kraf/releases/latest/download/design-library.zip) · [design-direction](https://github.com/fareezidzuan/project-design-kraf/releases/latest/download/design-direction.zip) · [typography](https://github.com/fareezidzuan/project-design-kraf/releases/latest/download/typography.zip) · [motion](https://github.com/fareezidzuan/project-design-kraf/releases/latest/download/motion.zip) · [ui-review](https://github.com/fareezidzuan/project-design-kraf/releases/latest/download/ui-review.zip) · [fintech-review](https://github.com/fareezidzuan/project-design-kraf/releases/latest/download/fintech-review.zip) · [poster-style-loop](https://github.com/fareezidzuan/project-design-kraf/releases/latest/download/poster-style-loop.zip) | Claude desktop or web app: upload one skill at a time |

### Claude desktop or web app (claude.ai)
1. Download the skill ZIPs you want. Don't unzip them.
2. In Claude, open **Settings → Capabilities** and make sure code execution and file creation is on.
3. Under **Skills**, choose **Upload skill** and pick one ZIP. Repeat for each skill.
4. Try: "Use ui-review on this screen" with a screenshot or Figma link.

### Claude Cowork
1. Download the **All seven skills (plugin)** ZIP.
2. In Cowork, open the plugins area, choose upload, and pick the ZIP.
3. Give Claude access to your project folder so it can read `DESIGN.md`.

### Claude Code (terminal, 2.1.275 or later)

```
/plugin install project-design-kraf --marketplace fareezidzuan/project-design-kraf
```

Or add the marketplace first, then install from it:

```
/plugin marketplace add fareezidzuan/project-design-kraf
/plugin install project-design-kraf@project-design-kraf
```

Menu names in the Claude apps change from time to time. If a step doesn't match what you see, search the Claude help centre for "upload skill" or "install plugin".

### Updating
Claude Code can auto-update from the marketplace. In the desktop and web app or Cowork, it depends on how you added the plugin:

- **Added from GitHub:** it can update by itself. On the Plugins page, choose **Add → Add marketplace**, enter `fareezidzuan/project-design-kraf`, and add the plugin. Then turn on **Sync automatically** for that marketplace.
- **Uploaded as a ZIP:** it doesn't update by itself. Check [CHANGELOG.md](CHANGELOG.md), download the new ZIP, and upload it in place of the old one.

Works well alongside [project-workflow-skills](https://github.com/fareezidzuan/project-workflow-skills), whose `brand-style-profile` skill writes the `DESIGN.md` these skills read. `poster-style-loop` hands brand work to it rather than redoing it.

## No Git? No problem
None of these skills need Git or code. Share a Figma link, screenshot or export and ask for a review; `ui-review` writes findings by screen and layer instead of file and line. To review changes, give the before and after.

Starter prompts:
- "Use ui-review on this checkout screen" (with a screenshot or Figma link)
- "Use ui-review on the screen you just built" (a separate reviewer checks it, where the app has subagents)
- "Here's the old and new version of our home page. Did the change make it worse?"
- "Use my design library to find a style for this app, then write it down for the project." (the library can be an Eagle library on your Mac, or one hosted on Google Drive)
- "We're designing a bakery website. Help me pick a visual direction."
- "Is this type scale OK for a banking app?"
- "Make 5 event posters in my style, check each one, and I'll give feedback by number."
- "Should this button animate when tapped?"

If a technical term comes up, the [plain-language glossary](https://github.com/fareezidzuan/project-workflow-skills/blob/main/skills/project-repo-setup/references/plain-language.md) explains Git terms with Figma comparisons.

## Project config

`design-library` writes what it learned from your references to `docs/design/curated-style.md`; the other skills read it too, and `DESIGN.md` wins where the two differ. In a code repo that file lives under `docs/design/` at the repo root. When the project is not a repo (a design or social workspace, for example on Google Drive), it asks where to save, or uses the workspace's design-files folder, such as `05-design-files/<goal>/`, and can put a short `DESIGN.md` baseline beside it. Put your own tokens and decisions in `DESIGN.md` (or `.design/system.md`) at your project root (the repo, or your project folder if you don't use Git) and every skill will use them. The format is in `skills/design-direction/references/system-template.md`. Keep client-specific rules in the client's own repo, not here.

## For maintainers

Release ZIPs are built by `.github/workflows/release-zips.yml` when a GitHub release is published (`scripts/build-skill-zips.sh` builds them locally). Each ZIP includes `LICENSE`, `NOTICE.md` and `licenses/`.

## Tests

54 eval cases run with `claude plugin eval`. The latest full results (the 42 cases that existed at 0.2.0) and a newer run of the `ui-review` and `poster-style-loop` cases (0.5.0) are in [docs/evals/RESULTS.md](docs/evals/RESULTS.md). Three of the 5 poster cases fail, for reasons given there. The 5 `design-library` cases have not been run yet.

## Credits

Built on the work of Emil Kowalski, LottieFiles, Wondel.ai, Vercel Labs, Paul Bakaus (Impeccable), Anthropic, Leonxlnx (Taste Skill), Hallmark, Damola Akinleye (Interface Design), Jakub Krehel, ehmo (platform-design-skills) and Lochie Axon (Skullet). See [NOTICE.md](NOTICE.md).

## License

Apache 2.0
