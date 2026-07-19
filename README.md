# Silicon Czochralski Crystal-Pulling Simulator

An interactive, simplified simulator of a silicon boule being pulled from a
crucible of molten silicon — the Czochralski ("cho-KRAL-ski") process.

## What it demonstrates

Nearly every chip begins as a wafer sliced from a single-crystal silicon ingot
(a *boule*), and boules are grown by dipping a spinning seed crystal into
molten silicon and pulling it slowly upward while the melt freezes onto it.
The operator's whole job is to keep the crystal's diameter steady using only a
few levers — pull speed, crystal and crucible rotation, and heater power.
This tool lets you drive those levers yourself: grow the shoulder, hold the
body inside the target diameter band, watch the melt level fall, and see what
happens when the "automatic diameter control" loop is switched off.

## Simplifications made

This is a teaching toy, not a physical simulation. Real crystal-growth
modeling solves coupled heat-flow and fluid problems with serious computing
power; this tool deliberately does not:

- Three relations are real and literature-based: the growth-angle relation
  (how the diameter responds to the meniscus angle), the Ekman boundary-layer
  thickness, and the melt-level mass balance for a hemispherical crucible.
- The crucial link — how pull rate, superheat, and rotation set the growth
  angle — is a **hand-tuned algebraic stand-in**. The real version is a
  free-boundary heat-flow (Stefan) problem; here it's a few gains chosen to
  reproduce the correct qualitative behaviors (faster pull narrows, more heat
  narrows, faster rotation narrows).
- No temperature field, melt convection, crystal defects, or dopants are
  computed at all.
- "Automatic diameter control" is a single feedback gain standing in for a
  real control system (it's also what grows the shoulder — the toy physics
  alone has no radius dependence).
- The picture is a 2-D axisymmetric silhouette, stepped with simple explicit
  Euler integration in accelerated time.

## How to run it

Open `czochralski_sim.html` in any modern browser — just double-click it.
No install, no build step, no server required; everything is one
self-contained file.

## File structure

- `czochralski_sim.html` — the whole tool: page, styles, and simulation code
  (with comments marking which equations are exact vs. toy).
- `README.md` — this file.

## Credits / basis

Conceptually based on standard crystal-growth references; the exact relations
follow Stockie et al., *Modelling InSb Czochralski Growth* (PIMS IGTC report),
adapted with silicon material constants. No claim of authorship of the
underlying science.

## Things to try

- Grow a full boule with the defaults: seed → neck → shoulder → straight body,
  until the melt runs out.
- Spin the crystal faster → it narrows. Turn up the superheat → it narrows.
  Pull faster → it narrows; pull very slowly → it flares.
- Once the body is established, untick *Automatic diameter control* and nudge
  any slider — the diameter drifts freely and the stability chip goes amber,
  then red.
- Find the end states: exhaust the melt, hit the crucible wall, or neck the
  crystal off to zero.
