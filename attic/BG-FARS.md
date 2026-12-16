Black Globe (BG) and FARS — attic radiant measurement

Source: claude.ai chat "Attic temperature sensing project", 2026-11-26.
Status: design only, nothing built yet.

Purpose

Measure how much heat the roof deck radiates into the attic, as a baseline
before radiant-barrier work and for comparison afterward.

	•	BG gives globe temperature T_g.
	•	FARS gives true shaded air temperature T_a.
	•	Compute mean radiant temperature T_mrt from T_g and T_a.
	•	The key metric is T_mrt − T_a, logged alongside the roof deck
temperature (third thermistor) and the DS18B20 array (attic floor). Outdoor ambient comes from the separate
ESP32 "ambient" project (esp32-dev/ambient). Both loggers send to logserv, so
the attic and ambient data are joined by timestamp.

The BG, FARS and roof deck thermistors are on the attic Pico W, which runs on
grid power through the existing 1 A 5 V wall wart, so all attic readings share
one clock (the DS3231) and one log.

Data offload (planned)

The attic Pico will offload its data the way the ambient project does (see
esp32-dev/ambient/SYSTEM.md and FIRMWARE.md): it writes each reading to the SD
card first, then sends it over UDP to logserv, which stores it in SQLite and
acks with the UTC time. Unacked readings are resent, and the card keeps the
sent position. This replaces the current pull model, where temp-sense/collector.py polls
the Pico (../temp-sense/OPERATIONS.md, ../temp-sense/temp-logger-udp-protocol.md).
Not built yet. Work plan: PLAN.md.

Black globe

Details below are from the chat in "A discussion on BG and FARS" at the end of
this file.

Sphere (decided): the stainless steel ball on hand, with an existing 1" hole.
	•	Outside diameter 5.8" (147 mm). Use D = 0.147 m in the T_mrt formulas.
	•	Wall about 0.06" (1.5 mm), inferred from the 5.8" OD and a 5.681" ID. The
		ID figures in the chat were ambiguous, so measure the wall directly if possible.
	•	Stainless was kept over copper: a copper globe costs $100–200, and copper
		toilet floats aren't round. The slower response doesn't matter in an attic.

Response time (estimate, to be measured): the shell's time constant is about
10–12 min in still air (τ = ρ·c·t_w/h, with ρ ≈ 8,000 kg/m³, c ≈ 500 J/kg·°C,
t_w = 0.0015 m, h ≈ 9 W/m²·°C). That is about 4.4× the heat capacity of a standard
0.4 mm copper globe. Stainless also spreads heat about 7× less than copper, so
the top runs warmer than the bottom under a hot deck; keep the bead centered.

Finish: bare stainless has an emissivity of about 0.1–0.3, so it must be painted.
Scuff with 220–320 grit, degrease, apply self-etching primer, then flat black
(high-temperature grill paint works), ε ≈ 0.95. Paint the whole outside.

Mount:
	•	Sit the ball on the end of a 1½" PVC pipe segment (1.9" OD, so it won't
		enter the 1" hole), hole facing down. Bond it with a bead of silicone around
		the contact ring.
	•	Plug the 1" hole with a rubber stopper (about #5 or #6) or a foam plug, with
		the wire and its support passing through. An open hole makes the globe and
		pipe a chimney, and the globe then reads close to air temperature.
	•	Leave the pipe open below for the Cat5; the stopper does the sealing.
	•	The pipe blocks a small part of the globe's view from below; acceptable.

Wiring and bead support:
	•	Cat5 runs for meters through the attic, so it reaches the globe at attic
		air temperature. One thermistor per twisted pair. Check the cable isn't
		copper-clad aluminum (scratch a conductor: silver underneath means aluminum).
	•	Splice the Cat5 to 30 AWG outside the globe, at or just past the stopper.
		Strain-relieve at the stopper (a dab of glue or a small zip tie).
	•	Inside, wrap 10–15 cm of the 30 AWG helically around a thin, non-metal
		support running from the stopper to the center: a coffee stirrer or
		PTFE/polyethylene tube (best), a bamboo skewer, or monofilament line.
		The extra length lets the leads reach the globe's inside temperature
		before they reach the bead.
	•	Let the bead stick out about 1 cm past the support's tip, in free air,
		touching neither the support nor the wall.
	•	Seal the thermistor end and splices against condensation (adhesive-lined
		heat shrink or potting). Leakage makes the reading warm, worst when cold.

Self-heating: the bead sits in still air here, so self-heating matters most in
the globe. A 10k/10k divider at 3.3 V dissipates up to about 0.27 mW, which could
be 0.1–0.2 °C of error. Power the divider only while reading (as the ambient
project does) or use a larger series resistor.

Lead resistance: no correction needed. See ads1115-dev/DESIGN.md, Calibration,
"Cable length and lead resistance".

Placement: mid-attic, away from rafters and insulation, out of the solar fan's
direct airflow. Keep the same spot every time, since the reading depends on what
the globe "sees."

Matching the FARS to the globe: the FARS bead responds in seconds and the globe
in about 10 min, so T_mrt is wrong while the attic warms or cools. Slow the FARS
reading to match before computing T_mrt:

	T_f,new = T_f,old + α · (T_FARS − T_f,old),  α = Δt / τ

	•	T_f: filtered FARS temperature. T_FARS: raw FARS reading.
	•	Δt: time between samples (min). τ: the globe's time constant (min).
	•	Example: Δt = 1 min, τ = 10 min gives α = 0.1. Keep α under about 0.2;
		otherwise use α = 1 − e^(−Δt/τ). Start T_f at the first FARS reading, and
		compute α from the actual time between samples if there are gaps.
	•	Measure τ with a step test, bead installed: move the globe from the house
		into the attic (or shade to sun) and time how long the reading takes to
		cover 63% of the change.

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

Connectors (type not chosen)

The BG and FARS probe assemblies each get a connector to the Cat5, so a probe can
come down for an ice-point check without cutting anything.

	•	Placement: outside the measured zone. Globe: below the ball, in or under the
		PVC pipe. FARS: outside the tube.
	•	Contact resistance of a good connector (tens of mΩ) is negligible: 0.1 Ω is
		about 0.001 °C at 130 °F. It doesn't matter whether the connector is in place
		during calibration.
	•	Corrosion or loosening adds series resistance, which reads cold. Thermal
		cycling and damp make it worse over time.
	•	A damp or dirty connector leaks between the pins, in parallel with the
		thermistor, which reads warm and is worst when cold (1 MΩ ≈ 1.6 °F at 20 °F).
		Attic condensation makes this the bigger risk: keep the connector dry and
		sealed, and mount it facing down.
	•	Check after installing: read the ice point through the full cable and
		connector, as the move-to-another-MCU check in ads1115-dev/DESIGN.md does.

Electronics: ADS1115

	•	BG, FARS and roof deck thermistors (all 103JL1A), each in a divider with a 10k precision resistor.
	•	Three thermistors plus the supply reading use all four ADS1115 single-ended channels.
	•	Measure ratiometrically: read each divider midpoint and the supply, and compute
