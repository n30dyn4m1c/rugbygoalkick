# AGENTS.md

Instructions for coding agents working in this repository.

## Project

- A 3D rugby league goal-kicking game that runs in the browser, built with Three.js and Vite.
- It plays on phones and desktops, installs as a PWA and works offline.
- Plain JavaScript (ES modules). `index.html` holds the HUD and menu markup; `src/main.js` starts everything.

## Commands

CI uses Node 22.

```bash
npm install             # install dependencies (CI uses npm ci)
npm run dev             # dev server, http://localhost:5173
npm test                # Vitest unit tests
npm run test:watch      # Vitest in watch mode
npm run build           # production build to dist/
npm run preview         # serve dist/, http://localhost:4173
npm run smoke           # Playwright: real touch and keyboard input checks
npm run screenshots     # Playwright: screenshots at 3 sizes, into screenshots/
npm run check:offline   # run after build: service worker and offline play
npm run lookdev         # Playwright: look presets and a relative performance probe
npm run icons           # re-render public/icons/*.png from icon.svg
python3 scripts/contact-sheet.py   # tile screenshots/ into one sheet per size (needs Pillow)
```

- There is no lint or format script.
- Playwright scripts need Chromium. If it is missing, run `npx playwright install chromium` once.

## How work is done

- Work on a branch and open a pull request into `main`.
- A push to `main` deploys to GitHub Pages (`.github/workflows/deploy.yml`). Merging is releasing.
- The workflow runs `npm test` and `npm run build`. It does not run on pull requests, so run the checks yourself.
- Pages serves the game from `/<repo>/`, set through `BASE_PATH`. Keep asset paths working under a sub-path.

## Before work counts as done

- `npm test` and `npm run build` pass.
- Input, game flow or UI changes: `npm run smoke` passes.
- Visual or layout changes: `npm run screenshots` finishes cleanly, and you have looked at the images.
- PWA, asset or build config changes: `npm run check:offline` passes after a build.

## Code rules

- `physics/`, `modes/`, `game/round.js`, `game/meter.js`, `core/rng.js`, `core/clock.js` and `settings/storage.js` must not import three.js or touch the DOM. Unit tests run them in Node.
- `src/config.js` is the single source of truth for dimensions, physics and tuning constants.
- **One simulation:** the aim preview and the real kick both use `simulate()`. The kick is simulated once at contact and played back sample by sample. No hidden randomness in the flight.
- Gameplay timing uses the game clock and fixed step, never `setTimeout`.
- Mode rules are data in `src/modes/modes.js`.
- World meshes carry `userData.role`; presets in `world/lookdev.js` assign one material per role. Restyle there, not in the builders.
- Preset B (floodlit night) is the game's look. A and C are comparison prototypes (`?look=A|C`).
- UI colour tokens live on `:root` in `style.css`.

## Coordinates and aim

- Goal line at `z = GOALPOST_Z` (-50). The kicker faces -Z; +X is to the kicker's right.
- Aim is a yaw: 0 is straight downfield, positive is right, clamped to ±85°.
- Wind is an air velocity `{x, z}`: the direction it pushes the ball.

## Player-facing rules

- Art, textures, sound and music are generated in code. Do not add image, model or audio files to the game (PWA icons are the exception).
- Keep art and music original and team names fictional. Pattern boards are abstract geometric bands, not copies of a specific motif.
- Nothing is shown by colour alone.
- Every meaningful sound has a visual twin.
- Reduced motion (setting or `prefers-reduced-motion`) removes camera shake and travel animations.
- Every text size token multiplies `--ui-scale`.
- Phase changes are announced to screen readers through `hud.announce`, in the same words as the HUD.
- Menus must work with keyboard, gamepad and screen reader.

## Pitfalls

- `window.__game` (see `src/main.js`) exists only in dev builds. The smoke, screenshot and lookdev scripts depend on it.
- The smoke and offline scripts find buttons by their visible names and ids. Update the scripts when you rename them.
- Playwright scripts use software WebGL. Their frame rates say nothing about real devices.
- In smoke tests, wait on game time, not wall time: software GL frames are slow.
- `roundAtDifficulty` draws four random values in a fixed order, so a seed stays comparable across difficulty settings. Keep it that way.
- Daily kicks are seeded from the local date. The difficulty setting still scales them.
- Tuning targets are asserted in `test/simulate.test.js`. Changing physics constants can break them.
- `npm run icons` overwrites the committed PNGs.
- `screenshots/` is ignored by git. The README images in `docs/screenshots/` are committed.

## Do not touch

- `dist/` and `node_modules/` are generated.

## Docs

- [docs/DECISIONS.md](docs/DECISIONS.md): what Neo has decided. Read it before starting, and add an entry when Neo makes a decision.
- [README.md](README.md): features, controls, modes, settings.
- [REVAMP_PROMPT.md](REVAMP_PROMPT.md) and [docs/REVAMP_PLAN.md](docs/REVAMP_PLAN.md): the brief and plan for the finished revamp. Background, not current rules.
- [docs/UX_BENCHMARK_REVIEW.md](docs/UX_BENCHMARK_REVIEW.md): UI/UX review against other kicking games.
