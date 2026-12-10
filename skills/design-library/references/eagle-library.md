# Reading an Eagle library

An Eagle library is an ordinary folder on disk, usually named `<Name>.library`. This skill reads it with normal file tools. It never writes to it and never uses Eagle's own apps or scripts to change it.

Ask the user for the path each run. Show the form `~/.../Design Library.library` as an example and don't fill in a real one yourself. A library kept in a cloud-synced folder (Google Drive, iCloud, Dropbox) has a path that depends on the user's account and machine.

## Layout (typical)

```
<Name>.library/
  metadata.json        library-wide: the folder tree (id, name, children)
  tags.json            tags (may be absent)
  images/
    <ID>.info/
      metadata.json    one item: name, tags, folders, annotation, rating, size, dates
      <file>.<ext>     the original
      <file>_thumbnail.png
```

Field names differ between Eagle versions, so open one item's `metadata.json` first and read the names it really uses instead of assuming. Items usually record:

- `name`, `ext`, `width`, `height`, `size`
- `tags`: a list of strings
- `folders`: a list of folder ids; look the names up in the root `metadata.json` folder tree
- `annotation`: the user's note
- `star`: the rating, 0 to 5 (may be absent)
- `url`: where it came from (may be absent)
- `isDeleted`: skip these

## How to read it with few files opened

1. Read the root `metadata.json`. Print the folder tree: names, ids and nesting. That is the whole of step 3.
2. For the chosen folder ids, read each item's small `metadata.json` (cheap) and keep a table: id, name, tags, star, annotation, ext. Filter on that (step 4).
3. Open **only the picked originals** or their thumbnails, at most 8. Prefer the thumbnail unless the detail matters (type, small text).
4. GIF, MP4 and Lottie JSON items are the only ones that can inform motion.

## Pitfalls

- **Online-only files.** In a cloud-synced folder a file can exist as a placeholder that isn't downloaded. If a read fails or returns nothing, say so and ask the user to make the files available offline; don't treat it as an empty library.
- **A library with thousands of items.** Never list or read them all. Read the folder tree, then only the chosen folders' item metadata. If one folder is still huge, narrow by tag or rating first and say what you did.
- **Subfolders.** A folder's items may sit in its children; ask whether to include them.
- **Eagle open at the same time** is fine for reading. Don't copy, move or edit anything under `images/`.
- **Moved or renamed library.** If the path from a previous run no longer exists, don't search the disk for it; ask for the new path.
