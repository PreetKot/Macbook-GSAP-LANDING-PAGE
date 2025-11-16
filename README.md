
# GSAP MacBook Landing

Interactive landing page built with React, Vite, Three.js and GSAP. This repository demonstrates a modern frontend setup for showcasing 3D models (MacBook) with scroll and animation-driven interactions.

Key technologies

- Vite (dev server and build)
- React
- Three.js (@react-three/fiber + @react-three/drei)
- GSAP for animations
- Tailwind CSS for styling
- Zustand for small app-level state

Features

- Interactive 3D MacBook model viewer with lighting and model switching
- Smooth scroll-driven and timeline animations using GSAP
- Responsive layout and keyboard/mouse interactions
- Demo-ready production build via Vite

Getting started

Prerequisites

- Node.js (>=16) and npm or a compatible package manager

Install dependencies

```bash
npm install
```

Run the development server

```bash
npm run dev
```

Build for production

```bash
npm run build
```

Preview production build locally

```bash
npm run preview
```

Linting

```bash
npm run lint
```

Project structure (important files)

- `index.html` — app entry HTML
- `src/main.jsx` — React app bootstrap
- `src/App.jsx` — top-level app component and routes/layout
- `src/index.css` — global styles (Tailwind)
- `src/components` — React components used throughout the site
	- `three/` — Three.js related helpers and scene components
	- `models/` — React components that wrap 3D model files
- `src/constants` — shared constants
- `src/store` — Zustand store for small app state
- `public/` — static assets (fonts, models, videos)

Notes & customization

- Swap 3D models: replace or add GLTF/GLB files under `public/models` and update the model components in `src/components/models`.
- Lighting and scene tweaks: edit the files under `src/components/three` (for example, `StudioLights.jsx` and `ModelSwitcher.jsx`) to change lights, camera, or controls.
- Animations: GSAP timelines are used in component lifecycle hooks—look for `gsap` imports and `useEffect` blocks.

Troubleshooting

- If the dev server fails to start, check your Node.js version and reinstall dependencies.
- Model assets can be large; if you see slow loads, confirm the files exist in `public/models` and consider optimizing them.

Credits

- Project structure and visuals inspired by community examples and open-source demos.

License

This repository does not include an explicit license file. Add a LICENSE if you want to set reuse terms.
