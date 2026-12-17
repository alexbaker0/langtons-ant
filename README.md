# Langton's Ant

One ant, two rules, an infinite grid. It wanders in apparent chaos for about 10,000 steps, then suddenly starts building a diagonal "highway" and never stops.

- Detects the highway automatically (period and direction) and plots distance from the start
- Many-colour rules (`RL`, `LLRR`, `LRRRRRLLR`, ...), up to 16 colours
- Paint obstacles, erase cells, add up to 8 ants, start from random patches
- 1024 × 1024 grid, optionally a torus

Live: https://alexbaker0.github.io/langtons-ant/

Single file: `index.html`. No build step.
