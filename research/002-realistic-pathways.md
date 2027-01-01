# Research 002 — Realistic pathways for time-travel research

**Status:** Research roadmap  
**Date:** 2027-01-01

## Short answer

Software cannot by itself move a person or object through time. It can, however, model and test physical predictions. The most realistic scientifically established form of “travel to the future” is relativistic time dilation: a clock (and the physical processes associated with it) accumulates less time than a reference clock when it travels at very high speed or follows a different gravitational path.

Travel to the past has no demonstrated method. Traversable wormholes remain hypothetical and unobserved.

## Track A — Relativistic time dilation (established physics)

For constant speed in flat spacetime, the elapsed proper time of the travelling clock is:

`\Delta\tau = \Delta t\sqrt{1-v^2/c^2}`

where:
- `\Delta t`: elapsed time in the chosen reference frame;
- `\Delta\tau`: elapsed time on the travelling clock;
- `v`: relative speed;
- `c = 299,792,458 m/s`: speed of light in vacuum.

This is a real, experimentally tested effect. It does not provide a portal, instant arrival, or a way to travel to the past. A person travelling with the clock also experiences less elapsed proper time, not a magical pause in biological processes.

**Software tasks**
1. Implement the equation with clear units and input validation.
2. Compare traveller time with Earth/reference-frame time.
3. Show how close to light speed a journey would need to be for a chosen time difference.
4. Clearly display the enormous engineering and energy barriers; do not imply current spacecraft can reach these speeds.

## Track B — Gravitational time dilation (established physics)

Gravity also affects clock rates. This effect is measured with precision clocks and must be accounted for in satellite navigation. Software can model simplified cases, provided the assumptions and approximations are shown.

## Track C — Wormholes (speculative theory)

Some solutions of general relativity describe wormhole-like geometries. A traversable wormhole has not been observed or built. Many models require unusual stress-energy conditions and face serious stability and quantum-physics constraints.

**Software tasks**
1. Study published metrics, starting with the Morris–Thorne geometry.
2. Define the metric functions and parameters explicitly.
3. Derive the stress-energy requirements from Einstein's equations.
4. Examine energy conditions, tidal forces, stability, and causality.
5. Compare predictions with observational constraints.

No calculation in this track should be labelled as a working wormhole design.

## Track D — The proposed “unaware capsule”

The project concept asks for an object/person to enter, remain unaware of the outside waiting time, and emerge at the same location at a selected future date.

This must be split into independent questions:
- Is there a physically possible spacetime path?
- How is the object kept safe from acceleration, tidal forces, radiation, and impacts?
- Does its own proper time pass? If so, how much?
- For a living person, how are consciousness, memory, metabolism, and biological survival maintained?

A wormhole does not automatically stop consciousness or metabolism. There is no known technology that safely preserves a person in this way.

## Development priority

**Build first:** a transparent relativistic time-dilation calculator and a research notebook for gravitational and wormhole models.

**Do not claim:** that the software creates a wormhole, sends objects through time, or proves a time machine is possible.

## References

- NASA Space Place, “Is Time Travel Possible?” — https://spaceplace.nasa.gov/time-travel/en/
- NIST, “Putting Einstein to the Test” — https://www.nist.gov/atomic-clocks/a-powerful-tool-for-science/putting-einstein-test
- OpenStax, “5.3 Time Dilation” — https://openstax.org/books/university-physics-volume-3/pages/5-3-time-dilation
- Terno (2022), “Inaccessibility of traversable wormholes,” Physical Review D — https://doi.org/10.1103/PhysRevD.106.044035
