# Faraday's Third Experiment: Induction by a Changing Current

An interactive, real-physics simulation of induction with **nothing moving**. The two air-core coils of the [second experiment](https://github.com/ichowhsu/faradays-second-experiment) are clamped a fixed distance apart, and the primary is fed from a **function generator** instead of a battery — so the only thing that changes is the current itself. Built as a single self-contained HTML file.

Because the geometry is frozen, the mutual inductance M is a constant and the flux linkage λ = M·I_p varies only through the current. Faraday's law collapses to a single term:

> ε = −dλ/dt = **−M · dI_p/dt**

The secondary answers to the **slope** of the drive current and to nothing else. That is the whole experiment, and every control is there to make the point visible.

## The series

Three experiments on one bench:

1. [Moving Magnet and Coil](https://ichowhsu.github.io/faradays-first-experiment/) — a permanent magnet driven in and out of a coil. ([source](https://github.com/ichowhsu/faradays-first-experiment))
2. [Moving Electromagnetic Coil](https://ichowhsu.github.io/faradays-second-experiment/) — the magnet replaced by a second coil carrying a current, still moving. ([source](https://github.com/ichowhsu/faradays-second-experiment))
3. **Induction by a Changing Current** — both coils clamped, and only the current changes. ← you are here

## The AC source

A real function generator, with every parameter live:

| Control | What it does |
| --- | --- |
| **Waveform** | Sine → cosine EMF, a quarter-cycle shifted. Triangle → **square** EMF, since its slope is piecewise constant. Square → a pair of narrow **spikes**, one per edge. |
| **Amplitude I₀** | Scales the current, and with it the slope and the output. |
| **Frequency f** | The output of a sine drive rises linearly with f — same current, more induction. |
| **DC offset** | Moves CH1 bodily up or down and changes **nothing** downstream. A constant adds nothing to a derivative, which is exactly why a battery, however large, induces nothing. Set the amplitude to zero and watch the output vanish while several amps still flow. |
| **Duty cycle** | Square only: asymmetric high and low times, so the two spikes sit unevenly in the cycle. |
| **Edge time** | Square only: how fast the edge is allowed to be. Halve it and the spike doubles — the height of the output is set by nothing but this. |

Each waveform returns its current **and its analytic derivative**; the square is built as a trapezoid of finite edge time so its slope stays finite and physical. The generator's own front panel carries a small rolling display of whatever it is producing.

## Physics

- **Coupling.** The **exact** mutual inductance of coaxial circular filaments,
  M = µ₀√(ab)[(2/k − k)K(k) − (2/k)E(k)], k² = 4ab/((a+b)² + z²),
  with the complete elliptic integrals evaluated by the arithmetic–geometric mean and summed over both windings' turn distributions.
- **Both coils are bare windings.** No core, no iron, no magnetic material anywhere — every result comes from the currents and the fixed geometry alone.
- **What the drive costs.** The generator must supply I_p·R_p + L_p·dI_p/dt. Fast edges are expensive in *voltage*, not power; the rms current, dissipation, and peak terminal voltage are all reported, the last one evaluated at the end of each edge where the resistive and inductive demands add.
- **Circuit.** The pickup coil's real resistance and self-inductance drive the selected load (1 MΩ scope, 50 Ω probe, or short circuit) through the exact solution of the driven RL circuit; the circuit's own corner frequency is quoted alongside.

Back-reaction of the secondary current on the primary is neglected, and the primary is treated as an ideal current source.

## Instrumentation

Three oscilloscope channels — **drive current**, **secondary voltage**, **secondary current** — so the derivative relationship between CH1 and CH2 is on screen at once. The integrator's step follows the fastest feature of the drive (a fraction of an edge, not just of a period), and the trace keeps the most extreme value in each decimation window, so a spike narrower than a pixel still reaches the screen at full height.

## 3D apparatus

Both windings, the generator case, and the meter are real 3D geometry, rendered with a perspective camera, per-triangle depth sorting, and Lambertian shading. Axial distances are drawn at the coils' own scale, so the separation you see is the separation in the physics. An arrow along the primary's axis and the N/S labels at its ends carry the field direction — with AC drive, the poles visibly swap twice per cycle. Toggle "Rotate View" to orbit.

## Usage

Open `index.html` in any modern browser. No build step, no dependencies.

## License

MIT
