# Plan: BG / FARS / roof deck thermistors in the attic

## 0. Electronics first (calibration depends on it)
- Calibrate on the final divider and ADC, so the attic ADS1115 board must exist first. Probes use short leads during calibration (see Cable below).
- Build the attic ADS1115 board: three 10k 0.25% dividers plus supply sense on A0–A3, copying ambient's pulsed, ratiometric scheme.
- Cable: calibrate with short leads and add the Cat5 afterward (DESIGN.md, Calibration, "Cable length and lead resistance").
- Port ads1115_core to the Pico (the planned pico-dev rework) and log raw ratios per channel.

## 1. Calibrate all three at once
Procedure and details: ads1115-dev/DESIGN.md, Calibration.
- Prepare probes: bag each thermistor and its leads in an oven bag, opening above the bath, air pushed out around the bead (DESIGN.md "Probe preparation").
- Label each probe and fix it to its ADS1115 input for all three points.
- Three points with the probes bundled together: ice point, Glauber's salt 32.38 °C, boiling water with BMP388 pressure correction.
- Fit Steinhart–Hart coefficients for each probe and store them on the Pico. Record the ads1115_core commit used.
- Check: the three probes agree within about 0.1 °C at room temperature in still air before anything is fitted.

## 2. Build the apparatus
- Black globe: the stainless ball on hand. Prime and paint it flat black, seat it on 1½" PVC with silicone, plug the hole with a stopper, and center the bead on a plastic support with 10–15 cm of 30 AWG coiled inside (BG-FARS.md, Black globe).
- FARS: nested PVC tubes, white or foil-wrapped, downward intake, 5 V fan at the top; hang the thermistor mid-tube.
- Roof deck: set the bead in a shallow hole in the deck (partway, not through) with thermal epoxy. Run the 30 AWG 5–10 cm along the deck before it leaves. If tape is used, keep the patch small, since foil changes how that spot exchanges heat.
- Fan power from the 5 V rail before the 3.3 V regulator.

## 3. Bench test (before going into the attic)
- Run everything side by side indoors for 24 h. The FARS should read close to the ambient SHT45. The globe should read close to the FARS with no radiant source.
- Point a heat lamp at the globe. Check that T_mrt − T_a rises and the FARS stays steady.
- Globe τ: step test (house to warm room, or shade to heat lamp); expect about 10–12 min. This sets the FARS filter.

## 4. Deploy and test in the attic
- Mount the globe mid-attic out of the solar fan's airflow, the FARS 1 m away exhausting away from it, and the deck probe on the deck.
- Log for one week. Compare day and night, and fan on and fan off. Decide whether air speed needs an anemometer.
- Record placement with photos so post-barrier runs repeat it exactly.

## Dependencies and risks
- Push offload to logserv (BG-FARS.md, Open items) can follow; log to SD only until it's built.
- Risk: a bag leaking in a bath. Check the inside stays dry after each point.