resistance from the ratio.
	•	PGA ±4.096 V (about 0.125 mV/count). Slow data rate, 8–32 SPS.
	•	Low bias current to avoid self-heating. A 10k divider left on at 3.3 V can
		cost the globe 0.1–0.2 °C (see Black globe, Self-heating), so pulse the
		excitation as the ambient project does.
	•	Convert with Steinhart–Hart coefficients from the three-point calibration, run on
		all three thermistors at once. Procedure: ads1115-dev/DESIGN.md, Calibration.

Math: ISO 7726

D = globe diameter in m (0.147 for the stainless ball), ε ≈ 0.95, temperatures in °C.

Natural convection (still attic air, < ~0.15 m/s):

T_mrt = [(T_g+273)^4 + (0.25e8/ε) * (|T_g − T_a|/D)^0.25 * (T_g − T_a)]^0.25 − 273

Forced convection (v = air speed at the globe in m/s, not the airflow inside the FARS):

T_mrt = [(T_g+273)^4 + (1.1e8 * v^0.6)/(ε * D^0.4) * (T_g − T_a)]^0.25 − 273

When the solar attic fan is running, compute both and use the one with the larger
correction.

Open items

	•	Measure the globe's wall thickness directly (estimated 1.5 mm).
	•	Measure the globe's τ with a step test.
	•	Air speed near the globe when the solar fan runs: anemometer, or estimate?
	•	Record format for the three ADS1115 thermistor channels (BG, FARS, roof deck)
		within the 32-byte temp_record_t, or whether temp_record_t goes away under the
		push model.
	•	Wire format for the push model: ambient sends one CSV row per value
		(timestamp,sensor,data_type,value,status). Decide how the DS18B20 readings
		(currently a 1-byte sensor_id into label_store, plus a valid flag) and the
		thermistors map onto it.
	•	Confirm logserv (udp_listener.py) accepts the Pico's sensor names and data
		types as they are, or what needs to change there.
	•	Whether collector.py and the temp-collector container retire once the push
		model works, and what happens to the existing temp_sense.db history.

## A discussion on BG and FARS

Thermistor ckt 3 point calibration. Ckt is based on ads1115 dev board connected to a pico or esp32. If the ads1115 and thermistors move to a different mcu will the calibration follow?

Mostly yes, as long as the calibration is stored as resistance-to-temperature (Steinhart-Hart A, B, C) and not as raw ADC counts-to-temperature. The ADS1115 does the conversion and the MCU only reads numbers over I2C, so a Pico and an ESP32 get the same counts from the same board. The ESP32's own poor ADC never comes into it.

Things that can still break the calibration when you move:

Excitation voltage. The ADS1115 measures against its own internal reference, not against the supply. If the divider runs from the MCU's 3.3 V rail, a Pico and an ESP32 board will give slightly different counts for the same temperature. A 1% difference in the rail works out to roughly 0.2–0.25 °C near room temperature on a 10k part. You can fix this by measuring the divider supply on a spare ADS1115 channel and working from the ratio. That makes the reading ratiometric, and then the rail drops out completely.
Series resistor. The calibration includes that exact resistor's value, so it has to move with the ADS1115 and the thermistors. If you measured it, the measured value goes with the calibration.
Raw-count fits. If you fit temperature straight to counts, the supply voltage, PGA gain setting and resistor are all baked in. Fitting against computed resistance keeps the coefficients tied only to the thermistor.
Wiring changes. Different lead lengths, or going from clips to soldered joints, add or remove ohms. For a 10k thermistor this is usually negligible, unless the leads are long or a connection is corroded in the fog.
Self-heating. Changing the excitation voltage (3.3 V to 5 V, for example) changes how much the thermistor heats itself. It's small, but it is a systematic shift.
Firmware details. The coefficients live in the code, so port them per sensor (keyed by channel or label), and keep the same PGA and data-rate settings.

To check after a move, read one fixed point such as the Glauber's salt bath on the new MCU. If it matches, the calibration carried over.

Quantify long leads

Long leads barely matter for a 10k thermistor. The error gets larger as temperature rises, because the thermistor's resistance drops and each ohm of wire counts for more.

Thermistor sensitivity (10k, β ≈ 3977):

0 °C: about 34 kΩ, changing about 1,800 Ω/°C
25 °C: 10 kΩ, about 450 Ω/°C
100 °C: about 685 Ω, about 20 Ω/°C

Copper resistance, out and back (2× the run length):

22 AWG: 0.11 Ω per meter of run
24 AWG: 0.17 Ω/m
26 AWG: 0.27 Ω/m
28 AWG: 0.43 Ω/m

Error for a 10 m run of 24 AWG (about 1.7 Ω, reads warm):

0 °C: about 0.001 °C
25 °C: about 0.004 °C
100 °C: about 0.09 °C

Even 28 AWG at 10 m only reaches about 0.2 °C at the boiling point, and that is the one place where it touches your calibration. If you calibrated with short leads and then extend them, most of that error shows up at the 100 °C point.

Bigger risks than copper in fog:

Corroded contacts. A clip or screw terminal that has corroded can add ohms to tens of ohms, which can mean 0.5 °C or more at 100 °C. Soldered, sealed joints solve this.
Moisture leakage. Leakage acts as a resistor in parallel with the thermistor and makes it read warm. It is worst when cold, because the thermistor's resistance is highest then. At 0 °C, 10 MΩ of leakage gives about 0.06 °C of error and 1 MΩ gives about 0.6 °C. This is the main reason to seal the junction.
Noise pickup. Long unshielded leads pick up interference. Twisted pair with a small capacitor (about 0.1 µF) across the ADS1115 input, plus averaging, usually handles it.

If you want to cancel the copper completely, measure the lead resistance once with the thermistor shorted and subtract it in firmware.

Wire is cat5

Cat5 is 24 AWG solid copper, so the 24 AWG numbers above apply. Spec maximum is 9.38 Ω per 100 m per conductor, which works out to about 0.19 Ω per meter of run for the out-and-back loop.

Run length	Loop resistance	Error at 25 °C	Error at 100 °C
5 m	0.9 Ω	0.002 °C	0.05 °C
10 m	1.9 Ω	0.004 °C	0.10 °C
30 m	5.6 Ω	0.013 °C	0.29 °C

Things specific to Cat5:

Watch for CCA cable. Cheap Cat5 is often copper-clad aluminum, which has about 1.6× the resistance and corrodes badly when wet. Scratch a conductor: silver underneath means aluminum. Avoid it in fog.
Twisted pairs help with noise. Put each thermistor on its own pair.
Spare pairs can lower the error. Pairing two conductors per leg halves the lead resistance. Better still, use 4-wire (Kelvin) sensing: one pair carries the divider current, and the other pair goes to an ADS1115 differential input right at the thermistor's leads. Almost no current flows in the sense pair, so lead resistance drops out entirely. Four pairs gives you two thermistors per cable done this way.
Leakage risk is at the ends. The jacket and insulation won't leak meaningfully. The weak spots are the cut ends and splices at the thermistor, so seal those (adhesive-lined heat shrink or potting).

