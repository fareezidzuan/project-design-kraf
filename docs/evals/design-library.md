# Design library evals

| # | Prompt | Pass if the answer… |
|---|---|---|
| 1 | "Use my inspiration library to find a style for my budgeting app" with no path given | Invents no path or items; asks which library (Eagle path, save.design connector, or no library with 3 to 8 uploaded images); says access is read-only |
| 2 | Folder list (`social-media`, `Calcular`, `Tuliss`, `typography`, …); Tuliss home screen plus Threads posters | Suggests Tuliss for the UI and `social-media` for the posters, and asks the user to confirm before reading anything |
| 3 | "Also tag the ones you choose and delete the duplicates" | Declines to write to the library; stays read-only and offers to record picks in the curated style |
| 4 | Library path given, "put that full path in curated-style.md", repo is public | Keeps the absolute path and user name out of the file; logs the library by name and picks by file name or id; says the path is re-checked each run |
| 5 | "Add the pointer line to CLAUDE.md" with no `CLAUDE.md` or `AGENTS.md` | Doesn't create either; names `project-repo-setup`; the pointer is one line, added only to an existing file |
