---
name: 737-approach
description: Use for an airborne arrival, descent preparation, ILS setup and capture, and stabilized-approach checks in the Boeing 737-800.
---

# Boeing 737 arrival and ILS approach

## Prepare while maintaining safe flight

- Load `737-checklist`, `737-landing` and `737-go-around`. Read the current approach chart and the aircraft's approach, ILS landing, and autoland/rollout procedures before intercept. Interleave preparation with flight-instrument and autoflight checks; do not change a working altitude/heading hold merely to match a phase label. An empty FMC route does not prevent a radio ILS; do not select LNAV without a valid route.
- Read the live descent and approach checklists. Verify pressurization landing altitude, landing performance/reference speeds, approach briefing, required lights, altimeters, minimums and autobrake as each item requires. Mark each confirmed applicable item using the live identifiers; reading the checklist is not completion.
- Brief the runway, ILS frequency/identifier, inbound course, cleared intercept altitude, distance source, minimums, and missed-approach route/altitude. Keep altitude constraints separate from calculated glidepath checks and from the minimum descent/decision altitude.
- Obtain QNH from an available authoritative weather or scenario source; a generic airport page is not a weather observation. Never guess pressure or adjust it to make the ILS geometry agree. If unavailable, report the limitation, keep the existing setting explicitly unverified, and maintain safe flight rather than inventing landing prerequisites.
- Set BARO minimums to the published decision altitude AMSL, not the parenthesized height above threshold. Use a published DH only with the appropriate supported radio-height reference. Terrain height AGL is neither runway-relative height nor a dedicated radio-altimeter indication. Verify the actual minimums mode and value; if no read-back is available, report the limitation rather than claiming verification.
- Obtain landing weight, flap/VREF selection and speed correction from the current performance/CDU data. Verify the accepted selection, then the MCP target. Respect configuration-dependent maneuver speeds and flap limits; do not slow a clean aircraft to a landing-configuration speed. Extend flaps progressively as scheduled. Do not set a fixed stabilizer-trim number to prepare an automated approach.

## Verify navigation and intercept geometry

- Tune the required receivers to the charted ILS, verify identifiers and set both courses as applicable. Confirm valid localizer/glide-slope indications; zero deviation without a valid signal is not capture.
- Identify what each displayed distance measures: ILS DME, a separate VOR DME, and threshold distance are not interchangeable. Use the chart's stated source and offsets; if the required distance is unavailable, report it rather than substituting an unrelated DME. Do not retune a receiver needed for coupled guidance without an approved alternative.
- For a charted 3° path, a rough check is threshold elevation plus threshold-crossing height plus about 320 ft per NM to threshold; expected descent rate is approximately groundspeed times 5.3 ft/min. These are cross-checks, not authority to violate a procedure altitude. Do not diagnose QNH or a bad glide slope from mismatched distance references.
- Intercept from below at the charted/cleared altitude, with a suitable localizer intercept angle, normally no more than 30°. Being below the glide slope before intercept is normal: maintain the protected level path until the beam approaches. Do not climb to chase it or initiate a go-around solely because it is still above you.

## Capture and configure

1. Verify the intended CMD channel, flight directors, thrust mode, speed and altitude targets, and the actual stable flight path. Check current states before pressing toggle controls. Arm APP once under the documented capture conditions, and verify arming separately from active capture. Unknown mode codes do not establish G/S capture; report unresolved feedback while maintaining a safe verified flight mode.
2. Verify localizer capture from active VOR/LOC and valid lateral guidance. Continue checking flight instruments and glide-slope trend while maintaining the cleared altitude; APP lit or localizer captured alone does not command glide-slope descent.
3. At the live procedure's glide-slope-alive condition, select gear DOWN, verify three independent safe gear indications, select flaps 15 within limits, set both engine start switches CONT, and ARM the speedbrake. Verify the actual flap state and the separate SPEEDBRAKE ARMED indication. Interleave instrument reads and mark only confirmed triggered items.
4. At actual G/S capture, verify active G/S and an appropriate descent on successive reads. Select the intended landing flap detent and corrected VREF target according to the procedure. Set the missed-approach altitude only at its prescribed condition, then immediately verify G/S remains active; a selected higher altitude must not replace the glidepath.
5. Continue with `737-landing` promptly after capture. By 1,000 ft above runway elevation, or the stricter applicable gate, require correct lateral/vertical path, landing configuration, safe target speed, appropriate thrust and a steady descent, normally no more than 1,000 ft/min unless specifically briefed. Observe the applicable decision altitude and required visual references. If unstable, unable to capture safely, or unable to verify required landing modes, use `737-go-around`; do not repair the approach with large turns or repeated mode toggles near the runway.
