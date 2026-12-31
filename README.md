# Phaser Cookbook — build touch-friendly browser-game scenes and interactions

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs</strong><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **Phaser cookbook** for browser-game scenes, sprites, input, and asset pipelines. Patterns target small, touch-friendly web games and quest-style experiences. Examples should be runnable, version-aware, and honest about what has and has not been tested.

## Status

**Status:** Active, public — first scene example and static contract tests added. The pattern list distinguishes implemented content from planned work.

**What this repository is:** Phaser patterns for scene lifecycle, interaction, animation, and web asset delivery.

**What it contributes:** Part of the ZQM Labs game-development portfolio. It complements ZQM Computing's geospatial cookbook series by focusing on the playable client, input, and rendering.

**Quality bar:** Keep examples minimal, include keyboard and touch paths where applicable, provide DOM-level instructions/status for canvas interactions, and test the contract. A deterministic runtime harness exercises input/state behavior in Node.js; it does not replace a real browser/device smoke test.

## Who this is for

Web game developers building playable browser games, especially map-based and quest-style games.

## Prerequisites

- Node.js 20+ for example contract tests
- Python 3 or another static file server for the first-scene example
- Phaser 3.90.0 CDN access for the demo; production projects should use a reviewed, pinned local dependency and their normal content-security policy

## Quickstart

From the repository root:

```sh
python -m http.server 8000
```

Open `http://localhost:8000/examples/01-scene-setup/`. Click or tap the game area, or press Enter or Space. For static contract checks:

```sh
cd examples/01-scene-setup
npm test
```

## Examples / Patterns

### 01 — First playable scene (implemented)

[Open the example](examples/01-scene-setup/). Includes one scene, responsive canvas scaling, pointer/touch and keyboard activation, DOM live status, a library-load failure message, and static contract tests.

### 02 — Sprite animation (planned)

Sprite sheets, animation definitions, and frame control from WebP/PNG atlases.

### 03 — Mobile input (planned)

Touch and mouse input that remains usable across phone and desktop viewports.

### 04 — Asset pipeline (planned)

Asset loading, caching, versioning, and reproducible web delivery.

## Repository layout

```text
phaser-cookbook/
├── .github/workflows/examples.yml
├── examples/
│   └── 01-scene-setup/
│       ├── index.html
│       ├── game.js
│       ├── style.css
│       ├── package.json
│       ├── scene-contract.test.mjs
│       ├── runtime-contract.test.mjs
│       └── README.md
├── README.md
└── LICENSE
```

## Engineering principles

- Separate boot/preload/create responsibilities as examples grow.
- Provide keyboard alternatives to pointer-only interactions.
- Keep instructions and important state available in the DOM, not only on the canvas.
- Pin dependency versions and explain CDN versus bundled dependency trade-offs.
- Keep client state separate from authoritative purchase, entitlement, or score decisions.
- Clearly distinguish static contract checks from browser-level rendering validation.

## Roadmap

1. Add a sprite-animation example with a generated/test fixture atlas.
2. Add a shared input abstraction and viewport-focused tests.
3. Add a cache/versioning recipe for game assets and offline updates.
4. Expand browser smoke coverage when a stable browser test environment is available.

## Validation

The `examples.yml` workflow runs Node.js 20 contract tests in `examples/01-scene-setup`. The tests cover the example's static/runtime state contract; they do not launch a real browser, validate rendering across devices, measure touch targets on physical hardware, or test production CDN/CSP behavior. The repository's own quality bar requires keyboard/touch alternatives and DOM-visible instructions/state; keep those separate from canvas-only assertions.

## Coordinate reference systems and spatial semantics

The first Phaser scene is a browser-game scene and does not process geographic coordinates. No CRS/SRID or geospatial units apply. If a future example uses real-world maps or geofences, keep geographic coordinates separate from screen pixels and game-world coordinates, and document CRS, axis order, units, projection, and precision at each conversion boundary.

## Data provenance and licensing

The first scene uses a Phaser 3.90.0 CDN dependency for the demo and no authoritative geographic dataset. Keep CDN/library licensing and version provenance explicit; production projects should use a reviewed, pinned local dependency and their own content-security policy as the existing prerequisite states. Any art/audio fixtures should record origin, license, and modification history. Repository code is MIT-licensed; Phaser and external assets retain their own terms.

## Performance and operational limits

The current contract tests do not benchmark frame rate, asset loading, memory, mobile GPU behavior, or large scene performance. The browser example's CDN path is suitable for demonstration, not a deployment recommendation. Profile representative devices and network conditions before claiming smoothness or offline behavior. Planned animation, input, and asset-pipeline patterns remain planned until implemented and tested.

## Security

Do not put secrets, purchase state, entitlements, or trusted scores in browser code. Treat all client-side input and state as user-controlled; authoritative purchase, entitlement, and score decisions belong on a trusted server. Review CDN dependencies, pin production assets, and set a content-security policy appropriate to the chosen delivery path. Keep important instructions and state available in the DOM, not only on the canvas.

## Relationships

- **Quest content format:** [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) defines quest-pack format and authoring tools; a passing pack validator does not prove player compatibility.
- **Player runtime:** [quest-player](https://github.com/ZQM-Labs/quest-player) is the browser player application; this cookbook is an independent Phaser learning resource, not a dependency of that player.
- **Game map content:** [Tiled cookbook](https://github.com/ZQM-Labs/tiled-cookbook) documents map authoring; no Phaser importer is established here.

## Maintenance

Maintained independently by ZQM Labs. The first-scene demo targets Phaser 3.90.0 via CDN and Node.js 20 for contract tests. Recheck the CDN version and browser behavior before updating examples. The remaining sprite-animation, mobile-input, and asset-pipeline patterns are planned, not implemented.

## Contributing

Each pattern should include a runnable example, exact test commands, tested versions, known limitations, and keyboard/touch considerations. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Phaser and external assets retain their own terms.


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
