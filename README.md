# Bridge Keeper

A turn-based strategy game about keeping a region's bridges and roads standing.

Every bridge in the region ages on its own. A simulation engine models deterioration
(corrosion, cracking, wear) with formulas from published engineering literature.
Each turn is one quarter of a year: you decide what to inspect, what to repair, what to
rebuild, and what to leave alone, with a limited budget and a small inspection crew.
Repair works are played back in 3D with crews, equipment and lane closures, and the
traffic impact of each choice is simulated.

![Overview](images/overview.jpg)

## How it is built

- **Simulation engine** (Python): deterioration, repair work and traffic.
  All game outcomes come from the engine; the screens only replay its results.
- **Web 3D client** (Three.js + Vite): map, bridge views and construction playback.
- **Procedural geometry** (Blender, headless): bridge models generated from parameters.
- **Landscape renders** (Unreal Engine 5): seasons, weather and lighting.
- **In-game AI advisor** (LLM): explains the situation and suggests options.
  The engine stays the judge; the advisor only talks.

The project is developed with AI coding agents.

## Screens

| Autumn | Winter | Night |
|---|---|---|
| ![Autumn](images/autumn.jpg) | ![Winter](images/winter.jpg) | ![Night](images/night.jpg) |

## Status

Personal project, in active development (December 2026).

The source code is private because it uses cost data that cannot be shared publicly.
The bridge and the landscape shown here are fictional.

## Credits

Environment assets from [Poly Haven](https://polyhaven.com) (CC0). Renders made with Unreal Engine 5.

---

교량을 관리하는 턴제 전략 게임 「브릿지 키퍼」를 만들고 있습니다. 소스는 비공개 자료를 써서 공개하지 않습니다.
