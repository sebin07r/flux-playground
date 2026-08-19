# Flux — Particle Playground

A single-file canvas particle playground: a frosted-glass control panel floating over an
animated gradient. No dependencies, no build step — open `index.html` in a browser and hit Run.

## Modes

| Mode | Behaviour |
| --- | --- |
| **Flow** | Particles ride a shifting trig-based flow field and wrap at the edges. |
| **Orbit** | Everything falls toward the cursor with a tangential kick, so it spirals. Hold the mouse down to invert gravity and blow it apart. |
| **Web** | Constellation lines between nearby particles, bouncing off the walls. |
| **Bloom** | Continuous fireworks. Click anywhere for a 90-spark burst. |

## Controls

- **Particles** 80–2000 · **Speed** 0.1–3× · **Trail** 0–97%
- Move the pointer to steer the field; click to disturb it
- <kbd>space</kbd> run/pause · <kbd>r</kbd> reset · <kbd>h</kbd> hide the panel

## Notes

Trails work by erasing the previous frame with `destination-out` rather than painting an opaque
dark rectangle, which is what lets the CSS gradient keep glowing through the fade. Particles then
draw in `lighter` for the additive glow.

Physics is frame-rate normalised, so it runs the same on 60 Hz and 144 Hz displays.

Web mode is O(n²) on the connection lines and gets heavy above ~800 particles.
