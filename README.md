# Retro Assassin

Retro Assassin is a single-player, top-down cyberpunk stealth game for desktop and mobile browsers. Move through campaign sectors, avoid guard sight lines and laser traps, use gadgets, and continue in an endlessly generated mode.

## Features

- Campaign levels with patrols, hazards, and boss encounters
- Endless sectors with generated layouts
- Gadgets, upgrades, and persistent player progress
- Desktop keyboard controls and a touch joystick for mobile
- Installable Progressive Web App with offline support after the first visit

Player progress is stored in the current browser. There is no account system, online leaderboard, or backend service.

## Run locally

Requirements: Bun 1.x and Node.js 20.19 or later.

```sh
bun install --frozen-lockfile
bun run dev
```

Use WASD or the arrow keys to move on desktop; Space performs the primary strike. On mobile, use the on-screen joystick and controls.

## Checks

```sh
bun run lint
bun run build
```

GitHub Actions runs type checking and a production build on pushes and pull requests to `main`. The project does not currently include a separate automated test suite.

## License and assets

Application source code is licensed under MIT; see [LICENSE](LICENSE). Bundled game icons and PWA artwork are excluded because their creation and license provenance are not recorded in the repository. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) before redistributing those assets.
