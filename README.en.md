<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

<a href="https://virtuanista.github.io/parkour-template/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/hero-oscuro.webp">
    <img src="docs/hero-claro.webp" width="100%" alt="Screenshot of Parkour Template running in the browser">
  </picture>
</a>

<div align="center">

# Parkour Template

**Your parkour game starts here: an open third-person template for the browser.**

[![Play](https://img.shields.io/badge/Play-in_the_browser-2ea44f?style=flat-square)](https://virtuanista.github.io/parkour-template/)
[![MIT License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
![three.js](https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white)

</div>

An original project ready for anyone to use in full: code, level, mannequin, animation, interface and tests. You can copy, modify and publish it, including for commercial purposes, as long as you keep the MIT license notice.

## Play

Go to **[virtuanista.github.io/parkour-template](https://virtuanista.github.io/parkour-template/)**. There is nothing to install. The interface is in Spanish.

To start your own game, click **[Use this template](https://github.com/virtuanista/parkour-template/generate)** or clone the repository (see [Run locally](#run-locally)).

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/capturas/menu.png" width="100%" alt="Start screen"><br><sub>Start screen</sub></td>
    <td width="50%" align="center"><img src="docs/capturas/wallrun.png" width="100%" alt="Wall run in the A/B comparison"><br><sub>Wall run in the A/B comparison</sub></td>
  </tr>
</table>

## Controls

| Action | Keyboard and mouse | Gamepad | Touch |
| --- | --- | --- | --- |
| Move | WASD or arrow keys | Left stick | Drag on the left half |
| Camera | Mouse (click to capture the pointer) | Right stick | Drag on the right half |
| Sprint | Shift | RT or click the left stick | Drag further |
| Jump, vault, mantle | Space | A | *Saltar* button |
| Crouch and slide | C or Ctrl | B | *Agachar* button |
| Restart the run | R | | |
| Back to the menu | Tab | | |

## Features

| Mechanic | How to trigger it | How it works |
| --- | --- | --- |
| Run and sprint | WASD, Shift | Configurable acceleration and friction |
| Jump | Space | Grace period after leaving an edge (coyote time) and early press (buffer) |
| Vault | Space, or automatic in B | Obstacles 0.45 to 1.25 m high and up to 1.1 m deep |
| Mantle | Space, or automatic in B | Platforms up to 2 m with room to stand up |
| Ledge | Jump toward it | Grab, shimmy sideways, climb up or let go |
| Wall run | Jump next to a wall at over 4 m/s | Up to 1.3 s with reduced gravity |
| Wall jump | Space on the wall | Outward push |
| Slide | C at over 4.3 m/s | Low body; does not stand up if there is a ceiling |
| Roll | Land fast while moving | Keeps your speed; without it, a hard landing |
| Respawn | Fall into the void | Returns to the last checkpoint |

- **Two control variants**: A, manual, and B, fluid. 50/50 split, `?variant=A|B` to force one and `?mode=ab` to compare them.
- **Camera** with collision, and keyboard, mouse, gamepad and touch controls.

## How it works

- **Deterministic simulation** at 60 Hz, separate from rendering.
- **Environment detection** with traces: height, depth, clearance and landing ground.
- **Procedural animation** with two-bone IK: the hands reach for the actual edge.
- **Tests**: unit, A/B with 200 simulated runs per variant and E2E in Chrome, with CI and deployment to GitHub Pages.

| To change | File |
| --- | --- |
| Speeds, heights and timings | `src/core/config.ts` |
| The level | `src/core/level.ts` |
| States and moves | `src/core/character.ts` |
| Character and animation | `src/view/rig.ts` |
| Lights, colors and camera | `src/view/stage.ts` |
| Menu and interface | `index.html`, `src/style.css` |

**Limitations:** collisions with straight boxes, no ramps or meshes; no multiplayer. The A/B uses bots, so it is no substitute for real players. Gamepad and touch have not yet been tested on physical devices.

## Run locally

You need [Node.js](https://nodejs.org) 24 (the version used by CI and deployment).

```sh
git clone https://github.com/virtuanista/parkour-template.git
cd parkour-template
npm install
npm run dev
```

| Command | What for |
| --- | --- |
| `npm run check` | Types, build and all the tests (E2E uses Chrome) |
| `npm test` | Unit and A/B tests |
| `npm run ab` | Detailed A/B results |
| `npm run preview` | View the build at `localhost:4173` |

## Credits and license

Original code, level and art under the [MIT](LICENSE) license, with mechanics common to the genre. three.js (MIT) belongs to its authors. No code or assets from other games or engines.

---

<div align="center">

Made by [Pepe Alvar](https://github.com/virtuanista)

</div>
