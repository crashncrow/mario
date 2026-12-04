# It's Me, Mario!

A browser platformer inspired by the NES Super Mario Bros., built with Next.js, React and Tailwind CSS.

## Features

- Worlds 1-1 and 1-2, plus a bonus area for 1-1
- Goombas, Koopas and Buzzy Beetles
- Coins, mushrooms, fire flowers and stars
- Keyboard and touch controls

Levels 1-3 through 8-4 are placeholders that reuse the 1-1 layout.

## Getting started

Requires Node.js 22 or later.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Left / Right arrows | `<` / `>` |
| Jump | Space | Jump |
| Down | Down arrow | Down |
| Pause | P or Esc | |

Touch buttons appear on touch devices and on windows narrower than 768px.

## Debug mode

```bash
cp .env.local.example .env.local
```

Set `NEXT_PUBLIC_DEBUG=1` in `.env.local` and restart the dev server.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint (`lint:fix` fixes what it can) |
| `npm test` | Run the tests once (`test:watch` reruns on changes) |

CI runs lint, tests and build on every push and pull request.

## Project structure

| Path | Contents |
| --- | --- |
| `pages/` | Next.js entry points |
| `components/` | Characters, enemies, items, world and UI |
| `contexts/` | Motion (per-frame) and session (HUD, game flow) state |
| `hooks/` | Game loop, input, physics and camera |
| `libs/` | Level data, collision and other game logic |
| `art/` | Reference images |

## License

The code is under the [MIT License](LICENSE). This is an unofficial fan project, not affiliated with Nintendo. Nintendo owns Super Mario Bros., its characters and its artwork. The MIT License does not cover them.
