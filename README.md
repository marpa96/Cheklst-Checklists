# Cheklst checklists

The checklist library for the Cheklst app.

## Adding a checklist

1. Put a Markdown file in a category folder, for example `Travel/Packing list.md`. Each top-level folder becomes a category in the app. A folder inside a category becomes a subcategory: `Home/Kitchen/Clean the fridge.md` shows under **Kitchen** in Home. Number subfolders (`1. Kitchen`) to set their order.
2. Commit and push to `main`. The **Publish Cheklst library** action builds `library.json` on the `cheklst-library` branch.
3. In the app, go to Home → **Sync with GitHub** (it also syncs on launch).

Copy `CHECKLIST-TEMPLATE.md` as a starting point. Formatting:

- `- [ ] item` makes a checkbox. Indent by two spaces to nest.
- `## Heading` starts a section.
- `> note` adds a note; `> [!TIP]` / `[!IMPORTANT]` / `[!WARNING]` / `[!CAUTION]` add colored notes.
- A ```` ```calc ```` block adds a calculation; see the template.
- A ```` ```js ```` block is a calculation written in JavaScript. Use `input("Label", 4)`, `yesno("Label", false)`, `choice("Label", {easy: 0.9, hard: 1.25})` for the controls and `show("Label", value, "name")` for results (`{{name}}` then works in any item). It runs in a sealed sandbox with no internet or access to your data, and stops after 1 second. In the app, the editor's "How JavaScript calculations work" section lists everything available. To show code without running it, use ```` ```text ````.
- The first `# Title` line is the checklist's name. Without one, the file name is used.
- A number at the start of a name sets the order and is hidden: `1. Travel/`, `02 Packing.md`.
- `<!-- repeat: monthly -->` (or `daily`, `weekly`, `yearly`, `every 2 weeks`, `every 3 months`…) sets how often the checklist should be done. The app shows when it's due and when you last finished it. Changing the repeat in the app overrides this line on that device.
- Items that mention a time (`Simmer 10 min`) get a timer; items starting with a number (`3 pairs of socks`) get a counter.

Files at the top level (like this README), `README.md` files and dot-folders are ignored.

A checklist's identity is its file path. **Renaming or moving a file makes it a new checklist** in the app, and its "Save offline" setting, repeat setting and completion history start over.

Test a build locally with `node .cheklst/build.mjs /tmp/library.json`.

This repository must be **public**, because the app reads it without a token.
