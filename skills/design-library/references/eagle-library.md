# Reading an Eagle library

An Eagle library is an ordinary folder on disk, usually named `<Name>.library`. This skill reads it with normal file tools. It never writes to it and never uses Eagle's own apps or scripts to change it.

Ask the user for the path each run. Show the form `~/.../Design Library.library` as an example and don't fill in a real one yourself. A library kept in a cloud-synced folder (Google Drive, iCloud, Dropbox) has a path that depends on the user's account and machine.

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
- `tags`: a list of strings
- `folders`: a list of folder ids; look the names up in the root `metadata.json` folder tree
- `annotation`: the user's note
- `star`: the rating, 0 to 5 (may be absent; a missing `star` means unrated, not zero)
- `palettes`: the main colours, each with a `color` of `[r, g, b]` and a `ratio` (may be absent). Useful for colour relationships without opening the image
- `url`: where it came from (may be absent)
- `isDeleted`: skip these

## How to read it with few files opened

1. Read the root `metadata.json`. Print the folder tree: names, ids and nesting. That is the whole of step 3.
2. For the chosen folder ids, read each item's small `metadata.json` (cheap) and keep a table: id, name, tags, star, annotation, ext, palettes. Filter on that (step 4).
3. Open **only the picked originals** or their thumbnails, at most 8. Prefer the thumbnail unless the detail matters (type, small text).
4. GIF, MP4 and Lottie JSON items are the only ones that can inform motion.

## Pitfalls

- **Online-only files.** In a cloud-synced folder a file can exist as a placeholder that isn't downloaded. Options such as iCloud "Optimize Mac Storage", OneDrive "Files On-Demand" and Dropbox online-only files do this. A `metadata.json` can also arrive empty (0 KB) or half-synced. If a read fails, returns nothing, or the JSON doesn't parse, say so and ask the user to make the files available offline; don't treat it as an empty library.
- **Password-protected folders.** A folder in the root `metadata.json` can have a non-empty `password`. Direct file reads aren't stopped by it, but the user locked that folder on purpose. Don't read items in a password-protected folder or its subfolders unless the user says so.
- **JSON parse errors.** If an item's `metadata.json` doesn't parse, skip that item and say how many were skipped. Don't try to repair it.
- **A library with thousands of items.** Never list or read them all. Read the folder tree, then only the chosen folders' item metadata. If one folder is still huge, narrow by tag or rating first and say what you did.
- **Subfolders.** A folder's items may sit in its children; ask whether to include them.
- **Eagle open at the same time** is fine for reading: reading a file doesn't change it. Eagle may be writing an item's `metadata.json` at that moment, though, so if one file doesn't parse, re-read it once before skipping it. Don't copy, move or edit anything under `images/`.
- **Moved or renamed library.** If the path from a previous run no longer exists, don't search the disk for it; ask for the new path.
