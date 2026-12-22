# Changelog

## Unreleased

## [3.4.1](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts@3.4.0...nuxt-charts@3.4.1) (2026-12-22)

Maintenance release: refreshed build tooling, checked against current Nuxt and Vue. Nothing to change when upgrading.

### Bug Fixes

- **StatusTrackerChart:** the container ref is shallow, so the component type-checks against current Vue and `vue-tsc` typings.

### Maintenance

- **Security updates** to the development and build toolchain (Nuxt 4.7, Vite, Vitest, happy-dom 21 and their dependencies). The advisories were in tooling that is not part of the published package; its own dependency ranges are unchanged.

## [3.4.0](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts@3.3.0...nuxt-charts@3.4.0) (2026-12-05)

Charts render on the server, and the package stands on its own in plain Vue.

### Upgrading

- Charts are no longer client-only under the Nuxt module. Remove `<ClientOnly>` wrappers you added for them; keep one around a chart you want out of the HTML. `DataChart` and `MetricChart` stay client-only.
- `BarChart` `yAxis` is optional and defaults to the `categories` keys.

### Features

- **Server rendering:** every chart ships its SVG (axes, series, legend) in the server HTML and hydrates without a mismatch. `initialWidth` sets the width the server draws at (default 640).
- **`UChart`-compatible props:** `index` and the array form of `categories` on `AreaChart`, `LineChart`, `BarChart` and `DonutChart`.
- **Standalone styling:** `MetricChart` is fully styled by `components.css` without Nuxt UI or Tailwind.
- **`BarChart` line series:** `curveType` and `lineWidth` props, and `categories[key].dashArray` now dashes a `type: "line"` series ([#178](https://github.com/dennisadriaans/vue-chrts/pull/178)). `type: "line"` is no longer a preview.

## [3.3.0](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts@3.2.0...nuxt-charts@3.3.0) (2026-11-17)

Restores the v2 DonutChart `radius` and `arcWidth: 0` behaviour, and lets long category labels fit on horizontal bar charts.

### Upgrading

- **DonutChart `radius` rounds segment corners again**, as in v2 ([#169](https://github.com/dennisadriaans/vue-chrts/issues/169)). In 3.0–3.2 it set the outer radius in pixels, which silently dropped the rounding for anyone upgrading from v2. The ring now always auto-fits its container: size it with `height` and `arcWidth`. Without `height` the chart is 200px tall (it was `radius * 2`). `cornerRadius` still works and wins over `radius`.
- **`arcWidth: 0` renders a filled pie** again, as in v2. In 3.0–3.2 it rendered nothing.

### Features

- **BarChart `categoryAxisWidth`** ([#172](https://github.com/dennisadriaans/vue-chrts/pull/172), [#171](https://github.com/dennisadriaans/vue-chrts/issues/171)): on a horizontal bar chart, set the category axis to a pixel width, or to `"auto"` to size it from its labels so long names stay on one line, as in v2. Unset keeps the 72px default. It has no effect on vertical charts.

  ```vue
  <BarChart orientation="horizontal" category-axis-width="auto" ... />
  ```

### Bug Fixes

- **DonutChart:** `radius` and `arcWidth: 0` work as in v2 ([#170](https://github.com/dennisadriaans/vue-chrts/pull/170)).
- **Tooltips:** the indicator dot for pattern and gradient series shows the series colour instead of an empty swatch ([#168](https://github.com/dennisadriaans/vue-chrts/pull/168)).

## [3.2.0](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts@3.1.0...nuxt-charts@3.2.0) (2026-11-02)

Nuxt UI-native styling: charts now theme, merge classes and pick colours exactly like Nuxt UI's own `UChart`, and sit next to it seamlessly.

### Upgrading

Nothing breaks: existing colour overrides keep working, and the new tokens are the recommended path.

- The default series palette is Nuxt UI's chart palette, `--ui-chart-1` … `--ui-chart-6` (the one `UChart` uses), instead of Nuxt UI's semantic colours (`primary`, `secondary`, `success`, `info`, `warning`, `error`). Series past the sixth repeat the palette, lighter each round. To keep the old colours, set `--chart-color-0` … `--chart-color-5` to those tokens (see the README).
- `--chart-color-0` … `--chart-color-7` are deprecated but still win when set. Prefer `--ui-chart-N` (with Nuxt UI) or `--vc-series-N` (without), or pass `colors` per chart.
- `theme.colors` is deprecated in favour of the `colors` prop, and still overrides only the slots it lists.
- Chart CSS is injected before your stylesheet, so Tailwind utilities now override it. Unlayered CSS wins as before.

### Features

- **Nuxt UI theming** ([#164](https://github.com/dennisadriaans/vue-chrts/pull/164)): every chart has a Nuxt UI component theme with a `ui` prop and `class`, merged with tailwind-merge by Nuxt UI's own `tv`. Rendered elements carry `data-slot`, and the slot names and defaults match `UChart` / `UTooltip`. Theme-wide overrides go in `app.config.ts` under `nuxtCharts.chart` (all charts) or `nuxtCharts.<component>`, and your `ui.chart` slots are inherited, so one override styles both. Zero config: the module registers its theme classes with Nuxt UI's Tailwind setup.
- **`colors` prop** on every chart, as on `UChart`. It accepts Nuxt UI colour names (`primary`, `success`, `neutral`, …) or any CSS colour, and so does a category's `color`.
- **HeatmapChart** ([#163](https://github.com/dennisadriaans/vue-chrts/pull/163)): pivots long-format rows into a binned colour grid. It server-renders and offers arrow-key navigation and a `cell-click` event.
- **BarChart** ([#160](https://github.com/dennisadriaans/vue-chrts/pull/160), [#162](https://github.com/dennisadriaans/vue-chrts/pull/162)):
  - Tooltips format each value with its series' axis `formatter`.
  - A category with `type: "line"` draws as a line over the bars (preview API).
  - A category's own `variant` overrides the chart's.
  - New `hatched-outline` variant.
- **Line and area charts:** `categories[key].dashArray` dashes a single series, for example a previous period beside the current one.
- **Background pattern:** anchored to the plot area (`backgroundArea`), with an edge fade (`backgroundFade`).
- **Maps:** `activeArea`, `areaOpacity` and `panPadding`.
- **Globe** ([#166](https://github.com/dennisadriaans/vue-chrts/pull/166)): an orthographic TopoJSONMap turns with `rotate`, drags to rotate (`rotateOnDrag`), spins with `autoRotate` and emits `rotate`. The globe fits the sphere, so turning it never rescales. Maps also expose `panBy`, and `zoomOnScroll: "modifier"` zooms only while ⌘ or Ctrl is held.
- **MetricChart:**
  - Now registered as a component.
  - New Nuxt UI-styled card chrome.
  - Fix: the range picker renders again.
- **`nuxt-charts/components`** exports the charts (and `theme.css` / `components.css`) for hosts without the Nuxt module, such as Storybook and Vitest. `configureCharts` opts those hosts into Nuxt UI styling.

### Bug Fixes

- Polar charts size themselves around their legend.

## [3.1.0](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts@3.0.0...nuxt-charts@3.1.0) (2026-10-02)

- Add DottedMap and TopoJSONMap with built-in geography, zoom, pins, routes, and heatmaps.
- Add spec-driven DataChart and metric analytics.
- Improve y-axis sizing.

## [3.0.0](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts@3.0.0-beta.4...nuxt-charts@3.0.0) (2026-09-11)

### Features

* **nuxt-charts:** integrate Nuxt UI theme tokens ([fbcb9e8](https://github.com/dennisadriaans/vue-chrts/commit/fbcb9e8573b4ce10ada723fb045fb265815b2c8d))

## [3.0.0-beta.4](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts@3.0.0-beta.3...nuxt-charts@3.0.0-beta.4) (2026-09-04)

### Features

* **nuxt-charts-next:** harden chart data handling ([b7850de](https://github.com/dennisadriaans/vue-chrts/commit/b7850de0e6d77d5d3e88a8b3017a2c63a89a473b))

## [3.0.0-beta.3](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts@3.0.0-beta.2...nuxt-charts@3.0.0-beta.3) (2026-09-03)

### Features

* **nuxt-charts-next:** bubble chart loading skeleton, grid controls and cleanup ([2d7e135](https://github.com/dennisadriaans/vue-chrts/commit/2d7e1357cb21c0f83540f742322b739ec8b88d6b))
* **nuxt-charts-next:** add style variants for fills, strokes, dots and chrome ([#148](https://github.com/dennisadriaans/vue-chrts/issues/148)) ([26ffe37](https://github.com/dennisadriaans/vue-chrts/commit/26ffe374165417fdcbf667b45a065d6b39212533))
* **charts:** auto-fit funnel labels and expose theme tokens ([9139f61](https://github.com/dennisadriaans/vue-chrts/commit/9139f619d7359d83e216b9eb0f860a05c8699c2f))
* **charts:** keep polar charts centred when a legend is present ([2c10946](https://github.com/dennisadriaans/vue-chrts/commit/2c10946dd6754cff389b77cc45fc265bd99025d1))
* **charts:** add a tooltip slot on cartesian charts ([af43308](https://github.com/dennisadriaans/vue-chrts/commit/af4330809ab9561bb05ac2310d87934b9bc76b1c))
* **charts:** space category ticks evenly for xNumTicks ([4bfb15b](https://github.com/dennisadriaans/vue-chrts/commit/4bfb15b13903d9380e04d9e8bc66ab730b74c54d))

### Bug Fixes

* **charts:** honour --vc-legend-inset on the status tracker legend ([0f6d711](https://github.com/dennisadriaans/vue-chrts/commit/0f6d71134bc1818476ab5fa30217f503d5f33e50))
* **charts:** make bubble tooltips and hover target a single series ([ca528d3](https://github.com/dennisadriaans/vue-chrts/commit/ca528d36d8edfe8c19fce6bb744a618ee5f351e6))

## [3.0.0-beta.2](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts@3.0.0-beta.1...nuxt-charts@3.0.0-beta.2) (2026-08-28)

### Bug Fixes

* **test:** use type-only import for VueWrapper ([bbf2c5c](https://github.com/dennisadriaans/vue-chrts/commit/bbf2c5c755da8fbd1ea4d8f51ec024816a57c900))

## [3.0.0-beta.1](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts@3.0.0-beta.0...nuxt-charts@3.0.0-beta.1) (2026-08-14)

### Bug Fixes

* support Nuxt UI/shadcn-vue color tokens, avoid custom-container remount loop ([f3051a6](https://github.com/dennisadriaans/vue-chrts/commit/f3051a604d039c913568bfc24bec0b47daf3b78d))

## [3.0.0-beta.0](https://github.com/dennisadriaans/vue-chrts/compare/v2.2.0...nuxt-charts@3.0.0-beta.0) (2026-08-14)

First public beta of nuxt-charts v3. The package published as the experimental
`nuxt-charts-next` is now **`nuxt-charts@3`**; v2 continues as `nuxt-charts-legacy`.

### Major

- **Engine swap:** Unovis / `vue-chrts` → [vccs](https://vue-charts.com) (Recharts-style Vue port). The Nuxt module is now standalone — no Unovis peer dependencies.

### Added

- `RadarChart`, `RadialBarChart`, `FunnelChart`, `CandlestickChart`, `StatusTrackerChart`
- **Multiple y-axes** for cartesian charts (`LineChart`, `AreaChart`, `BarChart`).
  Give a category a `yAxis` id and describe each axis in the new `yAxes` prop to
  plot series with different units on independent scales (#134).
- Area dither fills, bar cube shapes, richer theming tokens
- `referenceLines`, `syncId`, explicit tick helpers

### Removed (vs v2)

- `GanttChart`, `DagreGraph`, `TopoJSONMap`, `DottedMap` (no vccs equivalent yet)
- `DualChart` (planned v3.1), `SankeyChart` (deferred)

### Fixed

- `BubbleChart` accepts v2 function accessors, the module resolves `vue-chrts`
  types under pnpm isolation, and Sparkline / Stat Tile docs render again (#138).

### Migrate

```bash
pnpm add nuxt-charts@beta
```

```ts
export default defineNuxtConfig({
  modules: ["nuxt-charts"],
})
```

Most templates using Area/Bar/Line/Donut/Bubble keep working unchanged.
