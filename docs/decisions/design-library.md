# Design library: decisions

This skill is original to project-design-kraf. It is the front step of the flow: it turns the user's own reference library into one file, `docs/design/curated-style.md`, that `design-direction`, `typography`, `motion`, `poster-style-loop` and `ui-review` read. Brand values stay in `DESIGN.md`.

| # | Topic | Our rule | Why |
|---|---|---|---|
| 1 | Who searches the library | **Only `design-library` does. It writes a curated style; the other skills read that file.** | Searching a large library in every skill is slow, costs context and gives different answers each time. |
| 2 | Library source | **Ask which: an Eagle library on the user's Mac (including a local cloud-sync folder), an Eagle library hosted on Google Drive with no local folder, save.design through the user's own connector, or no library (uploaded or linked images).** | Not everyone has a library, and not everyone uses Eagle. A Drive-hosted library is the same schema with no local folder to walk. The flow still works with three to eight images. |
| 3 | Paths | **Never hardcode a personal path. Ask each run, show a placeholder such as `~/.../Design Library.library`.** | The library lives on the user's machine and moves; a path is personal data. |
| 4 | Access | **Read-only. Nothing in the library is written, tagged, rated, moved or deleted.** | The library is the user's years of curation. A helper must not change it. |
| 5 | Folder matching | **The agent suggests a mapping and the user confirms it, unless the request already names the library, the folder and the tag: that naming confirms steps 1 and 3. A list of folders is not that confirmation. The pick list is still confirmed when it is narrow or needs adjustments. Saving (step 7) and the pointer line (step 8) are always separate gates.** App projects usually have their own folder (for example `Calcular`, `Tuliss`); posters use `social-media`. | A wrong folder gives wrong taste. An explicit brief should not be asked twice, and it is not permission to save or to edit `CLAUDE.md`. |
| 6 | How many images | **3 to 8 references, at most 8 images opened, unless the user explicitly approves more so a sequence can be seen whole; record the approved count. Filter on metadata first.** | Context and time. A 9-slide carousel's rhythm depends on the slides past 8, and that extra open is the user's choice. Metadata (tags, ratings, annotations) says more than opening everything. |
| 7 | What is extracted | **Principles in three areas (graphic, typography, motion), not copies.** Typography names a font only if the project already uses it. Motion from stills is marked "Not derivable from stills". | Keeps it inspiration, avoids pretending a still shows motion, and respects the `typography` rule not to propose new faces. |
| 8 | Precedence | **`DESIGN.md` wins over the curated style.** The curated style fills what the brand leaves open. | The brand is a decision; the library is a mood. |
| 9 | Output location | **`docs/design/curated-style.md` in a repo, separate from `DESIGN.md` and `.design/system.md`. When the project is not a repo, the folder the user names, or the workspace's design-files folder (such as `05-design-files/<goal>/`). An optional short `DESIGN.md` baseline may be written beside it when none exists; the brand file still wins.** | Keeps taste research apart from brand and system decisions. A design workspace on Drive has no `docs/design/`. |
| 10 | Public repos | **No absolute paths, host file ids, private links or user names in the file. Library name, folder names and picks by file name or id only. Library images are not copied in.** | The file is committed; the repo may be public; the images may not be the user's to publish. |
| 11 | Staleness | **The file carries a date and a refresh note; paths and folder mapping are re-checked every run.** | The library and the project direction both change over time. |
| 12 | Pointer line | **One line in an existing `CLAUDE.md` or `AGENTS.md`, after the user says yes. Never create those files. Skip the pointer when neither file exists, including a workspace that is not a repo.** | `project-repo-setup` creates them; the design skills also look for the file on their own. A Drive workspace often has neither file. |
| 13 | `ui-review` | **A departure from the curated style is Polish, or Major at most. Never a Blocker.** | It is chosen taste, not a defect that blocks users. |
| 14 | `poster-style-loop` | **The curated style is the first route; the interview is the last resort.** | Asks the user the least when they already curated references. |
| 15 | Remote Eagle library | **No folder-to-item index. Read each item's `metadata.json`, or search Drive for those files. State the search scope. A full scan means every item metadata file in scope was read, because Drive search can miss items. Read-only is unchanged.** | Eagle stores folder membership on the item. Search is not a census, and a remote library is still only read. |
| 16 | Tag match | **Match the literal `tags` string. If a wrapped form such as `{tag}` or `#tag` matches nothing, strip the wrapper and search again. Report the exact literal tag matched. If nothing matches, ask.** | Eagle stores tags as plain strings. A conversational wrapper is not part of the tag. |
| 17 | Narrow filter | **If a tag returns near-duplicates from one gallery or author, say that it is good for sequence rhythm and narrow for range, and offer neighbouring items in the same folder before locking the list.** | One gallery teaches rhythm and misses range. The user should hear that before the list is locked. |
| 18 | Untagged siblings | **When filtered items share a source URL or gallery, check the same folder for untagged items from that source and flag them. Add one only after the user says yes.** | A missing slide or an overview grid is often untagged and would otherwise disappear. |
| 19 | Formats | **`.webp` and similar formats may be converted from a local temporary copy to PNG for inspection. The file inside the `.library` is never modified.** | Some viewers cannot open WebP. The library stays read-only. |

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

## Facts checked (13 Dec 2026)

Checked by reading a Google Drive-hosted Eagle 4.0.0 library during a live test (a social carousel). No library path, Drive file id, account name or source URL is recorded here.

| Claim in the skill | Result |
|---|---|
| Eagle has no folder-to-item index; folder membership is the `folders` list on each item's `metadata.json`, and the root `metadata.json` holds the folder tree and `applicationVersion` | Confirmed on that library (`applicationVersion` `4.0.0`), consistent with the item schema checked on 11 Dec 2026 |
| Drive full-text search over item `metadata.json` files can miss items | Confirmed in the same test. A full scan means every item metadata file in the chosen folders was read; otherwise the scope is stated as partial |
| `tags` is a list of literal strings; a wrapper such as braces or a leading hash is not stored as part of the tag | Confirmed. Match the stored string, and strip a conversational wrapper only when the wrapped form matches nothing |
| `ext` can be `webp` | Confirmed. Inspection uses a temporary PNG copy outside the library; the source file is not modified |
| A tag filter can return near-duplicates from one gallery and leave an untagged item with the same source URL in the same folder | Confirmed as a pattern in the same test (a multi-slide sequence, plus an untagged overview). The skill flags that item and asks |
| A sequence can run past the cap of 8 opened images | Confirmed as a case (a carousel whose rhythm depends on the whole run). The skill stops at 8 and asks before opening the rest, then records the approved count |
