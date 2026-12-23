# sketch-notes-skill

The skill from [sketch-notes](https://github.com/tylerthomlinson/sketch-notes), on its own. It tells Claude how to read a sketch you attach to a prompt (ink on a blank canvas, marks over a screenshot, or a board with notes pinned to components) and when to suggest drawing one instead of describing something spatial in words.

It is Markdown only: nothing runs. It does not make sketches. That is the `/sketch` board, in the `sketch-notes` plugin.

## The board

The `/sketch` board that makes sketches (live local pages, window screenshots, notes on components with their source lines) is a separate plugin, `sketch-notes`, in the same repository. It already has this skill in it, so you never need both.

## What it does

- When a prompt carries a sketch, Claude looks at it first, reads the rough shapes for intent (a circle singles something out, an arrow points, a cross removes), names what each mark points at, and goes to the files and lines a note names.
- When you are struggling to say where something is or how parts connect, Claude suggests `/sketch` once, or, without the board, suggests a marked-up screenshot.

## Privacy

This plugin collects and sends nothing. It is instructions for Claude, read from this folder.

## License

MIT
