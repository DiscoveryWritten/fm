# Deployment

## Current setup

- `.github/workflows/jekyll-gh-pages.yml` builds on pushes to `main` and
  publishes `dist/` to GitHub Pages. It checks out the submodules under
  `games/`, for games mounted from their own repos (see [games.md](games.md)),
  and skips `notes/`, which is private and not part of the build.
- `public/CNAME` pins the custom domain `fm.discoverywritten.com`.
- `vite.config.js` sets `base: '/'`.

## Cloudflare Pages

Build settings:

| Setting | Value |
| -- | -- |
| Build command | `yarn build` |
| Output directory | `dist` |
| Node | 20 or later (verified locally with 22) |

Things that matter:

1. **Remove the ONNX model from the output.** At 25.7 MiB it's over the
   25 MiB per-file limit, so the upload will fail as-is. It's unused at
   runtime, so the simplest fix is to move `public/models/` out of `public/`
   until the classifier comes back. When it does, host it on R2 or load it
   from the Hugging Face CDN (`env.allowLocalModels = false`) instead of
   bundling it.
2. **Hostname vs path mounting.** Assets and game files are served from the
   site root (`/assets/…`, `/game/…`), because `base: '/'`.
   - Mounted at the root of a hostname (e.g. a deep subdomain): works as-is.
   - Mounted under a path like `/state/city/fm/`: set `base` to that path.
     Game files follow automatically, because `gameUrl()` builds on
     `import.meta.env.BASE_URL`.
   - One game per deploy: build with `GAME=<folder>` (see
     [games.md](games.md)).
3. **`public/CNAME`** is harmless on Cloudflare (it's served as a static
   file), but it's GitHub-Pages-specific. Leave it or drop it depending on
   whether GitHub Pages stays live.
4. **The `notes/` submodule is private.** Pages clones submodules and has no
   access to it, so the clone fails. Before connecting the repo, either give
   Pages access to DiscoveryWritten/notes or build from a workflow that skips
   it, the way the GitHub Pages workflow does.
5. **Filenames with spaces** (`Terra Montans.txt`) are fetched URL-encoded
   (`%20`). Cloudflare serves them fine.

## Self-test page

The build has a second page, `dist/tests/index.html`, served at `/tests/`. It
runs the portable checks against the deployed text files (see
[testing.md](testing.md)). It's about 22 KB, and the game never loads it.

## Offline

There's no service worker yet. The groundwork for one is in the notes workshop,
`notes/study/fm/offline.md`.
