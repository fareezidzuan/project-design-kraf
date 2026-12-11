# Design library: decisions

This skill is original to project-design-kraf. It is the front step of the flow: it turns the user's own reference library into one file, `docs/design/curated-style.md`, that `design-direction`, `typography`, `motion`, `poster-style-loop` and `ui-review` read. Brand values stay in `DESIGN.md`.

| # | Topic | Our rule | Why |
|---|---|---|---|
| 1 | Who searches the library | **Only `design-library` does. It writes a curated style; the other skills read that file.** | Searching a large library in every skill is slow, costs context and gives different answers each time. |
| 2 | Library source | **Ask which: an Eagle library on the user's Mac, save.design through the user's own connector, or no library (uploaded or linked images).** | Not everyone has a library, and not everyone uses Eagle. The flow still works with three to eight images. |
| 3 | Paths | **Never hardcode a personal path. Ask each run, show a placeholder such as `~/.../Design Library.library`.** | The library lives on the user's machine and moves; a path is personal data. |
| 4 | Access | **Read-only. Nothing in the library is written, tagged, rated, moved or deleted.** | The library is the user's years of curation. A helper must not change it. |
| 5 | Folder matching | **The agent suggests a mapping, the user confirms.** App projects usually have their own folder (for example `Calcular`, `Tuliss`); posters use `social-media`. | A wrong folder gives wrong taste; one question is cheap. |
| 6 | How many images | **3 to 8 references, at most 8 images opened; filter on metadata first.** | Context and time. Metadata (tags, ratings, annotations) says more than opening everything. |
| 7 | What is extracted | **Principles in three areas (graphic, typography, motion), not copies.** Typography names a font only if the project already uses it. Motion from stills is marked "Not derivable from stills". | Keeps it inspiration, avoids pretending a still shows motion, and respects the `typography` rule not to propose new faces. |
| 8 | Precedence | **`DESIGN.md` wins over the curated style.** The curated style fills what the brand leaves open. | The brand is a decision; the library is a mood. |
| 9 | Output location | **`docs/design/curated-style.md`, separate from `DESIGN.md` and `.design/system.md`.** | Keeps taste research apart from committed brand and system decisions, and lets it be refreshed without touching them. |
| 10 | Public repos | **No absolute paths or user names in the file. Library name, folder names and picks by file name or id only. Library images are not copied in.** | The file is committed; the repo may be public; the images may not be the user's to publish. |
| 11 | Staleness | **The file carries a date and a refresh note; paths and folder mapping are re-checked every run.** | The library and the project direction both change over time. |
| 12 | Pointer line | **One line in an existing `CLAUDE.md` or `AGENTS.md`, after the user says yes. Never create those files.** | `project-repo-setup` creates them; the design skills also look for the file on their own. |
| 13 | `ui-review` | **A departure from the curated style is Polish, or Major at most. Never a Blocker.** | It is chosen taste, not a defect that blocks users. |
| 14 | `poster-style-loop` | **The curated style is the first route; the interview is the last resort.** | Asks the user the least when they already curated references. |

## Facts checked (10 Dec 2026)

| Claim in the skill | Source |
|---|---|
| An Eagle library is a `.library` folder with a root `metadata.json` holding the folder tree, and an `images` folder with one subfolder per item holding the original file and its own `metadata.json` (title, tags, source link, note, star rating, folder ids) | [Moving an Eagle Library: What Survives](https://www.theodorehq.com/muse/blog/posts/import-eagle-library); [Eagle support](https://en.eagle.cool/support/article/why-does-eagle-use-a-library-instead-of-an-actual-folder-to-store-data) |

Not verified: the exact field names inside Eagle's `metadata.json` (the skill tells the agent to open one item first and use the names it finds), `.info` as the item subfolder suffix and `star` as the rating field (both from memory), how the Eagle library behaves when it sits in a cloud-synced folder with online-only files, and the tools a save.design connector exposes (the skill reads whatever the user's connector lists and never assumes names).

## Facts checked (11 Dec 2026)

| Claim in the skill | Result | Source |
|---|---|---|
| Item folders are `images/<ID>.info/` | Confirmed | [Eagle-Wrapper](https://github.com/NatLee/Eagle-Wrapper), [eagle-webui sample library](https://github.com/naamiru/eagle-webui/tree/main/docs/sample-library), [eagle-parse](https://github.com/power-eagle/eagle-parse) |
| Item fields `name`, `ext`, `width`, `height`, `size`, `tags`, `folders`, `annotation`, `url`, `isDeleted` | Confirmed | [Eagle Plugin API: item](https://developer.eagle.cool/plugin-api/api/item), [Eagle Web API V2: item properties](https://developer.eagle.cool/web-api/api/item) |
| `star` is the rating field, 0 to 5 | Confirmed; often absent when unrated | [Eagle Plugin API: item](https://developer.eagle.cool/plugin-api/api/item) (`star` Integer, rating `0 ~ 5`) |
| Thumbnail `<name>_thumbnail.png` | Confirmed as the usual name; small images may have none | Sample libraries in [eagle-webui](https://github.com/naamiru/eagle-webui) and [eaglecool-fuse-filesystem](https://github.com/corkborg/eaglecool-fuse-filesystem) |
| Root `tags.json` holds tags | Partly right: it holds `historyTags` and `starredTags`, is optional, and isn't needed | Sample library in [eaglecool-fuse-filesystem](https://github.com/corkborg/eaglecool-fuse-filesystem) |
| Cloud-synced online-only files can't be read | Confirmed | [Eagle support: library missing with cloud sync tools](https://en.eagle.cool/support/article/eagle-prompted-library-is-missing-when-using-cloud-sync-tools) |
| save.design is reached through the user's own connector | Confirmed: official remote MCP at `https://save.design/api/mcp`, OAuth sign-in, no API keys | [save.design MCP](https://save.design/mcp), [save.design llms.txt](https://save.design/llms.txt) |
