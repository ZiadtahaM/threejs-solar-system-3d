# Three.js Solar System 3D

**Live demo:** https://ziadtaham.github.io/threejs-solar-system-3d/

A Vite-powered **Three.js** study that renders a small textured solar-system scene with orbit-style interaction. The implementation assembles a sun, Mercury, Venus, Earth, Mars, and a moon using geometry, material, lighting, texture loading, and per-frame animation code.

> This is a visual learning prototype, not an astronomically accurate simulation or an educational authority on orbital mechanics.

## Implemented scene ingredients

| Area | Source evidence |
|---|---|
| Scene and rendering | `THREE.Scene`, antialiased `WebGLRenderer`, resize handling, and animation loop in `src/script.js` |
| Celestial bodies | Sphere geometry plus meshes for the sun, Mercury, Venus, Earth, Mars, and moon |
| Surface detail | Texture loader calls for supplied planet textures under `static/textures/` |
| Environment | Cube-texture loading from `static/textures/cubeMap/` |
| Interaction | `OrbitControls` for view navigation and Tweakpane for runtime adjustments |
| Lighting | Ambient and point lights in the scene setup |

## Run locally

Use a current Node.js LTS release.

```bash
npm install
npm run dev
```

Build the static bundle with:

```bash
npm run build
```

Use `npm run preview` to inspect the production bundle locally.

## Project structure

```text
src/script.js       Scene assembly, animation, controls, and materials
src/style.css       Presentation styles
src/index.html      Application entry page
static/textures/    Planet and skybox image assets
vite.config.js      Development and bundle configuration
```

## Deployment and attribution

The repository is a static browser project. Keep credentials and private data out of the client bundle, serve assets securely over HTTPS, and test the WebGL fallback/performance path on the target device class. Review the provenance and license of every texture before public or commercial redistribution.

## License

No license file is currently included. Obtain the maintainer’s permission before reuse beyond the portfolio and educational context.