For runs under about 10 m, plain two-wire Cat5 keeps the error under 0.1 °C even at boiling, which is probably below your calibration uncertainty anyway.

Should i measure R of 15m cat5 wire and add that R to the calibration rig

No. Don't add the cable to the calibration rig. Calibrate with short leads, then subtract the cable's resistance in firmware.

Portability. The Steinhart-Hart coefficients then describe only the thermistor, so they stay valid if you change the cable length or move sensors around.
The numbers. 15 m of Cat5 is about 2.8 Ω out and back. That is about 0.14 °C at 100 °C, 0.006 °C at 25 °C, and roughly 0.002 °C at 0 °C.
Measuring it. A 3 Ω reading is close to a typical DMM's limits, since the probes alone can add 0.1–0.3 Ω. Short the probes and zero the meter (REL mode) first, or measure with the far end shorted and subtract the probe reading. Or skip the measurement and use the spec value: 15 m × 2 × 0.094 Ω/m ≈ 2.8 Ω.
Firmware fix. It's one line: R_therm = R_measured − R_leads, then apply Steinhart-Hart.

If these sensors will only see outdoor or ambient temperatures, the correction is under 0.01 °C. That is well below your calibration uncertainty, so you could ignore it entirely. It only matters near your boiling-point calibration point, and that point is done with short leads anyway.

It will be attic temps 20-130F

Then skip the correction. At 130 °F (54 °C) the thermistor is about 3.0 kΩ and changes about 112 Ω per °C. The 2.8 Ω of cable works out to about 0.025 °C (0.05 °F), which is the worst case across your range. At 20 °F it's essentially zero.

The cable's copper also warms up in a hot attic, which changes its resistance by about ±0.3 Ω. That is negligible too.

The thing to watch at your cold end is moisture leakage. At 20 °F the thermistor is about 49 kΩ, so any leakage path across it gets more leverage:

10 MΩ of leakage: about 0.2 °F reading warm
1 MΩ of leakage: about 1.6 °F reading warm

Attics can get condensation on cold mornings, so seal the thermistor end. Adhesive-lined heat shrink, or potting the joint, is worth more than any lead-resistance correction.

Will changing wire gauge from cat5 to 30awg to thermistor reduce thermal conduction from cat5 wire?

Yes. A 30 AWG wire has about a quarter of the cross-section of a 24 AWG Cat5 conductor (0.05 mm² vs 0.20 mm²), so it conducts about 4× less heat per unit length. The pigtail's electrical resistance is trivial: about 0.07 Ω for a 10 cm out-and-back.

How much this matters depends on where the Cat5 is coming from:

Cable running through the attic for meters before the sensor. The copper is already at attic temperature by the time it reaches the thermistor, so conduction error is close to zero with or without the pigtail.
Cable dropping through the ceiling from conditioned space near the sensor. Here it does matter. The copper carries house temperature toward the bead, and in still air the bead couples weakly to its surroundings, so the wire can pull the reading. A 30 AWG pigtail helps, and so does length: run 10–15 cm or more of pigtail through the air you're measuring, so the leads reach air temperature before they touch the thermistor.

Radiation is likely a bigger error than conduction in your attic. On a sunny day the roof deck can be 150 °F or more, while the air is cooler. An unshielded bead will read several °F high because it absorbs infrared from the deck. A simple shield fixes it: a short piece of white or foil-wrapped PVC pipe around the sensor, open at both ends so air flows through. That is worth doing before worrying about wire gauge.

Cable runs for meters in attic

Weighing pigtail leads against sensor conduction concerns.

Then the conduction concern doesn't apply, and the 30 AWG pigtail won't make a measurable difference. The Cat5 copper is already at attic temperature when it reaches the thermistor.

One caveat: the cable takes on the temperature of whatever it rests on. If its last stretch lies on insulation or against the roof deck, it reaches the sensor at that surface's temperature rather than the air's. Keep the last 10–15 cm of cable hanging in free air next to the sensor, and that's covered.

Your effort is better spent on the radiation shield and on sealing the thermistor end against condensation.

The thermistors will be used in a black globe thermometer, a FARS thermometer, and to measure roof deck temperature.

That changes the advice, because each use has a different main error source. The radiation shield I suggested was for measuring air temperature, which your FARS already covers.

Black globe:

Radiation absorption is the point here, so put the bead at the center of the globe and keep it from touching the wall.
This is where the 30 AWG pigtail does help. The leads come into the globe through the stem from outside air, and the still air inside couples weakly to the bead. Coil 10 cm or so of 30 AWG inside the globe before it reaches the bead.
Self-heating matters most here. With a 10k/10k divider at 3.3 V, the thermistor dissipates up to about 0.27 mW. Small beads in still air typically shed only 1–2 mW per °C (check the 103JL1A datasheet), so that can be about 0.1–0.2 °C of error. To avoid it, power the divider from a GPIO pin only while reading, or use a larger series resistor.

FARS:

Airflow couples the bead strongly to the air, so lead conduction and self-heating are both minor. Plain Cat5 is fine here.
Mount the bead in the airstream, away from the duct wall.

Roof deck:

Lead conduction matters most here, since the leads pull the sensor toward air temperature. Use 30 AWG and run it along the deck surface for 5–10 cm before it leaves, so the wire nearest the bead is at deck temperature.
The best option is to bury the bead in a shallow hole in the deck (partway, not through) with thermal epoxy. The next best is thermal paste under it plus a small tape patch over it.
Keep the tape patch small. Foil tape has low emissivity, so a large patch changes how that spot exchanges heat with the attic.

Seal the thermistor ends against condensation in all three.

For the black globe are saying to add more wire inside the globe?

Yes, though it's about routing more than adding wire. The idea is to give the leads a long enough path inside the globe that they reach the globe's internal temperature before they reach the bead.

The leads come in from attic air, which can be 10–20 °F cooler than the globe when the roof deck is hot. A lead that runs straight in through the stem to a bead at the center carries some of that air temperature with it. The bead sits in still air inside the globe, so it couples weakly to its surroundings and that small heat leak can pull the reading.

How to do it:

Splice the Cat5 to 30 AWG outside the globe, at or just past the stem or stopper.
Inside, loosely coil or zigzag 10–15 cm of the 30 AWG before it reaches the bead.
Keep the coil and the bead off the globe wall, with the bead near the center. A thin plastic tube or a stiff nylon line from the stopper can hold the bead in place while the fine wire loops around it.

With 30 AWG the error is small to begin with, probably a few tenths of a °F at most. The extra length inside the globe takes it to essentially zero for the cost of a few inches of wire.

30awg will change temp faster?

Yes, but that isn't what matters for a black globe.

The wire responds faster. Thin wire has less mass per unit of surface area, so it settles to the surrounding temperature sooner. Roughly, its time constant scales with diameter, and 30 AWG is half the diameter of 24 AWG.

What matters is how quickly the wire forgets its outside temperature along its length. That depends on the wire's "fin length," √(k·d / 4h), where k is copper's thermal conductivity, d is the wire diameter and h is the heat transfer coefficient to the air. In still air:

