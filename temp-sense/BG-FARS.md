Black Globe (BG) and FARS — attic radiant measurement

Source: claude.ai chat "Attic temperature sensing project", 2026-11-26.
Status: design only, nothing built yet.

Purpose

Measure how much heat the roof deck radiates into the attic, as a baseline
before radiant-barrier work and for comparison afterward.

	•	BG gives globe temperature T_g.
	•	FARS gives true shaded air temperature T_a.
	•	Compute mean radiant temperature T_mrt from T_g and T_a.
	•	The key metric is T_mrt − T_a, logged alongside the DS18B20 array
(roof deck, attic floor, outdoor ambient).

Both sensors are on the attic Pico W, which runs on grid power through the
existing 1 A 5 V wall wart, so all attic readings share one clock and one log.

Black globe

Sphere candidates (thin and round matters, since the formulas assume a sphere):

	•	6" (150 mm) stainless gazing ball: preferred. Standard size, truly round,
thin conductive shell, settles in about 20–30 min.
	•	5" (127 mm) snow globe, arriving empty: usable if acrylic, slow and uneven if glass.
	•	Avoid egg-shaped toilet floats, since orientation then changes the reading.

Finish: a polished stainless ball reads close to air temperature, so it must be painted.
Scuff with 220–320 grit, degrease, apply self-etching primer, then flat black (ε ≈ 0.95).

Sensor entry: use the stand hole if it's big enough. Otherwise use a step bit
(or cobalt bit) at slow speed with cutting oil, center-punched lightly. Drill
before painting, deburr, and seal around the cable with silicone or a grommet.

Sensor: a Littelfuse 103JL1A thermistor, bead centered in the ball on a thin
stiff support, not touching the wall.

Placement: mid-attic, away from rafters and insulation, out of the solar fan's
direct airflow. Keep the same spot every time, since the reading depends on what
the globe "sees."

FARS (fan-aspirated radiation shield)

Gives shaded air temperature. An unshielded sensor reads high because of longwave
radiation from the hot roof deck (60 °C or more in summer).

	•	Two nested tubes (e.g. 2" PVC inside 3–4" PVC) with an air gap between them.
Paint the outside white or wrap it in foil tape.
	•	Open intake at the bottom, pointing down.
	•	A 5 V 40–80 mm PC fan at the top, exhausting outward, so motor heat leaves
the tube.
	•	Second 103JL1A thermistor hung mid-tube, centered, well below the fan.
	•	No rain cap needed in the attic.
	•	Place about 1 m from the globe, with the exhaust pointing away from it.

Fan power: take it from the 5 V side of the wall wart, before the 3.3 V
regulator, to keep motor noise off the sensor/ADC rail. The fan draws about
0.1–0.2 A, and with the Pico W's WiFi peaks of about 0.4 A the total stays under 1 A.

Electronics: ADS1115

	•	BG thermistor and FARS thermistor, each in a divider with a 10k precision resistor.
	•	Measure ratiometrically: read each divider midpoint and the supply, and compute
resistance from the ratio.
	•	PGA ±4.096 V (about 0.125 mV/count). Slow data rate, 8–32 SPS.
	•	Low bias current to avoid self-heating; a 10k divider at 3.3 V is fine.
	•	Convert with Steinhart–Hart coefficients from the three-point calibration
(ice point, Glauber's salt 32.38 °C, boiling water with BMP388 pressure correction).

Math: ISO 7726

D = globe diameter in m (0.150 for the gazing ball), ε ≈ 0.95, temperatures in °C.

Natural convection (still attic air, < ~0.15 m/s):

T_mrt = [(T_g+273)^4 + (0.25e8/ε) * (|T_g − T_a|/D)^0.25 * (T_g − T_a)]^0.25 − 273

Forced convection (v = air speed at the globe in m/s, not the airflow inside the FARS):

T_mrt = [(T_g+273)^4 + (1.1e8 * v^0.6)/(ε * D^0.4) * (T_g − T_a)]^0.25 − 273

When the solar attic fan is running, compute both and use the one with the larger
correction.

Open items

	•	Choose the globe: gazing ball or snow globe (glass or acrylic?).
	•	Air speed near the globe when the solar fan runs: anemometer, or estimate?
	•	Record format for the two ADS1115 channels within the 32-byte temp_record_t.