# Week 13 — Final Scope and Implementation Decisions

## November 26, 2026 — Simplify the User Interface

**Decision:** Redesign the default simulation interface to prioritize the reconstructed PET image, tumor detectability, tumor size, tracer uptake, detector efficiency, and coincidence timing resolution. Move advanced settings and additional visualizations into expandable sections.

**Reason:** The original interface presented too much information at once, making it difficult for a first-time visitor to understand the purpose of the simulation and determine which parameters to adjust.

**Cost / tradeoff:** Advanced controls require additional interaction to access, but their functionality is preserved. The simplified interface makes the simulation more approachable without removing its scientific capabilities.

## November 26, 2026 — Subtraction Pass and Scale Bar

**Decision:** Reduce visual clutter by collapsing secondary visualizations, detailed diagnostic information, and advanced physics controls by default. Add a labeled 10 cm scale bar to the scanner visualization.

**Reason:** The primary purpose of the simulation is to demonstrate how detector characteristics affect tumor detectability. The interface should emphasize information that directly supports this objective.

**Cost / tradeoff:** Some technical information is no longer immediately visible, but users can expand the corresponding sections when needed.

## November 26, 2026 — Reduce Default Computational Workload

**Decision:** Reduce the default acquisition speed from 20,000 to 5,000 simulated decays per tick and avoid rendering secondary visualizations while their sections are collapsed.

**Reason:** Monte Carlo particle transport, coincidence sorting, and image reconstruction are computationally expensive. Reducing the default workload improves responsiveness and accessibility on less powerful devices.

**Cost / tradeoff:** Acquisition statistics accumulate more slowly in wall-clock time. The underlying physical model remains unchanged.

## November 26, 2026 — Defer Additional Isotope Features

**Decision:** Defer isotope-dependent radioactive half-life evolution, positron branching fractions, and the Cu-64 isotope preset.

**Reason:** These features would improve the realism of the radioactive decay model but are not essential to answering the primary research question concerning detector efficiency, timing resolution, and tumor detectability. Week 13 prioritizes validation and usability rather than introducing new features.

**Cost / tradeoff:** The simulation assumes constant activity during acquisition and does not explicitly account for isotope-dependent positron branching fractions. Consequently, it is not intended to model long-term tracer activity or quantitatively compare isotope-specific clinical yields.

## November 26, 2026 — Validate the Positron Transport Integrator

**Decision:** Conduct the timestep convergence study using a deterministic, stopping-force-only configuration of the positron transport engine.

**Reason:** Photon propagation and annihilation kinematics are evaluated analytically rather than through numerical time integration. The positron stopping model provides an appropriate subsystem for evaluating timestep-dependent numerical error.

**Cost / tradeoff:** The convergence study validates a reduced subsystem rather than the entire stochastic PET acquisition process. Seven timestep values were evaluated, demonstrating approximately first-order convergence for Euler-Cromer.

## November 26, 2026 — Document Rather Than Conceal Numerical Limitations

**Decision:** Retain the existing positron stopping and scattering implementation while documenting artificial kinetic energy increases observed under extreme scattering conditions.

**Reason:** The validation stress test revealed a maximum artificial single-step energy increase of approximately 3.69% of the initial kinetic energy under the worst tested configuration. Correcting this behavior would require modifying the integration approach and potentially recalibrating the positron range model.

**Cost / tradeoff:** Strictly monotonic kinetic energy loss cannot be guaranteed for every stochastic positron trajectory. This limitation is explicitly reported in VALIDATION.md.

## November 29, 2026 — Browser and Mobile Verification

**Decision:** Retain the deployed simulation after testing it in Google Chrome on Windows, including Incognito mode, and on a mobile device.

**Reason:** The updated simulation successfully loaded through GitHub Pages. No uncaught JavaScript runtime exceptions were observed in the console, and mobile testing indicated that the simulation worked well.

Chrome reported eight slow animation callbacks ranging from 140 to 197 ms, as well as two Content Security Policy issues whose source was not confirmed.

**Cost / tradeoff:** Computationally expensive acquisition and reconstruction operations can still cause reduced responsiveness. Further performance optimization is deferred. The browser's security policy was not weakened to suppress the reported security issues.