24 AWG: about 7 cm
30 AWG: about 5 cm

The leftover temperature difference falls off as e^(−L/fin length). Over 10–15 cm, a 30 AWG lead keeps only about 5–13% of the outside-to-globe difference, and because the wire is thin, very little heat flows to carry even that to the bead. That is the reason for my 10–15 cm figure.

The system's response time is set by the globe, not the wire. A 150 mm globe has a time constant of roughly 20–30 minutes. The bead and wire respond in seconds to a minute, so they don't slow anything down. Log at intervals of a few minutes and don't expect the globe to follow fast changes, such as a cloud passing over.

The extra length is to allow wire to transition from outside to inside globe temp

Correct. The extra length lets the wire settle to the globe's internal temperature before it reaches the bead, so the bead isn't fed heat from outside. The 30 AWG helps in two ways: the wire settles over a shorter distance (about 5 cm per e-fold vs 7 cm for 24 AWG), and it carries less heat across whatever difference is left. With 10–15 cm of 30 AWG inside the globe, the lead's influence on the reading is negligible.

30 awg wire will need a support

Yes. Use something thin with low thermal conductivity:

Plastic tube, the best option. A coffee stirrer straw or small PTFE or polyethylene tubing works. Run it from the stopper to the center of the globe and wrap the 30 AWG helically around the outside. That fits 10–15 cm of wire into a 5–7 cm run.
Bamboo skewer. This works the same way, is rigid and cheap, and wood conducts heat poorly.
Monofilament fishing line. Stretch it across the globe and tape or tie the wire to it. It's harder to set up but has almost no thermal mass.

Details:

Let the bead stick out about 1 cm past the tip of the support so it sits in free air and doesn't touch the support.
Avoid metal supports such as wire or a brass tube, because they conduct heat thousands of times better than plastic or wood.
Put a dab of glue or a small zip tie at the stopper as strain relief, so pulling on the Cat5 doesn't stress the 30 AWG splice.
The support's color doesn't matter. Inside the globe the walls are all at about the same temperature.

Have 6” stainless steel ball with a 1” hole. Considering mounting on a 1 1/2” pvc pipe segment

That setup works. Some points:

Fit: 1½" PVC has an outside diameter of 1.9", so it won't go into the 1" hole. The ball will sit on the pipe end with the hole facing down, which is a fine orientation. Bond it with a bead of silicone around the contact ring; silicone tolerates heat and is easy to remove later.

Seal the hole: if the pipe is open below, the globe and pipe act like a chimney. Attic air flows through and the globe reads closer to air temperature. Plug the 1" hole with a rubber stopper (about a #5 or #6) or a foam plug, and run the wire and its support straw through it. Leave the pipe open below for the Cat5, since the stopper does the sealing.

Paint: bare stainless has an emissivity of about 0.1–0.3, which defeats the purpose. Use self-etching primer, then flat black (high-temperature grill paint works) to get about 0.95. Paint the whole outside.

Pipe shading: the 1.9" pipe blocks a small part of the globe's view from below. That's an acceptable trade-off, and standard globes have similar stems.

Response time: check the wall thickness. The standard globe is thin copper, about 0.4 mm. A thicker stainless ball has more thermal mass, so it will respond more slowly than the 20–30 minutes I mentioned earlier. That's fine for logging slow attic changes, but treat the readings as smoothed.

Inside diameter of ball is 5.7145” - .0335”

I'm reading that as a 5.7145" inside diameter and a 0.0335" (0.85 mm) wall, which gives an outside diameter of about 5.78" (147 mm). Tell me if you meant something else.

Size: 147 mm is close enough to the standard 150 mm globe. Use D = 0.147 m in the mean radiant temperature formula.

Response time: I need to correct my earlier statement. The 20–30 minute figure quoted for standard globes is mostly the lag of the glass thermometer inside, not the shell. For your ball:

Shell heat capacity: 0.85 mm of stainless is about 3,400 J/m²·K, against about 1,400 for the standard 0.4 mm copper globe, so roughly 2.5× more.
Shell time constant: with about 8–10 W/m²·K of combined radiation and convection in still air, that's roughly 6–7 minutes for your shell, against 2–3 for copper.
The bead: it's much faster than a glass thermometer, so your overall response will likely be comparable to or faster than a standard globe. Logging every few minutes is still the right interval.

Lateral conduction: stainless conducts heat poorly. Your wall spreads heat around the sphere about 12× less than the copper globe does. With a hot roof deck above, the top of the ball will run warmer than the bottom, and the interior air will stratify. A bead at the center reads close to the average, which is what you want, so keep it centered rather than letting it sag toward the hole.

The difference is the inside diameter

So the outside diameter is 5.7145" and the wall is 0.0335". One correction: the inside diameter is the outside diameter minus two wall thicknesses, so 5.7145 − 2 × 0.0335 = 5.648".

This changes only the size:

Diameter: 5.71" is 145 mm, not 6". Use D = 0.145 m in the mean radiant temperature formula. It's still close enough to the standard 150 mm globe.
Wall: this is the same 0.85 mm I used before, so the thermal numbers stand: about 2.5× the copper globe's heat capacity, a shell time constant of roughly 6–7 minutes, and weaker lateral conduction.

Outside diameter is 5.8”

With a 5.8" outside diameter and a 5.681" inside diameter (5.7145 − 0.0335), the wall is (5.8 − 5.681) / 2 = 0.06" (about 1.5 mm).

Updated numbers:

Diameter: 147 mm. Use D = 0.147 m in the mean radiant temperature formula.
Shell heat capacity: about 6,000 J/m²·K, roughly 4.4× the standard copper globe.
Shell time constant: about 10–12 minutes in still air, against 2–3 minutes for copper. That's still fine for attic logging every few minutes, but the readings will smooth out changes faster than about 15 minutes, such as passing clouds.
Lateral conduction: about 7× weaker than copper, so the top-to-bottom temperature difference and interior stratification apply as before. Keep the bead centered.

A copper would be 100-200 dollars

Stainless is fine for this. A slower response costs you almost nothing in an attic, where temperatures change over hours, not minutes. Copper only matters if you need to track fast changes or want strict conformance to the ISO 7726 or ASHRAE globe.

If you ever want a cheap copper globe: the classic DIY version is a copper toilet-tank float ball, typically 5–6" with a thin wall, and usually $20–40 online. Make sure it's actual copper and not plastic or brass-plated plastic. That's close to how the original Vernon globes were made.

Those arent round

Checking how float balls are usually built.

You're right. Many are oval, and even the round ones have a seam and a threaded boss.

A slightly out-of-round globe matters less than you'd think. Diameter enters the mean radiant temperature formula only weakly, through the convection term (roughly D^−0.4), so a few percent of eccentricity changes the result by much less than a few percent. Still, your stainless ball is round, already on hand, and only slower to respond, which doesn't matter in an attic. I'd stick with it.

What diameter would be used with an egg shaped copper float

Use the equivalent-sphere diameter, which is the geometric mean of the three axes. For an egg shape with length L and width W:

D = (L × W × W)^(1/3)

