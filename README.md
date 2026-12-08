# Nx Modular Monolith POC (Micro-Apps Architecture)

Proof of concept validating whether a **modular monolith with isolated micro-apps** inside an **Nx workspace** increases team productivity by cutting local development build times while still producing a unified final application build for production.

## Motivation

In large front-end monoliths, running and rebuilding the entire application on every code change slows down daily development. This POC tests an architecture where:

- **Shared domain & core libraries** (`libs/feature-users`, `libs/shared`) hold business features, state, layout, constants, and i18n assets.
- **Isolated dev micro-apps** (`apps/users-dev`) import only the target feature library, allowing developers to serve and iterate on a single module quickly without compiling the full workspace.
- **Unified shell app** (`apps/main-app`) composes the feature libraries into a single cohesive production build.

## Workspace Structure

```text
├── apps/
│   ├── main-app/          # Unified application shell (full production build)
│   └── users-dev/         # Isolated micro-app for fast local feature development
├── libs/
│   ├── feature-users/     # Users domain feature library
│   └── shared/            # Shared modules (constants, i18n, layout, states)
└── tools/
    └── styles/            # Global SCSS and light/dark theme bundles
```

## Tech Stack

- **Framework:** Angular 17.1, RxJS 7.8, TypeScript 5.3
- **Monorepo Tooling:** Nx 17.3 (build caching, dependency graph, ESLint boundaries)
- **UI & Styling:** PrimeNG 17, PrimeFlex 3.3, PrimeIcons, SCSS (light/dark themes)
- **i18n & Testing:** `@ngx-translate/core`, Jest 29, ESLint, Prettier

## Getting Started

```bash
# Install dependencies
npm install

# Serve only the isolated users micro-app (fast local iteration)
npx nx serve users-dev

# Serve the full unified application
npx nx serve main-app

# Build the unified production bundle
npx nx build main-app

# Run tests, lint, or inspect the dependency graph
npx nx test
npx nx lint
npx nx graph
```
