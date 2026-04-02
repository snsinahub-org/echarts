# Repository Analysis Report: snsinahub-org/echarts

> **Analysis Date:** 2026-04-02  
> **Repository:** [snsinahub-org/echarts](https://github.com/snsinahub-org/echarts)  
> **Based on:** Apache ECharts v5.4.3

---

## 1. Repository Structure

Apache ECharts is a powerful, interactive charting and data visualization library for the browser. It is a fork/mirror of the upstream [apache/echarts](https://github.com/apache/echarts) project.

### Directory Structure Diagram

```mermaid
graph TD
  root[echarts/] --> src[src/]
  root --> test[test/]
  root --> build[build/]
  root --> dist[dist/]
  root --> extension-src[extension-src/]
  root --> ssr[ssr/]
  root --> theme[theme/]
  root --> i18n[i18n/]
  root --> asset[asset/]
  root --> licenses[licenses/]

  src --> chart[chart/]
  src --> component[component/]
  src --> core[core/]
  src --> coord[coord/]
  src --> data[data/]
  src --> model[model/]
  src --> renderer[renderer/]
  src --> util[util/]
  src --> visual[visual/]

  test --> ut[ut/ - Unit Tests]
  test --> runTest[runTest/ - Visual Tests]
  test --> types[types/ - DTS Tests]

  build --> nightly[nightly/]
  build --> source-release[source-release/]
```

---

## 2. Primary Languages & Frameworks

| Category | Details |
|---|---|
| **Primary Language** | TypeScript (source in `src/`, `extension-src/`, `ssr/client/src/`) |
| **Build Tooling Language** | JavaScript (Node.js scripts in `build/`) |
| **Compilation Target** | ES3 (per `tsconfig.json`) |
| **Module Format** | ES Module (`"type": "module"` in `package.json`) |
| **Bundler** | Rollup 2.34.2 |
| **Minifier** | Terser / rollup-plugin-terser |
| **Fast Dev Build** | esbuild |

---

## 3. Dependency Analysis

### Dependency Manager
`npm` with a committed `package-lock.json` lock file.

### Runtime Dependencies

| Package | Version | Notes |
|---|---|---|
| `tslib` | `2.3.0` (exact pin) | TypeScript helper library |
| `zrender` | `npm:zrender-nightly@^5.4.4-dev.20231116` | **⚠️ Nightly/dev build alias** |

### Dev Dependencies

| Package | Version | Notes |
|---|---|---|
| `typescript` | `4.4.3` | **⚠️ Outdated** (current: 5.x) |
| `rollup` | `2.34.2` | **⚠️ Outdated** (current: 4.x) |
| `jest` | `^26.6.1` | **⚠️ Outdated** (current: 29.x) |
| `ts-jest` | `^26.4.3` | Matches jest 26 series |
| `eslint` | `^7.15.0` | **⚠️ Outdated** (current: 8.x/9.x) |
| `@typescript-eslint/eslint-plugin` | `^4.33.0` | Paired with ESLint 7 |
| `@typescript-eslint/parser` | `^4.33.0` | Paired with ESLint 7 |
| `esbuild` | `^0.8.39` | **⚠️ Very outdated** (current: 0.25.x) |
| `@babel/core` | `7.3.4` | **⚠️ Outdated** (current: 7.26.x) |
| `@microsoft/api-extractor` | `7.31.2` | Used for DTS bundling |
| `husky` | `^8.0.3` | Git hooks |
| `dtslint` | `^4.0.5` | TypeScript declaration linting |
| `jshint` | `2.13.5` | Legacy dist linter |
| `semver` | `6.3.0` | Semantic versioning helper |
| `commander` | `2.11.0` | **⚠️ Very outdated** (current: 12.x) |
| `magic-string` | `^0.25.7` | Source map manipulation |
| `terser` | `^5.16.1` | JS minifier |
| `globby` | `11.0.0` | File glob utility |
| `chalk` | `^3.0.0` | Terminal styling |
| `fs-extra` | `^10.0.0` | Extended fs module |
| `seedrandom` | `3.0.3` | Deterministic random for tests |
| `open` | `6.4.0` | Open URLs in browser |
| `jest-canvas-mock` | `^2.5.0` | Canvas mock for Jest |

---

## 4. Dependency Graph

```mermaid
graph LR
  app[echarts]

  subgraph Runtime
    tslib[tslib 2.3.0]
    zrender[zrender-nightly dev]
  end

  subgraph Build
    rollup[Rollup 2.x]
    esbuild[esbuild 0.8.x]
    ts[TypeScript 4.4.3]
    terser[Terser]
    magic[magic-string]
    api[api-extractor]
    fsextra[fs-extra]
    globby[globby]
    chalk[chalk]
  end

  subgraph Testing
    jest[Jest 26.x]
    tsjest[ts-jest]
    dtslint[dtslint]
    jshint[jshint]
    canvasmock[jest-canvas-mock]
    seedrandom[seedrandom]
  end

  subgraph Linting
    eslint[ESLint 7.x]
    tseslint[@typescript-eslint]
  end

  subgraph DevTooling
    husky[Husky 8.x]
    commander[commander 2.x]
  end

  app --> tslib
  app --> zrender

  app -->|build| rollup
  app -->|build| esbuild
  app -->|build| ts
  app -->|build| terser
  app -->|build| magic
  app -->|build| api
  app -->|build| fsextra
  app -->|build| globby
  app -->|build| chalk

  app -->|test| jest
  app -->|test| tsjest
  app -->|test| dtslint
  app -->|test| jshint
  app -->|test| canvasmock
  app -->|test| seedrandom

  app -->|lint| eslint
  app -->|lint| tseslint

  app -->|tooling| husky
  app -->|tooling| commander
```

---

## 5. Architecture

ECharts follows a **modular library architecture** with a plugin-based extension system. Chart types, coordinate systems, and components are all separate modules that register themselves into a central ECharts core. Consumers can import the full bundle or compose a minimal bundle by only importing the modules they need.

### Architecture Diagram

```mermaid
flowchart TD
  User[Consumer Application] --> Entry[Entry Points\nindex.js / core.js / charts.js / etc.]
  Entry --> Core[Core Engine\nsrc/core/echarts.ts]

  Core --> Charts[Chart Types\nbar, line, pie, scatter,\ngraph, map, treemap, etc.]
  Core --> Components[Components\ntooltip, legend, dataZoom,\ngrid, axis, visualMap, etc.]
  Core --> Renderers[Renderers\nCanvas / SVG]
  Core --> CoordSystems[Coordinate Systems\nCartesian2D, Polar, Geo,\nSingleAxis, Parallel, etc.]
  Core --> DataLayer[Data Layer\nList, DataStore, DataDiffer,\nDataTransform]

  Renderers --> ZRender[ZRender\nLow-level rendering engine]

  Extensions[Extensions\nbmap, dataTool] --> Core
  SSR[SSR Client\nssr/client/] --> Core

  subgraph i18n[Internationalization]
    I18N[i18n/ locale files]
  end
  Core --> I18N

  subgraph Theme[Theming]
    Themes[theme/ files]
  end
  Core --> Theme
```

---

## 6. Code Patterns & Conventions

- **Modular registration pattern**: every chart/component registers itself via `install` functions
- **TypeScript strict mode** (`noImplicitAny`, `noImplicitThis`, `strictBindCallApply`)
- **ES3 compilation target** for maximum browser compatibility
- **ESLint** enforces single quotes, semicolons, 120-char line limit, no `console.log` (only `warn`/`error`)
- **Husky** enforces pre-commit hooks
- **`package-lock.json` committed** — reproducible builds

---

## 7. Testing

| Type | Tool | Location |
|---|---|---|
| Unit Tests | Jest 26 + ts-jest | `test/ut/` |
| TypeScript Declaration Tests | dtslint | `test/types/` |
| Distribution Lint | JSHint | `dist/echarts.js` |
| Visual Tests | Custom Node.js server | `test/runTest/` |

---

## 8. CI/CD Configuration

Multiple GitHub Actions workflows are present:

| Workflow | Trigger | Purpose |
|---|---|---|
| `ci.yml` | PR (opened, reopened, sync) | Lint, type-check, unit test, build, DTS test |
| `nightly.yml` | Daily cron + manual dispatch | Build & publish nightly to npm |
| `nightly-next.yml` | Schedule / dispatch | Next-branch nightly |
| `pr-preview.yml` | PR events | Publish PR preview artifact |
| `source-release.yml` | Release (pre-release event) | Package Apache source release artifacts |
| `stale.yml` | Schedule | Mark stale issues/PRs |
| `teardown-pr-preview.yml` | PR close | Clean up previews |
| `update-notice-year.yml` | Schedule / manual | Update license year in NOTICE |

### CI/CD Pipeline Diagram

```mermaid
graph LR
  PR[Pull Request] --> Lint[Lint Changed TS Files\n+ Type Check]
  PR --> Build[Unit Tests\n→ Build Release\n→ DTS Test\n→ Pack Tarball]
  Build --> Artifact[Upload PR Preview Artifact]

  Schedule[Daily Cron] --> Nightly[Nightly Build\n→ Test\n→ npm publish]

  Release[GitHub Pre-Release] --> SrcRelease[Package Source\n→ Validate Source Build\n→ Upload Apache Release Artifact]
```

---

## 9. Findings & Recommendations

### Finding 1 — Unstable Runtime Dependency: `zrender` pinned to nightly dev build
The sole rendering engine runtime dependency `zrender` is aliased to `zrender-nightly@^5.4.4-dev.20231116`. This is a nightly development build, not a stable release.

**Risk:** Breaking changes in `zrender-nightly` can silently destabilize ECharts builds. The `^` semver range allows automatic updates to any new nightly version, making builds unpredictable.

**Recommendation:** Pin `zrender` to a stable released version (`zrender@5.x.x`) for production/published packages.

---

### Finding 2 — Significantly Outdated Dev Dependencies
Multiple dev dependencies are multiple major versions behind:

| Package | Current Version | Latest Stable |
|---|---|---|
| `typescript` | 4.4.3 | 5.8.x |
| `rollup` | 2.34.2 | 4.x |
| `jest` / `ts-jest` | 26.x | 29.x |
| `eslint` | 7.x | 9.x |
| `esbuild` | 0.8.x | 0.25.x |
| `@babel/core` | 7.3.4 | 7.26.x |
| `commander` | 2.11.0 | 12.x |
| `@types/jest` | 26.x | 29.x |

**Risk:** Missing security patches, compatibility issues with newer Node.js, and inability to adopt new TypeScript language features.

**Recommendation:** Incrementally upgrade major deps starting with TypeScript and Jest, as they have the largest ecosystem surface area.

---

### Finding 3 — `tslib` Pinned to Exact Version Without Range
The runtime dependency `tslib` is pinned to exactly `"2.3.0"` with no semver range. Security or bug fixes in newer `tslib` versions are not automatically adopted.

**Recommendation:** Change to `"^2.3.0"` to allow compatible minor/patch updates.

---

### Finding 4 — Deprecated LGTM/CodeQL Configuration via `.lgtm.yml`
The repository uses a `.lgtm.yml` file for CodeQL/LGTM scanning. LGTM was shut down in 2022 and merged into GitHub Advanced Security / CodeQL. The `.lgtm.yml` format is no longer processed by any active service.

**Risk:** Security scanning via CodeQL may not be actively running, leaving potential vulnerabilities undetected.

**Recommendation:** Migrate to a GitHub Actions CodeQL workflow (`.github/workflows/codeql.yml`) using the `github/codeql-action`.

---