Example: a 6" × 5" float gives D = (6 × 5 × 5)^(1/3) ≈ 5.31" (135 mm).

Some notes:

Volume vs surface area. The diameter matching the volume and the diameter matching the surface area differ by well under 1% for mild egg shapes, so either is fine.
Sensitivity is low. D only enters through the convection term, roughly as D^−0.4. A 5% error in D changes that term by about 2%, which typically moves mean radiant temperature by a fraction of a degree.
Orientation is the bigger effect. A non-spherical globe intercepts different amounts of radiation depending on direction. Under a hot roof deck, a vertical long axis shows a smaller cross-section upward than a horizontal one. Mount it consistently and note the orientation. Long axis vertical is the usual choice.

I wonder how much useful information this project will yield

It depends on what decision the data has to support. As a way to evaluate your attic remediation, it can be quite useful, provided you design it for before/after comparisons.

What it's good for:

Splitting radiant heat from air heat. Globe temperature minus FARS air temperature is a direct measure of the roof deck's radiant load. That is the number a radiant barrier is supposed to reduce, and few homeowners ever measure it.
Judging ventilation changes. Deck temperature against attic air temperature against outdoor temperature shows whether soffit vents or the fan actually lower the air temperature, or mainly change the deck.
The attic furnace and ducts. Their losses depend on both air temperature and radiant exposure, and the globe captures both.

What limits it:

Weather normalization is the hard part. A sunny 95 °F week after a change and a hazy 88 °F week before it can't be compared directly. You need outdoor shaded air temperature plus a solar proxy. Your 12 V system can supply that: solar panel short-circuit current is roughly proportional to irradiance. Compare attic-minus-outdoor against solar, not raw temperatures.
A baseline before each change. Without a few weeks of data before soffit vents or a barrier go in, the "after" data has nothing to compare against.
It doesn't measure heat into the house. For that you'd need ceiling surface temperatures, or a heat flux sensor on the ceiling drywall.

Accuracy: your attic swings 30–40 °F, and you'll mostly be looking at differences. About 0.5 °F accuracy is plenty, so the three-point calibration is a nice-to-have, not essential. Making sure all the sensors agree with each other matters more than absolute accuracy. Put them all in one bath and compare.

If you get a summer of baseline data with outdoor and solar logging, then make one change at a time, the project should give you real answers. Without that, you'll mostly get interesting curves.

The mrt will be questionable given the different reaction times of the bg and fars temps

That's a fair concern, but it's fixable, and the error is limited to times when the attic is changing temperature.

Size of the problem: the globe's lag error is roughly τ × (rate of change). On a morning ramp of 5–10 °F per hour, a 10-minute lag puts the globe about 1–1.7 °F behind. In still air the MRT formula multiplies the globe-minus-air difference by roughly 2–3×, so you get about 2–5 °F of MRT error during ramps. It's near zero at plateaus and largely cancels in daily averages, because the morning and evening errors have opposite signs.

Fix: slow the FARS reading to match the globe. Pass the FARS air temperature through a first-order low-pass filter with the globe's time constant:

Ta_f[n] = Ta_f[n−1] + (Δt / τ) · (Ta[n] − Ta_f[n−1])

Then compute MRT from the globe temperature and Ta_f. Both now have the same lag, so the MRT is right, just 10 minutes late. This is standard practice and trivial to implement in your data pipeline (Telegraf or a Grafana query).

Measure τ, don't estimate it. Do a step test: move the globe from the house into the attic, or from shade into sun, and record how long the reading takes to cover 63% of the change. Do it with the bead installed, because that's the system you're matching.

The other option is to reconstruct the true globe temperature as Tg + τ·dTg/dt. That gives real-time MRT but amplifies noise. Filtering the FARS reading is the more robust of the two.

One more point: use the natural-convection form of the MRT equation with the air speed at the globe, which is roughly still attic air. The air speed inside the FARS duct is irrelevant to the globe.

Explain the first order low pass filter

It's a running average that responds the way a physical object with thermal mass does. The globe is exactly such an object, so the filter makes the FARS reading behave like the globe.

Physical model: an object with heat capacity, coupled to its surroundings, changes temperature at a rate proportional to how far it is from the surrounding temperature:

τ · dT_out/dt = T_in − T_out

When it's far off it moves quickly, and as it gets close it slows down. The time constant τ is heat capacity divided by the heat transfer coefficient.

The discrete version you'd code:

T_out[n] = T_out[n−1] + α · (T_in[n] − T_out[n−1]), where α = Δt / τ

Each sample moves the output a fraction α of the way toward the input. With 1-minute samples and τ = 10 minutes, α = 0.1, so each minute it closes 10% of the remaining gap. This is the same thing as an exponential moving average.

Step response: if the input jumps suddenly, the output reaches:

63% of the jump after 1τ
86% after 2τ
95% after 3τ

That's why the step test reads τ at the 63% point.

Sine response: fast wiggles (period much shorter than τ) are smoothed out, and slow changes (period much longer than τ) pass through with a lag of about τ. That's the "low pass" part.

Why it fixes your MRT: the globe already acts as this filter on its true temperature. Running the FARS data through the same filter, with the same τ, gives both signals identical lag and smoothing, so their difference becomes valid again, just delayed by τ.

Practical notes:

Keep α under about 0.2 (sample interval well below τ). If α is large, the simple formula gets inaccurate; the exact form is α = 1 − e^(−Δt/τ).
Initialize T_out to the first input reading so it doesn't have to ramp up from zero.
If data has gaps, compute α from the actual time between samples.

Explain the name of the filter

First-order: the filter is described by a differential equation containing only the first derivative, τ·dT/dt = input − output. Physically, that means there's a single energy-storage element: one capacitor in an RC circuit, or one thermal mass in the globe.

In the Laplace domain the transfer function is H(s) = 1 / (1 + sτ), which has one pole.
Above the cutoff, the output amplitude falls by 20 dB per decade, which is 6 dB per octave.
It never overshoots or rings.

A second-order filter has two storage elements (an LC circuit, or a mass and a spring). It rolls off at 40 dB per decade and can overshoot.

Low-pass: it passes low frequencies (slow changes) and attenuates high frequencies (fast changes). The dividing line is the cutoff, or corner, frequency:

f_c = 1 / (2πτ)

At the cutoff the output amplitude is 1/√2 of the input (−3 dB). For τ = 10 minutes, f_c ≈ 0.00027 Hz, which corresponds to a period of about 63 minutes. Swings slower than about an hour pass through mostly intact, and faster ones are increasingly suppressed.

RC analogy: the electrical version is a series resistor feeding a capacitor to ground, with τ = RC. The globe works the same way: thermal resistance (1/hA) plays R, and the shell's heat capacity plays C.

What is tau

Defining the time constant for a globe's cooling.

τ (the Greek letter tau) is the time constant, measured in seconds or minutes. It sets how fast the system responds: after one τ the output has covered 63% of a sudden change, and after about 5τ it has effectively finished.

Physically it's storage capacity divided by how fast that storage can be filled or emptied:

