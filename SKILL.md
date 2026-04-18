---
name: motion-graphics
description: "Generate motion graphics, animations, and rendered videos using Python, FFmpeg, and Pillow. Use when the user asks to create an animation, render a video, produce an mp4, build an intro video, animate a diagram, or generate data-driven visualizations."
---

# Motion Graphics

## Core Workflow

1. **Define parameters**: Set resolution (e.g., 1280x720), duration, and framerate (30 or 60 FPS).
2. **Choose strategy**:
   - **Frame-by-frame (recommended)**: Draw each frame with Pillow, assemble with FFmpeg.
   - **FFmpeg filters**: Use filtergraphs for scrolls, zooms, and overlays without Python.
   - **Matplotlib animation**: Best for data-driven or mathematical motion graphics.
3. **Generate frames**: Create a Python script using `scripts/generate_motion.py` as a template.
4. **Assemble and encode**:
   ```bash
   ffmpeg -y -framerate 30 -i frame_%04d.png -c:v libx264 -pix_fmt yuv420p output.mp4
   ```
5. **Verify output**:
   ```bash
   ffprobe -v error -show_entries format=duration,size -of default=noprint_wrappers=1 output.mp4
   ```
6. **Clean up**: Delete all temporary frame files.

## Minimal Example

```python
from PIL import Image, ImageDraw

for i in range(90):
    img = Image.new('RGB', (1280, 720), (30, 30, 30))
    draw = ImageDraw.Draw(img)
    progress = i / 90
    r = 50 + 100 * progress
    cx, cy = 640, 360
    draw.ellipse([cx - r, cy - r, cx + r, cy + r], outline='white', width=4)
    img.save(f"frame_{i:04d}.png")
```

Then assemble with the FFmpeg command above.

## Bundled Resources

- `scripts/generate_motion.py`: Template script for frame-by-frame animation with Pillow and FFmpeg.
- `references/techniques.md`: Animation techniques, FFmpeg filters, and encoding best practices.
