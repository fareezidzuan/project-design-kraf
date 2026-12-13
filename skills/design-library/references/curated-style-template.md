# `docs/design/curated-style.md` template

One short file per project, readable in a couple of minutes. It records what was learned from the user's references so the other design skills can follow it without searching the library. Brand values stay in `DESIGN.md`; point to them instead of copying.

In a code repo, save it at `docs/design/curated-style.md`. When the project is not a repo and has no `docs/design/` (a design or social workspace, for example on Google Drive), ask the user for the folder, or use the workspace's designated design-files folder, such as `05-design-files/<goal>/curated-style.md`. If the user wants a fundamental brand baseline and no `DESIGN.md` exists, a short `DESIGN.md` may sit beside it; the brand file still wins where they differ.

Mark every principle **Given** (the user's own note or decision), **Measured** (sampled or counted from an image) or **Estimated** (your reading, to confirm).

Never put an absolute path, a host file id, a user name or a link to a private file in this file. If the project's repo is public, so is this file.

```md
# Curated style: <project>
Updated: <date> · Refresh when the library, the folder mapping or the project's direction changes
Brand file: DESIGN.md | .design/system.md | none (the brand wins over this file where they differ)

## Sources
Library: Eagle "<library name>" | save.design | user-supplied images
Folder mapping (confirmed <date>): <project area> → <library folder>, <project area> → <library folder>
Filters used: <tags, minimum rating, annotations, file types>
Tag matched: <the exact literal tag string, or "none">
Considered: <n> items · Opened: <n> images (cap 8; a higher count only when the user approved extra slides in a sequence)
Search scope: <full read of the chosen folders | partial Drive search: what was queried and how many metadata files were read>
Saved to: docs/design/curated-style.md | <design-files folder>/curated-style.md

| # | Item (file name or id) | Folder | Why it was picked | Owner or licence |
|---|---|---|---|---|
| 1 | <name or id> | <folder> | <one line> | <known | unknown> |

## Graphic direction
- layout and composition: <decision> (Estimated)
- colour: <relationships; hex only where Measured> (Measured | Estimated)
- shape and imagery: <decision>
- density and space: <decision>

## Typography direction
- feel and classification: <e.g. high-contrast serif headlines over a quiet sans> (Estimated)
- contrast and scale: <how big the jump is between headline and body>
- case and tracking: <decision>
- fonts: <named only if the project already uses them, or the user asked for candidates>

## Motion direction
- character: <snappy | soft | springy | still> (Estimated | Not derivable from stills)
- where motion appears: <the few moments that get it>
- source: <GIFs, videos, Lottie files or annotations it came from, or "none; use the motion skill's defaults">

## Do
- <a decision another skill can apply and check>

## Don't
- <a decision another skill can apply and check>

## Open questions
- <anything Estimated that needs the user's yes, a folder that was thin, a sequence only partly opened, or an untagged sibling from the same source that was flagged and not picked>
```

Rules for a good file:

- Every line is a decision, not a mood. "Headline fills the top third; one accent on one element" can be checked; "bold and modern" can't.
- Four to six lines per area is plenty. If an area has nothing, say so in one line.
- Dos and don'ts come from what the picks share, not from a single item.
- Keep the old file when refreshing: rename it `curated-style-YYYY-MM-DD.md` first.
- The Opened count stays within 8 unless the user approved more so a sequence could be seen whole. Write that approved count on the Opened line.
- When a Drive search was used and not every item metadata file in the chosen folders was read, the Search scope line says it was partial. Don't write "full library".