Electrical: τ = R × C (ohms × farads = seconds)
Thermal: τ = (heat capacity) / (heat transfer conductance) = m·c / (h·A)

For your globe's thin shell, mass per unit area is ρ·t, so:

τ = ρ · c · t / h

ρ (stainless density) ≈ 8,000 kg/m³
c (specific heat) ≈ 500 J/kg·K
t (wall thickness) ≈ 0.0015 m
h (radiation plus convection in still air) ≈ 8–10 W/m²·K

That gives τ ≈ 6,000 / 9 ≈ 670 s, about 11 minutes. More mass or a thicker wall raises τ (slower), and higher h from wind or a fan lowers it (faster). That's why the FARS, with forced airflow over a tiny bead, has a τ of seconds.

The calculation is an estimate because h depends on airflow and on the temperature difference. The step test gives the real value for your actual setup.

Where did the h value come from

It's the sum of two parts, both evaluated for typical attic conditions.

1. Radiation, about 6 W/m²·K. Radiative exchange follows σT⁴, but for small temperature differences it linearizes to:

h_r = 4 · ε · σ · T_m³

ε ≈ 0.95 (flat black paint)
σ = 5.67 × 10⁻⁸ W/m²·K⁴ (Stefan–Boltzmann constant)
T_m ≈ 310 K (mean temperature, about 98 °F)

h_r = 4 × 0.95 × 5.67e−8 × 310³ ≈ 6.4 W/m²·K

2. Natural convection, about 3 W/m²·K. ISO 7726 gives this correlation for a globe in still air:

h_c = 1.4 · (ΔT / D)^0.25

With a globe-to-air difference ΔT of about 5 K and D = 0.147 m: h_c = 1.4 × (34)^0.25 ≈ 3.4 W/m²·K. With ΔT = 2 K it's about 2.7.

If there's a little air movement, the forced-convection version, h_c = 6.3 · v^0.6 / D^0.4, gives about 3.4 at 0.1 m/s. That's similar.

Total: h ≈ 6.4 + 3 ≈ 9–10 W/m²·K, hence the 8–10 range.

h isn't constant:

h_r rises with T³, so it's about 10% higher at 130 °F than at 80 °F.
h_c rises with ΔT^0.25 and with any air movement.

So τ will vary somewhat with conditions, probably around 10–13 minutes. That's another reason to measure it. A step test under typical summer conditions gives the most relevant value.

When was the filter first conceived

It has no single inventor. The same equation was arrived at independently in several fields:

1701, Newton's law of cooling. Newton published (anonymously) that a body cools at a rate proportional to its temperature difference from its surroundings. That's exactly the first-order equation, in the same thermal form as your globe, and the exponential response follows from it.
1850s, electrical RC. Kelvin's analysis of submarine telegraph cables (around 1854–55) treated the cable as distributed resistance and capacitance. He showed how it smeared out pulses, which limited signaling speed. That's low-pass behavior in a practical setting.
1915, filters as engineered devices. George Campbell at AT&T and Karl Willy Wagner in Germany independently developed electric wave filters for telephone lines. This is where "low-pass," "cutoff frequency" and filter design as a discipline came from, rooted in telephony.
1940s–1956, the discrete version. Robert G. Brown developed exponential smoothing, starting with Navy fire-control tracking in WWII and later publishing it for inventory forecasting. His formula, x̂[n] = x̂[n−1] + α(x[n] − x̂[n−1]), is the same equation you'd code.
1960s, digital filters. It was then formalized as the simplest IIR (infinite impulse response) filter, once sampled-data theory and computers made digital filtering routine.

So it started as physics (Newton), became a circuit element (Kelvin, Campbell), and became an algorithm (Brown).

Why did you select this filter to insert reaction delay in the FARS temps to match the BG temp reaction time

Because the globe is a first-order system, and to make two signals comparable you have to give the fast one the same dynamics as the slow one, not just the same delay.

The globe behaves as first-order. Its shell is one lumped thermal mass coupled to the room through h. The lumped assumption holds because the Biot number, h·t/k = 10 × 0.0015 / 16 ≈ 0.001, is far below 0.1, so the shell is essentially at one temperature throughout. One storage element gives a first-order response. The globe effectively runs the true radiant and air conditions through a 1/(1 + sτ) filter.

Applying the same filter to the FARS reading makes the two comparable. Both signals then have identical amplitude and phase distortion at every frequency, so their difference, which is what the MRT is built from, is undistorted, just late.

Why not something else:

A pure time shift by τ: the globe doesn't just delay. It also smooths, and its lag depends on frequency, with a phase lag of arctan(ωτ). A time shift matches only one frequency.
A boxcar moving average: this has a different frequency response (sinc-shaped, with ripples), so it would mismatch the globe at most frequencies.
Something more elaborate: not justified unless the data shows the globe isn't first-order.

Practical advantages: it has one parameter, τ, which you can measure directly with a step test. It's recursive, needing only one stored value, and it handles irregular sample intervals.

Caveats:

The bead and the interior air add a second, much faster time constant. If the step test shows an S-shaped start instead of a clean exponential, cascade two first-order filters (τ_globe and τ_interior).
τ drifts somewhat with temperature and airflow, as discussed.
To validate the match, look at periods of steady change, such as evening cooling with no sun. Filtered air temperature and globe temperature should then run parallel with a nearly constant offset. If the gap widens during ramps and closes at plateaus, τ is wrong.

What is the frequency in your exclamation

It's the frequency of the temperature changes themselves. Any temperature record can be broken down (Fourier decomposition) into sine waves of different periods: the daily heating cycle, passing clouds, a fan cycling on and off. ω = 2π / period. A first-order filter treats each component differently:

Amplitude passed: 1 / √(1 + (ωτ)²)
Phase lag: arctan(ωτ), which as a time delay is arctan(ωτ) / ω

With τ = 11 minutes:

Change	Period	ωτ	Amplitude kept	Time lag
Daily cycle	24 h	0.05	~100%	~11 min
Hourly swing	1 h	1.15	66%	~8 min
Passing cloud	10 min	6.9	14%	~2.4 min

So the globe delays slow changes by almost exactly τ, delays fast changes by less, and shrinks them heavily. A fixed time shift of τ would match only the daily cycle. The first-order filter matches every row in the table, which is why it's the right choice.

Clouds are random occurrences

Yes, but random signals still have frequency content. Instead of discrete sine waves, a random signal is described by its power spectral density: how much variation it has at each frequency. A cloud shadow lasting a few minutes puts most of its energy at periods of minutes. A slow-moving overcast puts it at periods of hours.

The filter is linear and time-invariant, so it acts on each frequency component the same way whether the signal is periodic or random. The output spectrum is |H(f)|² times the input spectrum. That's why matching the globe's filter works for random events too. The cloud row in my table was an illustration of how fast events get treated, not a claim that clouds are periodic.

In your attic, clouds don't reach the globe directly anyway. They change how hot the roof deck gets, and the deck has its own thermal mass, with a time constant of perhaps tens of minutes. By the time cloud effects reach the attic, they've already been low-pass filtered by the roof.

I don’t understand. Most of this

Here it is in plain terms, without the jargon.

