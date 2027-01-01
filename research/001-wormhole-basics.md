# Research 001 — Could a traversable wormhole be made?

**Status:** Initial research brief  
**Date opened:** 2027-01-01  
**Target concept:** A coin-sized entrance, with a user-selected outside waiting time and an object emerging at the original location.

## 1. The idea, stated precisely

The thought experiment proposes that an object enters a small portal, experiences little or no subjective passage of time, and emerges at the same place after a chosen interval has passed outside.

This is not yet a physical design. It combines at least four distinct problems:
1. A traversable spacetime geometry.
2. A mechanism or physical condition that keeps the throat open.
3. A time offset between the wormhole mouths, if travel to a different external time is intended.
4. Safe passage and preservation of the object's physical state.

The phrase “does not notice time passing” is not equivalent to a one-second clock reading. For a person, it also involves consciousness, memory, metabolism, temperature regulation, and biological survival. A wormhole model alone does not solve those problems.

## 2. What established physics says

- General relativity describes gravity as spacetime curvature related to energy and momentum.
- Wormhole geometries appear as mathematical solutions or idealized models in some treatments of general relativity.
- No wormhole has been observationally confirmed.
- No traversable wormhole has been created or demonstrated.
- Many traversable-wormhole models require unusual stress-energy conditions, often described informally as “exotic matter” or negative energy density in a suitable frame. This is not a known bulk material that we can manufacture and use to hold open a portal.
- A time shift between mouths is discussed in theoretical models, but it does not establish that such a device can exist or be built.

## 3. Key questions to investigate

### Q1 — Geometry
Which published traversable-wormhole metric should be studied first? A useful starting point is the Morris–Thorne class of static, spherically symmetric wormhole geometries.

### Q2 — Stress-energy
For a chosen metric, what stress-energy tensor is required by Einstein's field equations? Which energy conditions are violated, and where?

### Q3 — Size
What do “coin-sized” and “human-passable” mean in terms of throat radius, curvature, tidal acceleration, and stability? A small opening is not automatically easier or safer.

### Q4 — Time offset
Under what assumptions could the mouths acquire a relative time shift? What causal constraints and chronology problems arise?

### Q5 — Safe passage
What limits on tidal forces, radiation, acceleration, and throat stability would be needed for an object to pass?

### Q6 — Biological preservation
What would be required to preserve a living organism and its brain state? This must be treated as a separate biological and medical problem, not assumed to follow from spacetime geometry.

## 4. First mathematical framework

A standard starting point is the Morris–Thorne line element:

`ds^2 = -e^{2\Phi(r)}c^2dt^2 + \frac{dr^2}{1-b(r)/r} + r^2(d\theta^2 + \sin^2\theta\,d\phi^2)`

where:
- `\Phi(r)` is the redshift function.
- `b(r)` is the shape function.
- The throat occurs at a radius `r_0` where `b(r_0)=r_0`.
- A traversable model must satisfy additional regularity, throat-opening, and tidal-force conditions.

This equation describes a family of idealized geometries. It is not a recipe for constructing a wormhole. To calculate required matter and energy, a specific choice of `\Phi(r)` and `b(r)` is needed, followed by evaluation of Einstein's field equations.

## 5. First software milestone

Implement a transparent model workspace that:
- stores the chosen metric and parameter definitions;
- records assumptions and units;
- evaluates only equations that have been specified and checked;
- labels results as established, model-dependent, speculative, or unknown;
- never reports “wormhole created” or “time travel achieved.”

Do not invent numerical energy requirements until a metric, parameter values, and derivation are selected.

## 6. Current conclusion

The proposed device is not currently buildable using known science. The most responsible next step is to select a published traversable-wormhole metric and derive its geometry and required stress-energy before attempting numerical estimates.
