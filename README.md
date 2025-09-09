# Dash Render

## Overview

This project contains a Blender Python script to render a photorealistic stylized block dash symbol with metallic gloss, neon‑blue rim glow, HDRI lighting, and depth of field.

## Requirements

- Blender (command line accessible via `blender` command)
- HDRI environment map (optional, replace placeholder path in script)

## Usage

```bash
cd dash_render

# Preferred method (make executable first):
chmod +x render_dash.py
./render_dash.py

# Alternate method:
blender --background --python _render_dash.py
```

> **Note:** `render_dash.py` is now a Bash wrapper. Execute it directly (`./render_dash.py`) after making it executable, or use the alternate method with `_render_dash.py`. Do not edit `render_dash.py` directly; edit `_render_dash.py` for script logic.

The script will output `render.png` in the same folder.

## Customizing HDRI

The script expects an HDRI file at `path/to/hdri.hdr`. Replace this path in `render_dash.py` with the actual location of your HDRI image.

Optionally, you can adjust lighting, material, and render settings.

## Notes

- Ensure you have permission to write files in this directory.
- The script runs in background mode with no UI.# blok-dash-3D
# blok-dash-3D
# blok-dash-3D
