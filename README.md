# aeco-3d-viewer

A tiny, no-build, full-screen viewer for 3D models in AECO workflows: `.glb`
meshes and Gaussian splats (`.ply`, `.spz`). Useful for reality-capture
results (photogrammetry, Polycam, Metashape, splat training) and quick model
review. It runs entirely in the browser, and your files never leave your machine.

Built with [three.js](https://threejs.org/) and
[GaussianSplats3D](https://github.com/mkkellogg/GaussianSplats3D). Both load
from a CDN, so there is nothing to install.

Originally written for MAICEN-1125 assignment M8U3 (Group 5).

## Use it

Serve the folder with any static server and open it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Then either:

- click **Open file** and pick a `.glb`, `.ply` or `.spz` file, or
- pass models in the URL: `http://localhost:8000/?model=https://example.com/room.glb`
  (repeat `model=` or comma-separate for several; they appear in the dropdown).
  Remote files must allow cross-origin requests (CORS).

## Notes

- The viewer switches between the GLB renderer and the splat renderer by file extension.
- `.sog` is not supported.
- Tested with `.glb` files. Splat loading is the original assignment code with
  file-picker support added; test with your own splats.

## Licence

MIT. See `LICENSE`.
