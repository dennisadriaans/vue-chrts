# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [2.2.5](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts-legacy@2.2.4...nuxt-charts-legacy@2.2.5) (2026-12-05)

Published to npm as **`nuxt-charts@2.2.5`** under the `legacy` dist-tag. `latest` stays on v3.

```sh
npm i nuxt-charts@legacy
```

### Bug Fixes

* **deps:** `vue-chrts` 2.2.5: `DottedMap` works without Nuxt UI's `--ui-text` variable ([#179](https://github.com/dennisadriaans/vue-chrts/pull/179)) ([8cf01ec](https://github.com/dennisadriaans/vue-chrts/commit/8cf01ec1b2649033b5fdf51de2b42a745bc9f098))

## [2.2.4](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts-legacy@2.2.3...nuxt-charts-legacy@2.2.4) (2026-11-17)

Fix for the legacy v2 module (Unovis), published to npm as **`nuxt-charts@2.2.4`** under the `legacy` dist-tag. `latest` stays on v3.

```sh
npm i nuxt-charts@legacy
```

Projects on `^2.x` get it on their next update.

### Bug Fixes

- **Bun:** `bun --bun nuxt build` no longer fails to resolve `vue-chrts/enums`. The module registered `vue-chrts` and `@unovis/vue` aliases that only took effect under Bun and bypassed those packages' exports maps. Bun and Node now build with the same config ([#173](https://github.com/dennisadriaans/vue-chrts/issues/173), [#176](https://github.com/dennisadriaans/vue-chrts/pull/176)).

### Dependencies

- `vue-chrts` 2.2.4: types resolve under `moduleResolution: "node16"`/`"nodenext"` ([#174](https://github.com/dennisadriaans/vue-chrts/issues/174)).

## [2.2.3](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts-legacy@2.2.2...nuxt-charts-legacy@2.2.3) (2026-09-11)

### Dependencies

* bump `vue-chrts` to 2.2.3 (`@unovis` ^1.7.0)

## [2.2.2](https://github.com/dennisadriaans/vue-chrts/compare/v2.2.1...nuxt-charts-legacy@2.2.2) (2026-09-11)

### Bug Fixes

* **legacy:** clear lint errors in playground ([1615e93](https://github.com/dennisadriaans/vue-chrts/commit/1615e93160dc7d28ddf2f07d6fd02ca415e1a53e))
* update meta data nuxt charts ([958c27d](https://github.com/dennisadriaans/vue-chrts/commit/958c27d6fdd5cb811183d1e2def71fb4a54b6924))
* clean up old files and prepare release script ([9dfac7d](https://github.com/dennisadriaans/vue-chrts/commit/9dfac7d2e0c31fa30a89f0f4a7fa28265252b9f0))

## [2.2.1](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts-v2.2.1-beta.0...nuxt-charts-v2.2.1) (2026-07-23)

## [2.2.1-beta.0](https://github.com/dennisadriaans/vue-chrts/compare/nuxt-charts-v2.1.5-test.0...nuxt-charts-v2.2.1-beta.0) (2026-07-23)


### Bug Fixes

* merge ([879b390](https://github.com/dennisadriaans/vue-chrts/commit/879b3905cd4c70bbc64912baeb4bbfd8efdbbd07))
* **nuxt-charts:** correct module meta name ([0deefcf](https://github.com/dennisadriaans/vue-chrts/commit/0deefcfadc87495e6fa3847b46f09967a2e6dff1))
* remove vue-charts from transpile ([#136](https://github.com/dennisadriaans/vue-chrts/issues/136)) ([474d534](https://github.com/dennisadriaans/vue-chrts/commit/474d534cf713ab0738a05d3fe4cf282e10a9c608))
