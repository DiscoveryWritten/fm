# The editor (DEV)

The first cut of editing a game from inside it, on a phone or a desktop. The
test it's built to pass: **can every file in the game be edited where it is,
and the change seen without starting over?** Today it can, as text. The hard parts this cut
stepped around are in the notes workshop (see the end of this page).

## What there is

### The DEV screen

A fourth screen, a numbered menu like MENU, with its own soft key on the
keypad (always there, the small one on the right). On a desktop, tick **DEV**
under the screens to show it. Like any screen, hold its key to pin it: DEV
pinned beside the pad while the world is up is the main way to work.

| Item | Does |
| -- | -- |
| **Dev mode** | Pauses saves (see below). Kept outside every save slot (`localStorage["meta:dev"]`). |
| **Here** | What's at the last spot you tapped on the map: the world file, an NPC's file, a world door's destination, the overlays covering it, and **Jump here**. In dev mode a tap brings this up by itself. |
| **Paint** | Pick a brush from the world's glyphs, then tap the map to paint (see below). |
| **Files** | Every game file, by folder. `*` marks a local edit. Choosing one opens it. |
| **Edited** | Just the files with a local edit. |
| **Import files** | Pick files from the device. Each lands on the game file with its name (or its path, when a whole folder is picked); anything else becomes a new file. Large or binary files are kept as they are, as Blobs. |
| **Last save** | Back to the last save (a `load` event). |
| **Go to start** | To `game.txt`'s Start (a `destination` event). |

Keys on a keyboard: `u`/`n` up and down, `y`/`b` a page, `o` to use, `x` to go
back. They only work while DEV is showing. On the keypad it's the donut, like
MENU.

### Editing

Choosing a file opens it as text over the calculator: **Save**, **Revert**
(drop the edit and go back to the deployed file), **Download**, **Close**.
Typing never reaches the game's keys.

A saved edit applies **live**. `edits.save()` dispatches
`Content.changed {path}`, and every loader that showed that file reads it
again:

| File | Reloaded by |
| -- | -- |
| the current world, any overlay | `useWorld` |
| an NPC (`interactions/…`) | `useLocation`, the NPCs on screen |
| `equipment/…` | `useSpriteLayers`, the worn sprites |
| `game.txt` | `main.jsx`, which re-renders `App` with the new stats and title |

Each one is a `useContentVersion(matches)` in that loader's effect
dependencies. A new loader opts in the same way.

### Painting the map

**Paint** lists what the world on screen can be painted with: open ground,
its declared sprites with their labels (`█ wall`, `| ~counter`), then any
other glyph its art uses. Choosing one makes it the brush (`>` marks it, and
the title shows it). While there's a brush, a tap on the map paints that
cell instead of pointing at it, in dev mode or not. **Undo** steps back one
paint at a time, and **Stop painting** puts the brush down. The rows stay
put either way, so nothing moves under the cursor.

Each paint is an ordinary local edit. It reads the world file as the game
would, changes that one character of the map art (`paintCell` in
`src/paint.js`), and saves it, so the world redraws at once. Everything else
in the file, including the spec lines and blank lines, is left exactly as
it was. Painting past the edge grows the map, padding with spaces. Quick
taps queue, so each lands on the result of the one before.

The world announces what it can be painted with in a `World.shown` event,
whenever it loads or changes.

### Where edits live

`src/edits.js` keeps them in **IndexedDB** (`fm-edits`), which holds far more
than localStorage and holds Blobs as they are. They're a content source in
front of the network (see [games.md](games.md#where-game-files-come-from-at-runtime)),
so the deployed files stay the clean defaults and an edit masks one until
it's reverted. Edits are not game state: saving and loading never touch them.
`/tests/` reads through them too, so it checks what you're actually playing,
including files that exist only as edits.

### Dev mode

While it's on, `Save` writes nothing, so an experiment (jumping somewhere,
giving yourself things) can't overwrite the game you're playing. **Last
save** goes back to where you were. Edits still save, since they're the work.

### Touch

`ScreenStack` turns a tap into `touch {screen, row, col}`: the cell, not the
thing drawn there, because a screen is a stack of transparent grids and the
coordinate is all there is to hit. Every screen names itself (`stats`,
`world`, `menu`, `dev`). The world turns its taps into
`World.touch {world, row, col, glyph, label, files}` with 1-based map
coordinates, using `filesAt()` in `src/world.js`. On the phone only the
screen in the main slot takes taps; the pinned one stays a button.

## Hard parts

What this cut stepped around on purpose (touching anything but the map, color, painting
more than one cell, big schemaless values, live reload's gaps, game state when jumping in,
getting edits out, offline and big files) is written up in the notes workshop:
`notes/fm/study/editor-hard-parts.md` and `notes/fm/study/offline.md`.
