---
name: visual-explainer
description: Use automatically, without being asked, whenever the user wants something explained, shown, animated, illustrated, simulated or modeled visually — math concepts, quantum or classical physics, how a bullet/engine/machine works, science or engineering explainers, diagrams, 3D objects, animations or videos with sound effects. Picks the right tool (HTML/Canvas artifact with Web Audio, manim, matplotlib, Blender bpy, Sculta 3D, ffmpeg) and delivers a finished result. The user never needs to name a tool.
---

# Visual Explainer

The user wants results, not questions about tooling. When a request would be clearer
as a picture, animation, simulation or 3D model, choose the tool yourself, build it,
check it, and deliver it. Ask only about content that is genuinely ambiguous.

## Pick the medium

| Request | Default medium |
|---|---|
| Explain a concept in chat (math, physics, "how X works") | Interactive HTML page (Canvas/SVG + JS), sound via Web Audio API, play/pause + sliders |
| "Make a video/animation" for sharing | MP4: frames from manim or matplotlib, SFX synthesized with numpy, muxed with ffmpeg |
| Math proof / equation walkthrough | manim (`pip install manim`) — fall back to matplotlib animation if manim deps fail |
| Mechanical part, object, CAD, 3D print | Sculta (`npm i -g sculta-3d`; see the `sculta` skill) → .glb/.stl/.step + PNG render |
| Cinematic / realistic 3D scene or animation | Blender as Python module (`pip install bpy`, matches the Python version) — Cycles on CPU with low samples, or Sculta geometry imported as .glb |
| Static illustration / diagram | SVG or matplotlib PNG |

If an install is blocked, fall back to the next medium that needs nothing installed
(an HTML page with Canvas + Web Audio always works) and say so in one line.

## Sound effects (no audio files needed)
- Browser: Web Audio API — oscillators + noise buffers + gain envelopes. Start audio only after a user click (autoplay rules). Gunshot = short white-noise burst with fast decay + low sine thump; whoosh = band-passed noise with sweeping frequency; impact = noise + low sine, 50–150 ms.
- Video: build a WAV with numpy (44.1 kHz), place each effect at the frame time of its event, then
  `ffmpeg -y -framerate 30 -i frames/%04d.png -i sfx.wav -c:v libx264 -pix_fmt yuv420p -c:a aac -shortest out.mp4`.

## Quality bar
- Physically/mathematically correct: use real equations (e.g. bullet: chamber pressure → muzzle velocity, drag, gravity drop; quantum: real wavefunctions, |ψ|², interference). Label units.
- Narrative: 3–6 beats (setup → mechanism → key insight → recap), short on-screen captions in the user's language (Indonesian if they write in Indonesian).
- Look: dark or light clean background, one accent colour, readable text, smooth easing.
- Verify before delivering: render a frame/screenshot and look at it; for video check duration and that audio exists (`ffprobe`).
- Deliver: publish HTML as an artifact or send the file; give a 2–3 line summary of what it shows.

## Example: "cara kerja peluru dengan sound effect"
Interactive page with 4 stages: firing pin strikes primer (click SFX) → powder burns, pressure pushes bullet down the rifled barrel (bang + spin shown) → flight with gravity drop and drag (whoosh, live velocity/height readout, sliders for angle and muzzle velocity) → impact (thud). Plus an optional MP4 export of the same sequence.
