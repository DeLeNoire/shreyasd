# shreyasd — interactive 3D portfolio

Live: **[shreyasd.vercel.app](https://shreyasd.vercel.app)**

A portfolio you pick up and play with. Each role is a physics-simulated ID card swinging on a lanyard, next to an interactive globe, project viewers and embedded code editors.

## Stack

| Area | Tech |
|---|---|
| Framework | Next.js 14 (App Router), TypeScript, Tailwind CSS |
| 3D | three.js, React Three Fiber, drei, postprocessing |
| Physics | Rapier (`@react-three/rapier`) for the lanyard and ID cards |
| Motion | Framer Motion, tsParticles |
| Globe | cobe, three-globe |
| Code views | CodeMirror, Monaco, react-syntax-highlighter |
| Theming | next-themes (dark mode) |

## Structure

```
app/                 routes and layout
components/
  Idcards/           physics lanyard and ID-card scene
  ProjectViewer/     project showcase
  Project/           experience and project sections
  magicui/ ui/       shared UI primitives
  beam/ stackCards/ InfiniteScroll/   animated sections
lib/data/            content data
public/              models (.glb), images, assets
```

## Run locally

```bash
npm install
npm run dev     # http://localhost:3000
```

Environment variables go in `.env.local`, which is git-ignored.

## Roadmap

- [ ] _what you plan to finish next: 3D components, UI elements, animations_
- [ ] _performance: lazy-load heavy 3D scenes, compress `.glb` models_
- [ ] _mobile layout and touch interactions for the 3D scenes_
