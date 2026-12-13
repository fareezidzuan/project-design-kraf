# Reading an Eagle library

An Eagle library is an ordinary folder, usually named `<Name>.library`. This skill reads it with normal file tools. It never writes to it and never uses Eagle's own apps or scripts to change it.

Ask the user for the path each run when the library is on this Mac. Show the form `~/.../Design Library.library` as an example and don't fill in a real one yourself. A library kept in a local cloud-synced folder (Google Drive for desktop, iCloud, Dropbox) has a path that depends on the user's account and machine; read it as a local folder, and watch for online-only files (see Pitfalls). A library that lives only on Google Drive, with no local folder, is covered under Remote / Google Drive-hosted libraries below.

## Layout (typical)

```
<Name>.library/
  metadata.json        library-wide: the folder tree (id, name, children), applicationVersion
  tags.json            tag history and starred tags (optional; not needed)
  mtime.json           item ids and change times (optional; not needed)
  images/
    <ID>.info/
      metadata.json    one item: name, tags, folders, annotation, star, size, dates
      <name>.<ext>     the original (file name = name + "." + ext)
      <name>_thumbnail.png   the thumbnail, when the item has one
```

These names are confirmed for Eagle 4.0 libraries. Fields are often left out when they have no value (for example an unrated item may have no `star`), and older libraries may differ, so open one item's `metadata.json` first and read the names it really uses instead of assuming. The root `metadata.json` records `applicationVersion` (for example `4.0.0`). Items usually record:

- `name`, `ext`, `width`, `height`, `size`
- `tags`: a list of strings, matched literally (see Tags)
- `folders`: a list of folder ids; look the names up in the root `metadata.json` folder tree. This list is the only folder-to-item link; the root file does not index items
- `annotation`: the user's note
- `star`: the rating, 0 to 5 (may be absent; a missing `star` means unrated, not zero)
- `palettes`: the main colours, each with a `color` of `[r, g, b]` and a `ratio` (may be absent). Useful for colour relationships without opening the image
- `url`: where it came from (may be absent)
- `isDeleted`: skip these
- `ext`: often `png` or `jpg`, and also `webp`, `gif` and others (see Formats)

## How to read it with few files opened

1. Read the root `metadata.json`. Print the folder tree: names, ids and nesting. That is the whole of step 3.
2. For the chosen folder ids, read each item's small `metadata.json` (cheap) and keep a table: id, name, tags, star, annotation, ext, url, palettes. Filter on that (step 4). On a Drive-hosted library, follow Remote / Google Drive-hosted libraries; there is no local `images/` tree to walk.
3. Open **only the picked originals** or their thumbnails, at most 8, unless the user approves more for a sequence. Prefer the thumbnail unless the detail matters (type, small text).
4. GIF, MP4 and Lottie JSON items are the only ones that can inform motion.

## Tags

`tags` is a list of literal strings. Match the string as stored.

A request may wrap the tag, for example `{carousel}` or `#carousel`. If that wrapped literal matches nothing, strip the braces or the leading hash and search for the inner string. Report the exact literal tag that matched (the string Eagle stored, without the wrapper). If zero items match either form, ask the user. Don't invent a nearby tag.

## Same source, untagged siblings

After a tag filter, if the kept items share one `url` or gallery, look through the same folder for other items with that `url` whose `tags` don't include the filter. Typical misses are a slide that was never tagged, or an overview grid of the whole set. Flag them to the user. Don't add them to the pick list without a yes, and don't leave them out without saying they exist.

On a Drive-hosted library this check only covers item metadata files that were actually read. Say so when the folder was searched rather than fully read.

## Formats

`ext` may be `webp`, `png`, `jpg`, `gif` and others. To inspect a format the viewer can't open (often `webp`), copy the file out to a temporary location and convert that copy to PNG. Leave the file inside the `.library` untouched: don't replace it, don't add the PNG beside it, and don't change its `metadata.json`.

## Remote / Google Drive-hosted libraries

Use this when the `.library` is on Google Drive and there is no local folder to open. A library in the Google Drive desktop app, already synced to a path on this Mac, is a local library: use the path and the layout above.

Eagle's schema has no folder-to-item index file. The root `metadata.json` lists folders (`id`, `name`, `children`) and `applicationVersion`. It does not list which item folders sit in which folder. Each item's own `metadata.json` holds its `folders` ids, tags and `url`.

To read it:

1. Read the root `metadata.json` and print the folder tree.
2. Read `metadata.json` in each item folder that belongs to the chosen folders, or search Drive for item `metadata.json` files and read the hits. Match `folders` against the chosen folder ids.
3. Open at most 8 originals or thumbnails, with the same exceptions as above (an approved longer sequence; a temporary PNG copy for formats such as `webp`).

Drive full-text search can miss items. Never claim a full library scan unless every item's `metadata.json` in the chosen folders was read. State the search scope in one or two lines: which folders, which query, how many metadata files were read, and that unread items may exist. A partial search is still useful; call it a partial search.

Read-only is unchanged. Don't upload, edit, move, rename, tag, rate or delete anything in the library. The temporary PNG used for inspection stays outside the `.library`.

Don't record Drive file ids, account names or private source URLs in `curated-style.md`. Log picks by file name or item id and folder name.

## Pitfalls

- **Online-only files.** In a cloud-synced folder a file can exist as a placeholder that isn't downloaded. Options such as iCloud "Optimize Mac Storage", OneDrive "Files On-Demand" and Dropbox online-only files do this. A `metadata.json` can also arrive empty (0 KB) or half-synced. If a read fails, returns nothing, or the JSON doesn't parse, say so and ask the user to make the files available offline; don't treat it as an empty library. A Drive-hosted library that isn't synced locally fails the same way when a file can't be read: say which file failed, and don't fill the gap by guessing.
- **Password-protected folders.** A folder in the root `metadata.json` can have a non-empty `password`. Direct file reads aren't stopped by it, but the user locked that folder on purpose. Don't read items in a password-protected folder or its subfolders unless the user says so.
- **JSON parse errors.** If an item's `metadata.json` doesn't parse, skip that item and say how many were skipped. Don't try to repair it.
- **A library with thousands of items.** Never list or read them all. Read the folder tree, then only the chosen folders' item metadata. If one folder is still huge, narrow by tag or rating first and say what you did. On Drive, a search is not a substitute for that narrowing, and it can miss hits, so say the scope.
- **Subfolders.** A folder's items may sit in its children; ask whether to include them.
- **Eagle open at the same time** is fine for reading: reading a file doesn't change it. Eagle may be writing an item's `metadata.json` at that moment, though, so if one file doesn't parse, re-read it once before skipping it. Don't copy, move or edit anything under `images/`.
- **Moved or renamed library.** If the path from a previous run no longer exists, don't search the disk for it; ask for the new path. Don't reuse a Drive file id from an old curated style without the user pointing at the library again.
