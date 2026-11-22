# FX/VFX Hub Runner

Standalone WebGL preview of the five effects implemented in the `kinect_fxvfx_hub`
OBS filter — run without OBS, without a Kinect, without building anything.

## Usage

Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari), click
**Start Camera**, allow webcam access, then toggle effects on the right panel.

The feed stays local to the browser; nothing is uploaded.

## Effects

Same pipeline order as the OBS filter:

1. **Color Grading** — hue shift, saturation, brightness, contrast, gamma
2. **Edge Glow** — Sobel edge detection + colored glow
3. **Chromatic Aberration** — radial RGB channel separation
4. **Pixelate** — block mosaic
5. **Motion Trail** — frame accumulation with decay

Shader math is ported directly from the HLSL `.effect` files in
`data/obs-plugins/obs-kinect/fx_*.effect`.

## Notes

- Requires WebGL 2.
- A webcam permission is required; browsers may require HTTPS or `file://`
  (opening the HTML directly works).
- Tuning values here translate 1:1 to the OBS filter's sliders.
