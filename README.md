——−·θ−θθ≈°δπ√νΔΩ——————→→→—# Silicon Czochralski Crystal-Pulling Simulator

A single HTML file that lets you drive a simplified version of the
Czochralski process — the method used to grow the single-crystal silicon
boules that every chip wafer gets sliced from. Pull too fast, spin too hard,
or push the heat up and the crystal narrows. Pull too slow and it flares.
Turn off diameter control and watch it drift on its own.

## How it actually works

The whole simulator is `index.html` — no build step, no dependencies, just
open it in a browser. A `step()` function integrates the crystal radius,
melt level, and growth angle forward in time with explicit Euler steps, and
a canvas renderer draws the furnace, crucible, and boule profile each frame.

Three relations come straight from Stockie et al.'s *Modelling InSb
Czochralski Growth* (adapted with silicon constants), and they're exact, not
tuned:

- The growth-angle equation, `dR/dt = (v_p − dh/dt) · tan(θ − θ0)`, ties the
  crystal's radius change directly to how far the growth angle sits from
  silicon's equilibrium angle (θ0 ≈ 11°, the Voronkov angle).
- The Ekman boundary-layer thickness, `δ = π√(ν / |ΔΩ|)`, governs how fast
  heat gets stirred away from the growing interface as the crystal and
  crucible counter-rotate.
- The melt-level mass balance for a hemispherical crucible tracks how far
  the melt surface drops as silicon leaves the melt and freezes onto the
  boule — once you fix a transcription error in the source spec, where the
  bracket needs to be a divisor, not a multiplier. Multiplied, a 3 mm seed
  drains the melt thousands of times faster than the pull rate, which is
  obviously wrong.

What isn't real: the link between your sliders (pull rate, superheat,
rotation) and the growth angle itself. In an actual furnace that's a Stefan
free-boundary heat-flow problem — the crystal's shape falls out of coupled
heat and fluid equations at the freezing front. Here it's three gain terms,
each zeroed at the default slider values, picked so the qualitative behavior
matches reality: faster pull narrows the crystal, more heat narrows it,
faster rotation narrows it. There's also a feedback term standing in for a
real diameter-control system — untick "Automatic diameter control" and the
crystal drifts, because the toy physics alone has no mechanism to correct
itself back to target.

## Toy vs. real calibration

A production CZ puller runs its diameter-control loop off real-time image
processing of the meniscus, feeding a controller calibrated against
thousands of hours of pull data for a specific furnace and charge size. The
governing equations are non-linear, coupled to a full thermal model of the
hot zone, and solved numerically every few seconds. This simulator collapses
all of that into a handful of algebraic terms that move in the right
direction — enough to feel the trade-offs between rotation, superheat, and
pull speed in a couple of minutes, nowhere near enough to grow an actual
crystal.

## How to run it

Open `index.html` in any modern browser — just double-click it. No install,
no build step, no server required.

## File structure

- `index.html` — the whole tool: page, styles, and simulation code, with
  comments marking which equations are exact and which is the toy stand-in.
- `README.md` — this file.

## Credits / basis

Growth-angle, Ekman, and melt-balance equations follow Stockie et al.,
*Modelling InSb Czochralski Growth* (PIMS IGTC report), adapted with silicon
material constants. No claim of authorship over the underlying science.

## Things to try

- Grow a full boule with the defaults: seed → neck → shoulder → straight
  body, until the melt runs out.
- Spin the crystal faster and it narrows. Turn up the superheat and it
  narrows again. Pull faster and it narrows; pull too slowly and it flares.
- Once the body's established, untick automatic diameter control and nudge
  a slider — the diameter drifts on its own, and the stability indicator
  goes from amber to red.
- Push it to an end state: drain the melt, hit the crucible wall, or neck
  the crystal off to nothing.
