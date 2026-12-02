# Damage-Clocked Spiking Dosimeter for Transformer GIC Ageing Using Tank Stray Flux

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Space & Aerospace](https://unpatentable.org/innovation/?domain=space-aerospace)
**Subdomain:** [Space Weather Monitoring](https://unpatentable.org/innovation/?domain=space-aerospace&subdomain=space-weather-monitoring)

---

### Why We Invented This Technology
Repeated moderate geomagnetic storms may be quietly ageing high-voltage transformers in low-latitude grids across South Asia and sub-Saharan Africa, regions long assumed to be at low risk and where grids are expanding fast. A 2025 Space Weather study measured storm-time field changes of 42-61 nT/min over India, Africa and the Americas and called them detrimental to power grids, and Southern African failures have matched GIC and dissolved-gas records. My one search found no evidence of routine in-grid GIC measurement in these regions, so damage would be misattributed until units fail together in a later large storm. Those who suffer are the roughly 1-2 billion people on thin-reserve grids (my estimate), where losing a handful of large transformers could mean weeks to months of regional outages hitting hospitals, water pumping and cold chains. Replacement units take a reported 12-24 months to build, and I estimate the bill at tens of billions of dollars. Low-cost sensing and data fusion (Hall-effect neutral sensors, optical current sensing, magnetometer-driven models) now make per-transformer damage tracking feasible before the 2035-2037 solar maximum.

### The Innovation
## Abstract
This concept is a batteryless, tank-mounted analog "ageing neuron" that turns a transformer's own saturation stray flux into a non-volatile count of insulation life consumed. A second-harmonic stray-flux pickup drives a leaky membrane whose time constant equals the structural hot-spot thermal time constant. A temperature-compensated antilog stage converts the estimated hot-spot temperature into an Arrhenius ageing current. An integrate-and-fire stage then emits one spike per fixed quantum of life (0.1 reference-hours). The node is therefore clocked by damage, not time: it is silent in quiet conditions and fires fast in storms. Spike counts are stored in FRAM and read by NFC, giving per-unit cumulative GIC dose and fleet ranking at an estimated tens of dollars per transformer.

## Background & Prior Work
GIC is usually measured as quasi-DC in the neutral with Hall sensors or shunts (IEEE PSRC report; EPRI SUNBURST), or inferred from second-harmonic differential current in relays (Xu, WPRC 2013). Thermal impact is then computed offline from manufacturer step-response curves (Marti et al., 2013; IEEE C57.163-2015; NERC TPL-007). Loss-of-life accumulation by time-stepped Arrhenius integration from oil temperature and load current is patented in relays (US 6,424,266; US 6,727,821). Stray-flux half-wave asymmetry as a GIC indicator has been published ("Simple GIC Detection and Monitoring in Power Transformers", c. 2016), as has fluxgate leakage-flux sensing (Fröhlich, TU Graz).

The gaps are that neutral sensing misses autotransformer series-winding GIC and needs design data, communications and a digital logger per unit. No prior work found converts saturation stray flux directly into accumulated Arrhenius life consumption in a self-powered analog device. This concept does not claim stray-flux sensing; it claims the damage-clocked computation chain built on it.

## Competitive Landscape & Strategic Edge
Monitoring vendors (Hitachi Energy, Siemens Energy, GE Vernova, Qualitrol, Dynamic Ratings) sell networked multi-sensor monitors priced for flagship units. Relay vendors detect GIC for protection, not life accounting. Research networks instrument a few neutrals per country. The blind spot is that all of them treat GIC ageing as a data problem (sample, transmit, model). For fleets with no design data and no communications budget it is a dosimetry problem. A device that accumulates dose locally, has no battery, firmware-critical path or network link, and is read during routine inspections fits low-latitude utilities. Because it senses saturation and not neutral current, it also covers autotransformers, single-phase banks and DC bias from HVDC ground return or inverters.

## Core Concept
**Inversions.** The design reverses four assumptions:
1. It senses the effect (half-cycle saturation stray flux) instead of the cause (neutral GIC).
2. It reports at uniform increments of damage instead of uniform increments of time.
3. It computes in charge at the tank instead of streaming data to a model.
4. It draws power from the transformer's always-present leakage field instead of a battery.

**Layer 0, transduction.** A ferrite or nanocrystalline rod (about 10 mm × 100–150 mm) sits in a non-magnetic housing strapped to the tank wall. The position is chosen by a commissioning survey for maximum leakage, typically at upper-yoke height or the cover flange. The rod carries two windings:
- **Power winding.** 3,000–10,000 turns of 0.1 mm copper, resonated at mains frequency f, feeds a Schottky doubler, 100 µF storage and a nanopower 2.0 V regulator. With 5,000 turns, effective permeability 50, 0.8 cm² and 50 µT at 50 Hz, the open-circuit EMF is about 0.3 V and matched power is of order 10–100 µW (estimate). The electronics budget is 5–10 µW (estimate).
- **Signal winding.** It is parallel-resonated at 2f (100/120 Hz, Q 10–30) and followed by a twin-T notch at f, for an estimated ≥60 dB fundamental rejection. A precision rectifier outputs current I_s proportional to second-harmonic amplitude S.

The rationale is that load leakage flux is half-wave symmetric (odd harmonics only), while once-per-cycle saturation pulses generate even harmonics. Second-harmonic exciting current is approximately proportional to GIC (Walling & Khan, 1991). An optional piezo reed tuned to f acts as a coincidence gate: DC bias adds odd-harmonic tank vibration, whereas normal magnetostriction is at even multiples of f.

**Layer 1, dendrite and membrane (thermal image).** A translinear matched-BJT stage forms the steady-state hot-spot rise ΔΘ_ss = K·S^γ, with γ settable from 0.5 to 1.5 (default 1). The membrane obeys dV_m/dt = (K·S^γ − V_m)/τ, scaled at 3 mV/K, with C_m = 1 µF polypropylene. The leak is a switched capacitor C_s clocked by zero crossings of the power winding, so R_eq = 1/(f·C_s) and no oscillator is needed. For example, 68 pF at 50 Hz gives 294 MΩ and τ = 294 s. C_s of 22–330 pF spans τ ≈ 60–900 s, covering published structural time constants. Two membranes in parallel give a two-exponential response if required.

**Layer 2, soma (Arrhenius antilog and spike).** A linearised 10 kΩ NTC under an insulating pad on the tank wall supplies the oil temperature Θ_oil. The summed voltage represents Θ_H = Θ_oil + ΔΘ_offset + ΔΘ. A matched-BJT antilog pair, with a +3300 ppm/K resistor providing PTAT compensation, generates I_age = I_0·F_est, with I_0 = 1 nA at F = 1.

F_est is the tangent to the IEEE C57.91 law F = exp(15000/383 − 15000/(Θ_H+273)), taken at 140 °C:
- F(140 °C) = 17.2.
- The slope is 15000/413² = 0.088 K⁻¹, i.e. doubling per 7.9 K.
- The Arrhenius exponent is concave in temperature, so the tangent always overestimates. The calculated overestimate is ≤1.4× across 110–180 °C, which is conservative by construction.

I_age charges C_a ≈ 360 nF to a 1.0 V threshold. A nanopower comparator fires and resets it. Each spike therefore represents Q = 0.36 µC, equal to 0.1 h of reference (110 °C) life. The spike rate is 10·F per hour (172 per hour at 140 °C). A 180,000 h normal life equals 1.8×10⁶ spikes. F_est is clamped near 600 (about 180 °C) with an overflow flag.

**Layer 3, non-volatile accumulation.** Each spike wakes a FRAM microcontroller or counter that sleeps below 0.5 µA. It is not in the computation path. It increments 32-bit counters and writes per-event records: spike count, peak V_m and duration in mains cycles. A dual-interface NFC memory allows unpowered readout by phone.

A second, identical neuron tracks the winding hot spot. It uses the fundamental stray-flux amplitude S_f as a load proxy, ΔΘ_load = Δ_rated·(S_f/S_f,rated)^1.6. Life consumption is thereby split into load-caused and GIC-caused counts, N_w and N_s.

**Layer 4, weights and calibration.** K, γ, τ and the offsets are held in non-volatile digital potentiometers and capacitor selects, acting as synaptic weights. Calibration is tiered:
1. Design-class priors by core type, from the generic IEEE C57.163 and TPL-007 thermal curves.
2. A roving clamp-on Hall neutral sensor, shared across sites for a few weeks each, fits S = c·I_GIC.
3. An optional bounded delta rule (±50% authority) adjusts the tank-channel gain so V_m tracks a differential tank-wall thermistor pair. Learning is enabled only while S exceeds threshold (Hebbian gating).

**Layer 5, fleet use.** Remaining life is L_rem = L_N − q·max(N_w, N_s), with q = 0.1 h. Units are ranked by N_s to target DGA and furan sampling, spares and blocking devices. A hot-spot error of 7–8 K changes the rate twofold, so ranking and trend are robust while absolute life depends on calibration tier.

## Physics & Logical Feasibility
- **Signal basis.** Faraday induction gives the pickup EMF, and half-wave-symmetry arguments guarantee that even harmonics come only from asymmetric saturation.
- **Thermal model.** A first-order leaky integrator is the standard approximation of a structural hot-spot step response.
- **Antilog stage.** BJT exponential conformity spans more than six decades, and PTAT-compensated antilog conversion is established analog practice.
- **Low-rate floor.** Integrator leakage of 10–20 pA sets a floor near F ≈ 0.02 (estimate), which is negligible for dose.
- **Energy balance.** The node is powered whenever the transformer is energised. When de-energised no ageing occurs, and counts persist in FRAM.

Critical assumptions:
- The external 2f field at the chosen site exceeds residual fundamental feed-through at the smallest GIC of interest. This is site-specific, because the tank wall partly shields the field and its response becomes non-linear as the wall saturates.
- Hot-spot rise is a monotonic function of S for a given design.
- Three-limb core-form units give weaker signals and less heating.

## Implementation Readiness & Key Constraints
All parts are catalogue items: nanopower op-amps and comparators, matched BJT pairs, film capacitors, FRAM, NFC memory and ferrite rods. The roadmap is:
1. **Months 0–12.** Bench prototype on a laboratory transformer with DC injection, to verify S versus DC and the antilog accuracy.
2. **Months 12–30.** Instrumented field pilots beside neutral Hall sensors and, where available, fibre-optic hot-spot probes.
3. **Years 3–5.** Design-class weight libraries and environmental qualification (−25 to +70 °C, IEC 61000-4 immunity).
4. **Years 5–8.** Fleet deployment ahead of the next solar maximum.

The main challenges are stray-flux site selection, picoamp-level leakage control (guard rings, conformal coating), switched-capacitor charge injection, and obtaining representative K values for undocumented designs.

## Utility & Purpose
The node gives every transformer an odometer for GIC-caused insulation ageing. It is installed without an outage, at ground potential, with no wiring into protection circuits. Asset managers in fast-growing low-latitude grids get a ranked list of units that have consumed the most life through repeated moderate storms or DC bias. That mechanism was implicated in the southern African failures reported by Gaunt and Coetzee (2007). Immediate uses are prioritising oil sampling, repositioning spares before solar maximum, justifying neutral blocking devices, and applying storm operating limits to the weakest units. Beneficiaries are utilities, insurers, regulators and the populations dependent on them.

## Potential Applications & Impact
Beyond GIC, the same node accounts for DC bias from HVDC monopolar return, electrified rail and inverter DC injection. Applied to the load channel alone, it becomes a general batteryless loss-of-life meter for distribution transformers. Aggregated event records form a ground-truth map of where saturation actually occurred. This validates geoelectric-field and network GIC models at low latitudes, where measurements are scarce.

The damage-clocked principle generalises to other Arrhenius- or Miner-type ageing: cable insulation, electrolytic capacitors, generator stator bars. The wider implication is a class of dosimetric neuromorphic instruments in which analog physics computes the degradation law and the spike is the unit of consumed life. This cuts data volume, power and cyber-attack surface together.

## Market/Adoption Feasibility (If Applicable)
The bill of materials is estimated at US$30–60 per node in volume. Installed cost is dominated by a short commissioning survey. Commercial neutral GIC monitors with communications cost thousands of dollars per unit (estimate). No SCADA integration is needed, which removes the cybersecurity approval that slows utility adoption. Readout fits existing inspection rounds. Enabling factors are mature nanopower analog parts, FRAM endurance, ubiquitous NFC phones and regulatory pressure modelled on TPL-007. Barriers are utility conservatism, the need for third-party validation, and manufacturer reluctance to share thermal curves. Open publication of weight libraries by design class mitigates the last of these.

## Risk & Counterarguments
- **Low-power MCU alternative.** A microcontroller could compute the same integral. The analog chain's advantages (no clock, no firmware in the measurement path, graceful brown-out) are engineering preferences, not fundamental.
- **Hot-spot inference error.** Internal hot spots are inferred, not measured. A mis-set K biases absolute life twofold per 7–8 K.
- **False dose.** Even harmonics from inrush, neighbouring units or converters can add dose. The membrane time constant and vibration coincidence gate mitigate this.
- **Weak coupling.** Tank shielding may make the 2f signal too weak at some sites.
- **Drift.** Component drift over decades is unverified.
- **Misuse.** Counts must not be read as a guarantee of remaining life or used alone to defer maintenance.

## Open Questions & Future Research Directions
- How linear and repeatable is external 2f stray flux versus GIC across core types, tank designs and mounting sites?
- Can design-class K and τ libraries be built from finite-element models and validated on few instrumented units?
- Does adding 4f or the fundamental VAR-proxy improve hot-spot inference?
- How should moisture and oxygen, which accelerate cellulose ageing, be folded into the spike quantum?
- Is the bounded Hebbian tank-wall calibration stable under solar and wind confounding?

Future variants could integrate the chain as a mixed-signal ASIC, add a bubble-risk threshold neuron, or broadcast rare alarm spikes over low-power radio.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is:
- Stray-flux half-wave-asymmetry GIC detection ([ResearchGate, c. 2016](https://www.researchgate.net/publication/308921719_Simple_Geomagnetic_Induced_Current_Detection_and_Monitoring_in_Power_Transformers)).
- Relay-based, time-stepped Arrhenius loss-of-life accumulation from oil temperature and load current ([US 6,424,266](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6424266); [US 6,727,821](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6727821)).
- Generic board-level integrate-and-fire encoders ([arXiv 2310.02055](https://arxiv.org/pdf/2310.02055)).

Sensing and ageing arithmetic are individually known. What is new is the combination:
1. A membrane whose mains-clocked switched-capacitor leak reproduces the GIC structural hot-spot time constant, driven by second-harmonic stray flux.
2. A tangent-Arrhenius antilog that is conservative by construction.
3. Spikes defined as fixed life quanta, giving damage-clocked sampling.
4. Stray-field self-powering with separate load and GIC counts.

The three searches found no disclosure of this chain.

## References & Prior Art Checks
From recall (no URL checked):
- IEEE Std C57.91-2011; IEEE Std C57.163-2015; NERC TPL-007.
- Marti, Rezaei-Zare, Narang, "Simulation of Transformer Hotspot Heating due to GIC," IEEE Trans. Power Delivery, 2013.
- Walling & Khan, IEEE Trans. Power Delivery, 1991.
- Gaunt & Coetzee, IEEE PowerTech 2007.
- Mead, "Neuromorphic Electronic Systems," Proc. IEEE, 1990.

**Prior art searched:**
1. Query: "transformer tank stray leakage flux sensor second harmonic detection DC bias GIC half-cycle saturation non-invasive monitoring". Results used:
   - [Simple GIC Detection and Monitoring](https://www.researchgate.net/publication/308921719_Simple_Geomagnetic_Induced_Current_Detection_and_Monitoring_in_Power_Transformers)
   - [Fröhlich, TU Graz thesis](https://www.tugraz.at/fileadmin/user_upload/tugrazExternal/83b7d5e5-91ff-43e4-aa7a-6aa30ac5c9f1/Master_abgeschlossen/Non-invasive_sensor_prototype_for_flux_measurement.pdf)
   - [Xu, WPRC 2013](https://wprcarchives.org/wp-content/uploads/2024/04/Xu_Zhihan_Impact-Analysis-and-Monitoring-of-Geomagnetically-Induced-Currents-in-Transformers_2013.pdf)
   - [IEEE PSRC GMD report](https://www.pes-psrc.org/kb/report/022.pdf)
2. Query: "analog integrate-and-fire circuit Arrhenius loss-of-life accumulator transformer insulation hot-spot self-powered energy harvesting stray magnetic field". Results used:
   - [US 6,424,266](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6424266)
   - [US 6,727,821](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6727821)
   - [arXiv 2310.02055](https://arxiv.org/pdf/2310.02055)
3. Query: "cumulative GIC transformer loss of life monitoring per-unit thermal dose low-cost sensor neuromorphic OR spiking OR "event-driven" hot spot tie plate". Results used:
   - [SNN power-converter health monitoring](https://doi.org/10.1145/3822454.3822481)
   - [US 11719760](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11719760)
   - No GIC-specific spiking or dosimetric result was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/damage-clocked-spiking-dosimeter-for-transformer-gic-ageing-using-tank-stray-flux)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-damage-clocked-spiking-dosimeter-for-transformer-gic-ageing-using-tank-stray-flux)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-damage-clocked-spiking-dosimeter-for-transformer-gic-ageing-using-tank-stray-flux)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Damage-Clocked-Spiking-Dosimeter-for-Transformer-GIC-Ageing-Using-Tank-Stray-Flux.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Damage-Clocked-Spiking-Dosimeter-for-Transformer-GIC-Ageing-Using-Tank.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Damage-Clocked-Spiking-Dosimeter-for-Transformer-GIC-Ageing-Using-Ta.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/IRKWewEDLWa_SAhdFTVoJ_qgbOlRLv3xCo6tkA_iRk4)
- [View Implementation Guide on Arweave](https://arweave.net/5X6ly7LUhiR58gC7cQUWtBdJN845SaSD64FnMHqKmjw)

**Suggested Citation:**
> Unpatentable.org (2026). *Damage-Clocked Spiking Dosimeter for Transformer GIC Ageing Using Tank Stray Flux.* Defensive Publication Series.
> https://unpatentable.org/innovation/damage-clocked-spiking-dosimeter-for-transformer-gic-ageing-using-tank-stray-flux

---

```json
{
  "domain": "Space & Aerospace",
  "subdomain": "Space Weather Monitoring",
  "published": "2026-12-02",
  "arweave_main_tx": "IRKWewEDLWa_SAhdFTVoJ_qgbOlRLv3xCo6tkA_iRk4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "5X6ly7LUhiR58gC7cQUWtBdJN845SaSD64FnMHqKmjw",
  "value_unlocked": "$38B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