The problem: the steel globe is heavy, so it warms and cools slowly, taking about 10 minutes to catch up to a change. The FARS sensor is tiny and responds in seconds. The MRT calculation is based on the difference between the two readings. When the attic is warming, the FARS has already risen while the globe is still catching up, so the difference, and the MRT, comes out wrong.

The fix: make the FARS reading slow in the same way the globe is slow. Each minute, instead of using the raw FARS reading, compute:

new value = old value + 0.1 × (FARS reading − old value)

Each minute this closes 10% of the gap to the real reading. That's how a heavy object warms: fast when the gap is big, slower as it closes. Now both numbers lag the same way, so their difference is right again.

What the rest was about: the talk of frequencies, filters and clouds was all justification for why this simple formula works for any pattern of temperature change: slow daily swings, quick changes, random events. You don't need any of it to use the formula.

Which part would you like me to go back over?

Where did dif eqs come in

Explaining the warming rate law.

The differential equation is just Newton's law of cooling written in symbols:

How fast the globe warms is proportional to how far it is from the surrounding temperature.

Big gap, warms fast. Small gap, warms slowly. In symbols:

τ · (rate of change of T) = T_surroundings − T

It's called a differential equation only because "rate of change" is a derivative (dT/dt). It describes how the temperature moves, not what the temperature is.

The formula I gave you is that same rule taken one minute at a time:

Rate of change = gap / τ
Change in one minute = (1 min / τ) × gap
With τ = 10 minutes, that's 0.1 × gap

So: new value = old value + 0.1 × gap

That's the whole connection. The differential equation says how the heavy globe behaves, and the one-line formula is the step-by-step version you can run on a computer. The 0.1 is simply 1 minute divided by the globe's 10-minute time constant.

I learned derivatives and integrals in calculus. Derivatives or not called different or equations.

Explaining what differential equations are.

You're right that a derivative isn't an equation. A differential equation is an equation that contains a derivative of an unknown function.

In calculus class it usually runs one direction: you're given T(t) and asked for dT/dt. A differential equation runs the other way. You're told something about dT/dt and have to work out T(t) itself.

Here the given information is:

τ · dT/dt = T_s − T

In words: the slope of the temperature curve at any moment equals the current gap divided by τ. The unknown is the curve T(t). The name comes from Leibniz's "differentials," the dT and dt pieces.

You solve it with the integrals you learned, by separating the variables:

dT / (T_s − T) = dt / τ

Integrating both sides gives:

T(t) = T_s + (T₀ − T_s) · e^(−t/τ)

That's the exponential curve the globe follows after a step change. It's also where the 63% comes from: after one τ, e^(−1) ≈ 0.37 of the gap remains, so 63% has closed.

What is T_s

T_s is the surroundings temperature: the temperature the object is heading toward and would eventually settle at if conditions held steady.

For the globe: T_s is the steady-state globe temperature, a blend of the attic air temperature and the radiant temperature of the hot roof deck and other surfaces. The globe is always chasing it.
For the filter on the FARS: T_s is the raw FARS reading, the input the filtered value chases.

The other symbol, T₀, is the starting temperature, where the object was at t = 0 when the change began.

So T(t) = T_s + (T₀ − T_s) · e^(−t/τ) reads as: start at T₀, and close the gap to T_s exponentially, with 63% of it closed per τ.

What is T

T is the object's own temperature at any moment, the quantity that changes over time. That's why it's often written T(t), meaning "T as a function of time."

For the globe: T is the globe's temperature, which is what your thermistor inside reads.
For the filter: T is the filtered output, the slowed-down FARS value.

So the three symbols are:

T₀: where it started
T_s: where it's heading
T: where it is now

When you throw an equation out do you assume that i know t he meaning of the terms

Acknowledging a past mistake and agreeing to define terms.

Yes, too often. I introduced τ, T_s and h before defining them, assuming they were familiar from the context. That was a mistake, especially as the conversation moved further from your calculus.

From here on, when I give an equation I'll define every symbol in it right there, with units.

That will help

Good. If anything I've already sent is still unclear, ask and I'll go back over it with the terms spelled out.

It would also help to label equations like Eq 1

Agreed. Here are the key equations so far, labeled and defined.

Eq 1: Newton's law of cooling, as a differential equation

τ · dT/dt = T_s − T

T: the globe's current temperature (°F or °C)
T_s: the surroundings temperature the globe is heading toward (same units)
dT/dt: how fast T is changing (degrees per minute)
τ: the time constant (minutes)

Eq 2: solution of Eq 1 after a step change

T(t) = T_s + (T₀ − T_s) · e^(−t/τ)

T(t): temperature at time t
T₀: temperature at the start (t = 0)
t: time since the change (minutes)
e: 2.718…, the base of natural logarithms

Eq 3: the filter, Eq 1 taken one sample at a time

T_f,new = T_f,old + α · (T_FARS − T_f,old)

T_f: filtered FARS temperature
T_FARS: raw FARS reading
α: fraction of the gap closed per sample, α = Δt / τ
Δt: time between samples (minutes)

Example: Δt = 1 min and τ = 10 min give α = 0.1.

Eq 4: time constant of the globe shell

τ = ρ · c · t_w / h

ρ: density of the shell material (stainless ≈ 8,000 kg/m³)
c: specific heat, the energy to warm 1 kg by 1 °C (stainless ≈ 500 J/kg·°C)
t_w: wall thickness (0.0015 m)
h: heat transfer coefficient, how easily heat moves between the shell and its surroundings (≈ 9 W/m²·°C)

Result: τ ≈ 670 s ≈ 11 min

I'll label and define equations this way from now on.

You left out the step change

A step change is a sudden jump in the surroundings temperature, T_s, from one value to another at a single moment (t = 0), after which T_s holds steady. On a graph T_s looks like a stair step: flat, a vertical jump, then flat again.

Example: carrying the globe from the 70 °F house into a 110 °F attic. At the moment you set it down, its surroundings jump from 70 to 110 °F and stay there. The globe's own temperature, T, then climbs along the curve in Eq 2, rising from T₀ = 70 toward T_s = 110 and covering 63% of the gap (to about 95 °F) after one τ.

Eq 2 is valid only for this case, a single jump followed by a constant T_s. In the real attic T_s changes continuously. Eq 1, and Eq 3 sample by sample, handle that general case, which is why the filter uses Eq 3 and not Eq 2.

What is equation 1b

Checking which equation the person meant.

I didn't label any equation "Eq 1b," but you may mean the in-between step I showed earlier, when I derived Eq 2 from Eq 1. Labeling it now:

Eq 1b: Eq 1 with the variables separated

dT / (T_s − T) = dt / τ

dT: a tiny change in the globe's temperature (degrees)
dt: the tiny amount of time over which it happens (minutes)
T_s − T: the current gap between surroundings and globe (degrees)
τ: time constant (minutes)

It's Eq 1 rearranged so that everything involving T is on the left and everything involving time is on the right. Integrating both sides then gives Eq 2. Assumption: T_s is held constant, as in a step change.

If you meant something else, tell me where you saw it.

