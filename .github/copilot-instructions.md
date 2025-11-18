## Quick orientation for AI coding agents

This repository contains an Angular 20 application under `my-app/` and several other folders. The file below summarizes the minimal, immediately-useful facts an AI agent needs to be productive across the repo (merged from `my-app/.github/copilot-instructions.md`). Keep the scope tight and follow the project-specific patterns.

### Big picture
- Primary app: `my-app/` is a standalone Angular application (Bootstrap: `src/main.ts`).
- Bootstrapping: `src/main.ts` calls `bootstrapApplication(App, appConfig)` (see `my-app/src/main.ts`).
- App core: `my-app/src/app/` contains the root standalone component `App`, routing (`app.routes.ts`) and global providers (`app.config.ts`).

### Key files & locations (examples)
- `my-app/package.json` — npm scripts: `start`, `build`, `watch`, `test`.
- `my-app/angular.json` — build/serve/test targets and sourceRoot (`src`) and `public/` asset handling.
- `my-app/src/main.ts` — app entry.
- `my-app/src/app/app.ts` — root standalone component (note `imports` and `styleUrl` usage).
- `my-app/src/app/app.config.ts` — application providers like `provideRouter` and change-detection config.

### Build / dev / test commands
- From repo root: `cd my-app` then:
  - Dev server: `npm start` (runs `ng serve`).
  - Build production: `npm run build` (output to `dist/`).
  - Watch dev build: `npm run watch` (development config, --watch).
  - Unit tests: `npm test` (Karma + Jasmine configured by `angular.json` / `tsconfig.spec.json`).

### Project-specific patterns & gotchas
- Standalone components: components are declared with `@Component({ standalone: true, imports: [...] })`. Prefer adding Angular Material or Router imports at the component level.
- Centralized providers: `my-app/src/app/app.config.ts` centralizes global providers (error listeners, zone change-detection, router). Edit here for app-wide behavior.
- Assets & styling: `custom-theme.scss` and `styles.css` are included via `angular.json`; `public/` is used for static assets — preserve ordering.
- Tests instantiate standalone components directly; test helpers should add the component to `imports` in the test `TestBed` configuration.
- Watch for `styleUrl` (singular) in `app.ts` — repository currently uses `styleUrl` instead of `styleUrls`. Do not silently normalize; flag in PR if changed.

### Integrations & dependencies
- Angular core & Material: `@angular/*`, `@angular/material`, `@angular/cdk`. When adding Material components, add the module to the component `imports` array.
- `zone.js` is present and used; tests use `zone.js/testing`.

### Example edits (concrete)
- Add a standalone feature component:
  1. Create `my-app/src/app/feature/my-feature.component.ts` with `standalone: true` and an `imports: [MatSlideToggleModule]` if using Material toggles.
  2. Register route: add to `my-app/src/app/app.routes.ts` (push a route into the exported `routes` array).

### Conservative choices for AI edits
- Avoid changing `angular.json` or build configs unless necessary; they contain budgets and dev/prod differences.
- Preserve `public/` usage and the ordering that references `custom-theme.scss`.
- If you find `styleUrl` vs `styleUrls` inconsistencies, keep current behavior and call it out in the PR rather than silently refactoring.

### Where to look next
- `my-app/angular.json` — build/serve/test configurations
- `my-app/package.json` — exact npm scripts and dependency versions
- `my-app/src/main.ts`, `my-app/src/app/*` — bootstrapping, routing, providers, and examples of standalone component patterns

If you want this shortened, translated, or expanded with sample CLI commands (or CI steps), tell me which format you prefer.
