# Hand the review to someone who didn't make it

For a screen, flow or page that this chat designed or built. This chat already believes its own reasons. A separate reviewer starts without them, and the pictures and checklists stay out of this chat.

## 1. Pick the reviewer

Take the first line that fits:

1. **The project has its own design reviewer**, in `.claude/agents/` or named in `CLAUDE.md` or `AGENTS.md`. Use that one.
2. **`design-reviewer` from this pack is there** (`project-design-kraf:design-reviewer` in Claude Code). Use it.
3. **You can start a subagent some other way.** Tell it to read and follow [reviewer-brief.md](reviewer-brief.md), giving the full path.
4. **There are no subagents here.** Review it in this chat by following the brief yourself. Say in the report that the chat that made it also reviewed it, and that a new chat would see it fresh.

## 2. Hand over facts, not opinions

The reviewer knows nothing about this chat. Put this in the message that starts it:

- **The brief:** the full path of [reviewer-brief.md](reviewer-brief.md).
- **What to review:** the files, every state and how to open it, and the sizes and platform that matter.
- **What is right here:** the paths of the design file and the spec, and what the user asked for or decided in chat, in their own words.
- **How to run it and take a picture:** the exact command. If the reviewer can't reach the work (Figma, a simulator, a page behind a sign-in), save the pictures first and give their paths.

Leave out what you think of the work: why you did something, what you already checked, what you expect it to find.

Tell the user in one line that a separate reviewer is starting, then wait for its report.

## 3. Check what comes back

Check each Blocker once, all in one go: open the line or the picture, or repeat the step. Drop a finding that is wrong, or that goes against something the user decided, and list it under "Checked and dropped" with the reason. Don't review the rest again.

## 4. Report

Give the user the report in the skill's format, with your corrections, and say who reviewed it.
