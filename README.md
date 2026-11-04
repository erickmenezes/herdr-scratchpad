# Scratchpad

A [Herdr](https://herdr.dev) mod: press `cmd-shift-n` for a new **Scratchpad** tab,
an empty plain-text note, like Zed's scratch buffers. Each tab keeps its own
text, even across a Herdr restart or update. Close the tab to throw the note
away. There are no files to manage.

![Scratchpad](preview.png)

## Install

Give your agent this line:

```
Add the Herdr mod at github.com/erickmenezes/herdr-scratchpad
```

Or copy `mods/scratchpad/` into `~/.config/herdr-app/mods/` and add the key from
`keys.json` to yours (`ctrl-shift-n` on Linux and Windows).

What it touches: only Herdr's own storage for the mod. It runs no programs and
reaches no network.

## License

Apache-2.0.
