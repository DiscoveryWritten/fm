# FM developer docs

Notes written on a return visit to the codebase, 2026-09. Everything here was
checked against the code as of `f817dd3` (the salvage merge). Where a claim was
confirmed by running the app in a browser, it says so.

| Doc | What it answers |
| -- | -- |
| [architecture.md](architecture.md) | How the app boots, how the three displays draw, how state and saves work, the full event catalog |
| [editor.md](editor.md) | The DEV screen: editing game files in place with live reload, dev mode, and touch |
| [games.md](games.md) | What a game folder is, `game.txt`, building a chosen game, moving a game into its own repo as a submodule, and where runtime content sources plug in |
| [file-formats.md](file-formats.md) | The exact grammar of every hand-edited text file in a game, including the gotchas the regexes impose |
| [weather-zones.md](weather-zones.md) | How overlay zones are loaded, chosen, rolled and drawn, and why nesting order is not reliably honored |
| [testing.md](testing.md) | How to run the tests, what they cover, and how to use them when changing things |
| [deployment.md](deployment.md) | What it takes to host the build on Cloudflare Pages |

Studies live apart from these docs, in the notes workshop mounted at `notes/`
(the `fm` branch of DiscoveryWritten/notes, which is private):
`notes/fm/study/` holds the known issues, the editor's hard parts, and the
offline groundwork. Experiments go in `notes/fm/lab/`. Notes about another repo go in a root
folder named after that repo, on the same branch; `notes/CONVENTIONS.md` has the rules. Run
`git submodule update --init notes` after cloning to fetch it.

## One-screen mental model

- **Static SPA, no backend.** Vite + React 18. `yarn build` produces `dist/`,
  which is `index.html`, the JS bundles, a verbatim copy of `public/` (engine assets), and the game's folder under `game/`.
- **The game is data.** A game is a folder of text files (`games/fm/`, see
  [games.md](games.md)). At runtime the engine reads them through
  `readText()` in `src/content.js` and parses them with regexes. The
  creator's edits are kept in the browser in front of the deployed files
  ([editor.md](editor.md)); the deployed files are never written.
- **Three independent "calculator screens"** (status, world, menu), each with
  its own keymap, are drawn as stacks of transparent character grids. See
  [architecture.md § Rendering](architecture.md#rendering-the-buffer-stack).
- **`window` is the message bus.** Almost every game action is a
  `CustomEvent` dispatched on `window` and caught by whichever hook cares.
  Anything that can dispatch an event (including the DevTools console) can
  drive the game.
- **State is `useState` plus localStorage.** Every hook that wants
  persistence calls `useSave({...})`, which listens for `Save` and `load`
  events and reads/writes `localStorage["<slot>/<key>"]`.
- **The ML classifier is dormant.** `src/worker.js` plus a 26 MB ONNX model are
  in the repo and the build, but `useAnalyzer` is commented out in `App.jsx`.
