<div align="center">

# Nuxt 3 Microfrontends

**Independently built Nuxt 3 apps, composed into one host at runtime with Vite Module Federation.**

![Nuxt](https://img.shields.io/badge/Nuxt-3-00DC82?logo=nuxt.js&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vue.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Module_Federation-646CFF?logo=vite&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-state-FFD859?logo=pinia&logoColor=black)
![Sass](https://img.shields.io/badge/SCSS-CC6699?logo=sass&logoColor=white)
![Express](https://img.shields.io/badge/Express-remote_server-000000?logo=express&logoColor=white)

</div>

---

## Overview

This project shows how to split a frontend into **separately built and deployed Nuxt 3 applications** and bring them together in a single host application at runtime, without rebuilding the host when a micro app changes.

A **base app** acts as the shell: it owns the layout, navigation and authentication state. Two **micro apps** are built on their own and expose their pages, routes and sidebar components through [`@originjs/vite-plugin-federation`](https://github.com/originjs/vite-plugin-federation). The host loads them on demand, registers their routes and renders a sidebar specific to whichever micro app is active.

### What this demonstrates

- **Runtime composition**: remote components are loaded with dynamic `import()` from `remoteEntry.js` files served by each micro app.
- **Distributed routing**: each micro app ships its own route definitions, which the host registers at startup with `router.addRoute()`.
- **Context-aware UI**: the host swaps in the matching remote sidebar as the route changes.
- **Shared dependencies**: Vue is shared as a singleton so every app runs on one Vue runtime.
- **Centralised state**: the host provides authentication and global state through Pinia stores.
- **Isolated styling**: each app keeps its own modular SCSS architecture (base / components / variables).

## Architecture

```mermaid
flowchart LR
    subgraph Host["Base App (host) · :3000"]
        L[Layout & navigation]
        R[Route plugin]
        A[Auth store · Pinia]
    end

    subgraph M1["Micro App 1 · :3001"]
        M1E[remoteEntry.js]
        M1A[App]
        M1R[Router]
        M1S[Sidebar]
    end

    subgraph M2["Micro App 2 · :3002"]
        M2E[remoteEntry.js]
        M2A[App]
        M2R[Router]
        M2S[Sidebar]
    end

    R -- "import('microfrontend/Router')" --> M1E
    R -- "import('secondMicrofrontend/Router')" --> M2E
    L -- "/micro1 → App + Sidebar" --> M1E
    L -- "/micro2 → App + Sidebar" --> M2E
```

| App | Role | Port | Exposes |
| --- | --- | --- | --- |
| [`base-app`](base-app) | Host: layout, navigation, auth, route registration | `3000` | — |
| [`microfrontend-app`](microfrontend-app) | Remote `microfrontend` | `3001` | `./App`, `./Router`, `./Sidebar` |
| [`second-microfrontend-app`](second-microfrontend-app) | Remote `secondMicrofrontend` | `3002` | `./App`, `./Router`, `./Sidebar` |

## How it works

**1. Each micro app exposes modules** ([microfrontend-app/nuxt.config.js](microfrontend-app/nuxt.config.js)):

```js
federation({
  name: 'microfrontend',
  filename: 'remoteEntry.js',
  exposes: {
    './App': './pages/index.vue',
    './Router': './router/index.js',
    './Sidebar': './components/Sidebar.vue',
  },
})
```

**2. The host declares the remotes and shares Vue** ([base-app/nuxt.config.js](base-app/nuxt.config.js)):

```js
federation({
  remotes: {
    microfrontend: process.env.REMOTE_MICROFRONTEND1_URL,
    secondMicrofrontend: process.env.REMOTE_MICROFRONTEND2_URL,
  },
  shared: { vue: { singleton: true, requiredVersion: false } },
})
```

**3. Remote routes are registered at startup** ([base-app/plugins/microAppRoutes.js](base-app/plugins/microAppRoutes.js)):

```js
const { default: routes } = await import('microfrontend/Router');
routes.forEach((route) => router.addRoute(route));
```

**4. Pages and sidebars are loaded on demand** ([base-app/layouts/default.vue](base-app/layouts/default.vue)). The layout watches the current route and loads the matching remote `Sidebar`. Components are wrapped in `markRaw()` so Vue doesn't make them reactive.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Nuxt 3, Vue 3 (Composition API, `<script setup>`) |
| Microfrontends | Vite + `@originjs/vite-plugin-federation` |
| State | Pinia |
| Routing | Vue Router (dynamic route registration) |
| Styling | SCSS with a modular 7-1-style structure |
| Remote hosting | Express + CORS static server |

## Project structure

```
nuxt-3-microfrontend/
├── base-app/                  # Host application
│   ├── layouts/default.vue    # Shell layout, dynamic remote sidebar
│   ├── pages/                 # index, micro1, micro2 (remote App mounts)
│   ├── plugins/               # auth + remote route registration
│   ├── stores/                # Pinia: auth & global shared state
│   └── nuxt.config.js         # Federation remotes
├── microfrontend-app/         # Remote "microfrontend"
│   ├── components/            # Sidebar, IndexContent
│   ├── pages/micro1/          # Micro app pages
│   ├── router/index.js        # Routes exposed to the host
│   ├── server.js              # Serves the built remote on :3001
│   └── nuxt.config.js         # Federation exposes
└── second-microfrontend-app/  # Remote "secondMicrofrontend" (same layout, :3002)
```

## Getting started

### Prerequisites

- Node.js 18+
- npm

### 1. Clone

```bash
git clone https://github.com/elenichvtz/nuxt-3-microfrontend.git
cd nuxt-3-microfrontend
```

### 2. Build and serve the micro apps

The remotes must be running before the host starts. Use one terminal for each:

```bash
# Terminal 1: Micro App 1 → http://localhost:3001
cd microfrontend-app
npm install
npm run build
node server.js
```

```bash
# Terminal 2: Micro App 2 → http://localhost:3002
cd second-microfrontend-app
npm install
npm run build
node server.js
```

### 3. Start the base app

```bash
# Terminal 3: Base App → http://localhost:3000
cd base-app
npm install
cp .env.example .env
npm run dev
```

Open **http://localhost:3000** and use the sidebar to switch between the micro apps.

Each app also has its own README: [base-app](base-app/README.md), [microfrontend-app](microfrontend-app/README.md), [second-microfrontend-app](second-microfrontend-app/README.md).

## Adding a new micro app

1. Create a Nuxt 3 app that exposes `./App`, `./Router` and `./Sidebar` via the federation plugin and serves its build on a free port.
2. Add its `remoteEntry.js` URL to `base-app/.env` and register it under `remotes` in `base-app/nuxt.config.js`.
3. Import its `Router` in `base-app/plugins/microAppRoutes.js`.
4. Add a page that mounts its `App`, plus a nav button and sidebar condition in `base-app/layouts/default.vue`.

## Things to watch out for

- **Vue versions**: keep Vue aligned across apps. It is shared as a singleton, and mismatches cause runtime errors.
- **Ports**: each remote must run on the port its `remoteEntry.js` URL points to.
- **Build target**: federation requires `build.target: 'esnext'` in every app.
- **SSR**: disabled (`ssr: false`) because remotes are resolved in the browser.
- **CORS**: remotes are served with CORS enabled so the host can fetch them from another origin.

## Possible next steps

- Replace the mocked auth plugin with a real token flow shared with remotes
- Generate navigation and sidebar loading from a single micro app manifest instead of hard-coded entries
- Add error boundaries / fallbacks for when a remote is unavailable
- Containerise each app and add a CI pipeline for independent deploys

## Author

**Eleni Chaviatzi** · [GitHub @elenichvtz](https://github.com/elenichvtz)
