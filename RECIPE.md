# Scratchpad

Scratchpad tabs for quick notes, like Zed's scratch buffers. Press `cmd-shift-n`
and a new tab named "Scratchpad" opens in the shown space with an empty
plain-text editor. Type anything: a to-do list, a command you keep retyping,
something to paste to an agent later. The text keeps itself while the tab is
open, even across a Herdr restart or update. Closing the tab is how you throw a
note away, unless you saved it to a file with "Save as…".

![Scratchpad](preview.png)

## What you see

- **The tab:** named "Scratchpad" (rename it with `tab.rename`, `F2`), one mod
  pane filling it.
- **The pane:** the theme's `background`, with an editor inset 6px left and
  right and 6px from the top. The editor has 13px text in your terminal font
  (`settings().font_family`), soft wrap on, and no line numbers or folding.
  The text is plain, with no syntax colors.
- **The strip above the editor:** 30px tall with a bottom `border`. On the
  left, 12px `dim`: the note's file (`~` for home, then " · edited" when the
  text differs from what was last saved), "Not saved to a file" before it has
  one, or "Saving…". On the right, "Save" (only once it has a file) and
  "Save as…": 12px `dim` text buttons, 8px by 2px padding, 6px corners, a
  `hover` background and `foreground` text on hover.
- **A pane with no note** (one opened without `props.id`): the 13px `dim`
  line "No note here. Open a scratchpad tab with mod.open:scratchpad (cmd-shift-n)."
  with 12px padding.

## How it behaves

- `cmd-shift-n` (from the included `keys.json`; `mod.open:scratchpad`) opens a
  new Scratchpad tab in the shown space and shows it. Every press is a new,
  empty note.
- Click into the editor to type: the mod doesn't move the keyboard there.
- Every change is saved at once. Restart Herdr, or let it update, and the tab
  comes back with its text.
- "Save as…" (`cmd-shift-s`, or `cmd-s` before the note has a file) opens the
  system's save dialog in the space's folder (home for an SSH space), named
  after the note's first line without leading `#`s (`.md`, "Note.md" when
  empty). The note is written there, the tab takes the file's name, and later
  `cmd-s` (or "Save") writes to the same file. If something else changed that
  file since, Save refuses with a notification instead of overwriting it.
  Off macOS the keys are `ctrl-s` and `ctrl-shift-s`.
- Closing the tab discards the note: it is never shown again. A file it was
  saved to stays.
- Several Scratchpad tabs can be open at once, in any spaces; each keeps its own
  text. Agent statuses play no part in this mod.

## Built from

- One mod folder, `mods/scratchpad/`: `main.js` and `mod.json`
  (`{ "place": "none", "overlay": { "width": 1, "height": 1 } }`).
- `main.js` default-exports one `View` with two roles, chosen by `props()`:
  - **Opened as an overlay** (`props().overlay` is set): the launcher. In
    `init` it calls `closeOverlay(props().overlay)`, then
    `run("tab.new", { name: "Scratchpad", space: <shown space id>, mod: "scratchpad", props: { id: <new id> } })`,
    and renders an empty `div()`. The new id is
    `Date.now().toString(36) + Math.random().toString(36).slice(2, 8)`.
  - **`{ id }`, a tab:** `EditorState.new({ value, font_family, font_size: 13, line_numbers: false, folding: false, soft_wrap: true })`
    drawn with `Editor.new(state)`. The value comes from
    `localStorage.getItem("note:" + id)`. On `state.on("change")` it calls
    `localStorage.setItem("note:" + id, state.value())`. `close()` sets it
    once more, awaits `localStorage.flush()` and releases the state.
    The linked file's path is kept under `file:<id>`.
  - **Saving:** the dialog is `osascript` `choose file name` on macOS, else
    `zenity --file-selection --save --confirm-overwrite`, else `kdialog
    --getsavefilename` (`exec` with a 10-minute timeout); on Windows it
    notifies that Save as… isn't available yet. The file is written with
    `writeTextFile(path, text, expected)`, where `expected` is the file as
    the dialog found it (`readTextFile`), or the text this note last wrote,
    so a file changed by something else rejects the write. A new file name
    renames the tab with `run("tab.rename", { name })`. Errors show with
    `notify({ level: "error" })`.
  - **Keys:** `on_key_down` on the tab's root: `cmd-s` saves, `cmd-shift-s`
    is Save as… (`ctrl-` instead of `cmd-` off macOS).
- `keys.json`: `{ "global": { "cmd-shift-n": "mod.open:scratchpad" } }`.
- No network. Programs only for the save dialog; files only the one picked
  there.

## Watch out

- A key binding passes the same arguments every time, so it can't give each
  new tab its own id. That is why the key opens the mod as a 1×1 overlay that
  makes the tab and closes itself, instead of calling `tab.new` directly.
- The text survives restarts because Herdr keeps a mod copy's `localStorage`
  in a file named from its props (`data/scratchpad/store-<hash>.json`), and the
  props (`{ id }`) are saved with the tab. Two tabs opened with the same props
  share one store. Keep the id unique.
- `close()` runs both when the tab closes and when Herdr quits, and it can't
  tell which. So it never deletes the text. A closed note's store file stays
  in `data/scratchpad/`: a few bytes, never shown, never pruned.
- On Linux and Windows, bind `ctrl-shift-n` instead of `cmd-shift-n`.
  `cmd-shift-n` isn't used by Herdr's default keys on macOS (`cmd-n` makes a
  space); check yours before adding it. Merging the key turns `keys.json` into
  your own file, so Herdr won't add its new default keys to it on upgrade.
- Herdr's `+` menu and tab bar can't list a mod without cloning `new-menu` and
  `tabs`, so this mod doesn't add itself there. See herdrdev/herdr-app#246
  and #247.

## Done when

- `herdr-app check ~/.config/herdr-app/mods/scratchpad` passes.
- `herdr-app do mod.open '{"name":"scratchpad"}'` (or `cmd-shift-n`) opens a new
  "Scratchpad" tab in the shown space, with no overlay left open
  (`herdr-app status` shows `"overlays": []`).
- Text typed into it is still there after quitting and reopening Herdr.
- A second `cmd-shift-n` opens a second, empty Scratchpad tab, and the first keeps
  its text.
- After closing a Scratchpad tab, the next `cmd-shift-n` opens an empty note,
  not the closed one's text.
- "Save as…" writes the note to the chosen file and renames the tab; `cmd-s`
  after an edit saves again, and refuses if the file was changed elsewhere.