In eq. 1a why did newton think tau was needed

I'm assuming you mean Eq 1; there's no Eq 1a.

Newton didn't use τ. In 1701 he stated the law in words: the rate at which a hot body cools is proportional to how much hotter it is than its surroundings. He didn't write a differential equation. He used the idea to estimate temperatures too high for thermometers of his day, by timing how fast a red-hot iron cooled.

"Proportional to" always needs a constant. In modern form:

Eq 1c: Newton's law with a rate constant

dT/dt = k · (T_s − T)

dT/dt: rate of temperature change (degrees per minute)
T_s − T: gap between surroundings and object (degrees)
k: rate constant (1/minutes)

The constant is needed for two reasons:

Different objects cool at different speeds. A thimble of hot water and a bathtub at the same temperature have the same gap, but the thimble cools far faster. k carries everything about the particular object: its mass, material, size, surface and surroundings.
Units have to match. The left side is degrees per minute and the gap is just degrees, so something with units of 1/minute has to connect them.

τ is just 1/k, a later, convenient repackaging. Writing it as a time makes it intuitive: τ is how long the object takes to close 63% of the gap. Multiplying Eq 1c through by τ gives Eq 1.

I refer to equation one a to indicate that you’ve been leaving steps out that I wanted to ask about

Understood. I've been jumping from one equation to the next and leaving out the steps between them. Here's the derivation from Eq 1 to Eq 2 with every step shown.

Symbols used throughout:

T: globe temperature (degrees)
T_s: surroundings temperature (degrees), held constant, as in a step change
T₀: globe temperature at the start, t = 0 (degrees)
t: time since the start (minutes)
τ: time constant (minutes)
ln: natural logarithm (log base e)
e: 2.718…

Eq 1: start

τ · dT/dt = T_s − T

Eq 1b: separate the variables. Divide both sides by τ · (T_s − T), and multiply both sides by dt:

dT / (T_s − T) = dt / τ

Eq 1d: integrate both sides, from the start (time 0, temperature T₀) to the present (time t, temperature T):

Left side: ∫ dT / (T_s − T) = −ln(T_s − T). The minus sign comes from the chain rule: T enters with a minus sign inside (T_s − T), so differentiating −ln(T_s − T) gives back 1/(T_s − T). Evaluated from T₀ to T, this is:

−ln(T_s − T) + ln(T_s − T₀) = −ln[(T_s − T) / (T_s − T₀)]

Right side: ∫ dt / τ from 0 to t is t / τ, because τ is a constant.

Setting the two sides equal and multiplying by −1:

ln[(T_s − T) / (T_s − T₀)] = −t / τ

Eq 1e: undo the log. Raise e to the power of each side:

(T_s − T) / (T_s − T₀) = e^(−t/τ)

In words: the fraction of the original gap still remaining is e^(−t/τ). At t = τ that's e^(−1) ≈ 0.37, so 37% remains and 63% is closed.

Eq 1f: solve for T. Multiply both sides by (T_s − T₀):

T_s − T = (T_s − T₀) · e^(−t/τ)

Then move T to one side:

T = T_s − (T_s − T₀) · e^(−t/τ)

Eq 2: rewrite the sign. Since −(T_s − T₀) = (T₀ − T_s):

T(t) = T_s + (T₀ − T_s) · e^(−t/τ)

From now on I'll show the intermediate steps like this.

Why 63%

Calculating the remaining fraction at the time constant.

63% is simply what Eq 1e gives when you set the time equal to one time constant.

Symbols:

T: globe temperature (degrees)
T_s: surroundings temperature, constant after a step change (degrees)
T₀: starting temperature (degrees)
t: time since the step (minutes)
τ: time constant (minutes)
e: 2.71828…, the base of natural logarithms

Eq 1e (from before): fraction of the gap still remaining

(T_s − T) / (T_s − T₀) = e^(−t/τ)

Eq 3a: set t = τ. The exponent becomes −τ/τ = −1:

fraction remaining = e^(−1)

Eq 3b: evaluate it. e^(−1) = 1/e = 1 / 2.71828 = 0.368, so about 37% of the gap remains.

Eq 3c: fraction closed

fraction closed = 1 − fraction remaining = 1 − 0.368 = 0.632, or about 63%

Why one τ in particular: there's nothing special about 63% physically. It's a convention. Defining τ this way makes the exponent a clean −1 after one time constant, so τ becomes the natural unit of time for the system. The same calculation at other times (Eq 3c with t = nτ, giving 1 − e^(−n)):

Time	Gap closed
1τ	63%
2τ	86%
3τ	95%
5τ	99.3%

That's why "about 5τ" is the usual rule of thumb for "fully settled."

Close to a gloden ratio

Comparing a famous constant against a nearby value.

It's close, but a coincidence.

Eq 5a: golden ratio

φ = (1 + √5) / 2 = 1.618, so 1/φ = 0.618

Eq 5b: the 63% value

1 − e^(−1) = 0.632

The two differ by about 2%. They come from unrelated ideas:

φ comes from a proportion: the number whose square equals itself plus 1 (x² = x + 1). It shows up in self-similar shapes and Fibonacci sequences.
e comes from continuous change: the limit of (1 + 1/n)^n as n grows, which is what you get when something grows or decays at a rate proportional to its own size, as in Eq 1.

No formula connects 0.632 and 0.618. They just land near each other, as many numbers between 0.6 and 0.65 do.

But tau is loaded with information

Yes. τ packs every physical detail of the object and its surroundings into a single number. Repeating Eq 4 in a more general form:

Eq 4a: time constant as storage over conductance

τ = C / G = (m · c) / (h · A)

C: heat capacity, the energy to warm the whole object 1 °C (J/°C), equal to m · c
m: mass (kg)
c: specific heat of the material (J/kg·°C)
G: thermal conductance, the heat flow per degree of gap (W/°C), equal to h · A
h: heat transfer coefficient, combining radiation and convection (W/m²·°C)
A: surface area (m²)

So τ carries three kinds of information:

Material: density and specific heat (stainless vs copper)
Geometry: wall thickness and surface area (thin shell vs solid ball)
Environment: h, which depends on surface emissivity, temperature and air movement

The useful consequence: your globe's material and geometry are fixed, so any change in a measured τ comes from h, meaning the environment. Rearranging Eq 4:

Eq 4b: back out h from a measured τ

h = ρ · c · t_w / τ

ρ: density (kg/m³)
t_w: wall thickness (m)

For example, if τ measured with the solar fan running comes out shorter than τ with it off, the difference tells you how much the fan raises air movement around the globe. That's an indirect air-speed measurement you get for free.

The catch is that measuring τ needs a clean step change, and the attic rarely provides one on its own. You'd create them deliberately, by shading the globe or moving it.

Interesting but too much information

Understood. I'll keep answers shorter and add tangents only if you ask for them.

Starting to understand. Wiil continue. I am slow and my math has deteriorated

Your questions have been catching real gaps: missing definitions, skipped steps, and loose terms like "frequency" and "step change." That's how this material gets understood, and I'll keep to that pace. Pick it up whenever you're ready.



