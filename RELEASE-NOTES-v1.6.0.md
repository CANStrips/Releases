# CANStrips v1.6.0 — update notes

Three versions of the same update: a GitHub release, short social media posts, and a website changelog entry.
Download: `CANStrips-Setup-v1.6.0.exe`

---

## 1. GitHub release

**Title:** CANStrips v1.6.0 — position layouts, controller breaks, runway safety locks and intersection departures

**Body:**

CANStrips is an electronic flight-strip board for VATSIM controllers in the Winnipeg FIR. This release changes how each position's board is laid out. It adds a controller break handover, locks clearances while a runway is unsafe (wake turbulence, or traffic on the runway), and adds intersection departures to the runway map.

### New
- **CNT BRK (controller break).** This button replaces FEED FILE, which has moved into SETUP. It hands your bays to another position while you're on break.
  - TWR can hand over to GND or DEL, GND to TWR or DEL, and DEL to GND or TWR.
  - TWR and DEL can only hand over to each other while GND is offline.
  - While you're on break the button shows a green **ON BRK**. Tap it to ask for your bays back. The other controller sees **RQST CNTL** and a handover popup, the same one as when a position logs on.
- **Intersection departures on the runway map.**
  - Each place a taxiway meets a runway has a green-on-black button.
  - A list on the right shows every intersection with the runway length left. RWY 18 from P (6,200 ft), RWY 13 from B (5,700 ft) and RWY 31 from V (5,200 ft) are the published figures. The others are measured off the board's map and marked ≈.
  - Picking an intersection fills in the strip's INTXN and RWY. The strip shows a green **INT** box with the taxiway letter.
- **New PUSH/START bay, linked to EuroScope.** It sits between GEN-CL and GROUND.
  - Moving a departure into PUSH/START sets STUP in EuroScope.
  - The RWY box in PUSH/START switches between STUP and PUSH.
  - Moving the strip on to GROUND sets TAXI.
- **Traffic on the runway.** When a strip in GROUND has a runway picked under RUNWAY on the hold short map, its box shows **ON** and the aircraft counts as being on that runway.
  - Arrivals for that runway turn red with **TRAFFIC ON RWY**, in SEQ ARRIVAL and in the runway bays.
  - Their **LAND** button is locked until the runway is clear. An existing landing clearance can still be cancelled.
  - The runway counts as clear again once the strip leaves GROUND or its box changes to a hold short.
- **Go around.** The LAND button on an arrival now has a third step: LAND, then a green ✓LAND, then a flashing red **GO ARND**.
  - Going around starts the arrival's overshoot wake timer, so departures behind it on the runway wait the right time.
  - Tap GO ARND again to go back to LAND. It also clears by itself when the strip leaves the runway bay.
- **Scrolling with a pen or finger** now works in every bay. Swipe up or down to scroll, or swipe sideways, or press and hold, to drag a strip.

### Changed
- **Board layouts follow who's online.**
  - **DEL and GND** share one ground screen:
    - Left: RWY 31/13, SEQ DEP, LOCAL.
    - Middle: RWY 18/36, PUSH/START (4 strips), GROUND (5 strips).
    - Right: GEN-CL and PDC DEPARTURES.
  - **TWR** has its own board:
    - RWY 31/13 is 4 strips tall and RWY 18/36 is 5.
    - GROUND sits under TWR CONFIG.
    - There's no GEN-CL, PDC or PUSH/START.
  - There are three combined layouts:
    - **TWR+GND**: TWR covering GND while DEL is online.
    - **TWR COMBINED**: TWR working every position.
    - **GND+DEL**: one covering the other, on the same screen.
- **Wake turbulence timer.**
  - The timer only runs once a departure is in a runway bay.
  - While it runs, the strip is red. Take-off clearance, the ▶ button and dragging to AIRBORNE are all blocked until the time is up.
  - Departure intervals:
    - Super then heavy: 2 min.
    - Super then medium or light: 3 min.
    - Heavy then medium or light: 2 min.
    - Medium then light: 2 min.
- **Hold short box.** Picking a runway on the map now shows **ON** (the aircraft is on the runway) instead of HS. The taxiway buttons beside the map are gone: tap the taxiway on the map itself.

### Removed
- **Southport (CYPG) departures** no longer appear on the Winnipeg board, because Winnipeg TWR doesn't control Southport. CYPG flights landing at Winnipeg still show as normal arrivals. Any old CYPG strips left in LOCAL are cleared automatically.

### Installing
Run `CANStrips-Setup-v1.6.0.exe` over your current version. It updates the EuroScope plugin and the board app. Restart EuroScope, then type `.canstrips`. The live board server doesn't need any change.

*For flight simulation only. The maps are simplified drawings, not for real-world navigation.*

---

## 2. Social media

**Long post (Facebook / Discord announcement):**

> ✈️ **CANStrips v1.6.0 is out!**
>
> A big update for Winnipeg FIR controllers:
>
> 🟢 **Intersection departures.** Tap a green taxiway button on the runway map, see the runway length left, and the strip shows INT + taxiway.
> 🛑 **Traffic on the runway.** Mark a GROUND strip ON a runway and arrivals for it turn red with TRAFFIC ON RWY. LAND stays locked until the runway is clear.
> 🔁 **Go around.** Tap a green ✓LAND and it flashes GO ARND, starting the overshoot wake timer.
> ☕ **CNT BRK.** Hand your bays to another controller for a break, then ask for them back with one tap.
> 🌀 **Stricter wake turbulence.** The timer now starts in the runway bay and blocks T/O and moving to AIRBORNE until the spacing is met.
> 🧭 **New layouts** for DEL, GND and TWR, plus combined TWR+GND, TWR COMBINED and GND+DEL screens.
> 🚦 **New PUSH/START bay** linked to EuroScope. STUP and PUSH from the strip, and TAXI when it moves to GROUND.
> ✍️ **Pen and touch scrolling** in every bay.
>
> Download v1.6.0 and run the installer over your current version. Flight simulation only.

**Short post (X / Bluesky, under 280 characters):**

> CANStrips v1.6.0 ✈️ Intersection departures on the runway map, TRAFFIC ON RWY landing locks, wake timers that block T/O, new DEL/GND/TWR layouts and EuroScope STUP/PUSH from the strip. Update now! #VATSIM #WinnipegFIR

---

## 3. Website changelog

### v1.6.0 — December 14, 2026

- **New:** CNT BRK hands your bays to another position for a break, then gives them back. (FEED FILE has moved into SETUP.)
- **New:** Intersection departures on the runway map: green taxiway buttons, a list with the runway length left, and a green INT box on the strip.
- **New:** Go around: tap a cleared-to-land arrival's green ✓LAND and it flashes GO ARND, starting its overshoot wake timer.
- **New:** Traffic on the runway: a GROUND strip marked ON a runway turns arrivals for it red (TRAFFIC ON RWY) and locks their LAND button.
- **New:** A PUSH/START bay that sets STUP or PUSH in EuroScope, and moving to GROUND sets TAXI.
- **New:** Pen and touch scrolling in every bay.
- **Changed:** Each position has its own layout, plus three combined layouts (TWR+GND, TWR COMBINED, GND+DEL).
- **Changed:** The wake turbulence timer only runs in the runway bays, and blocks T/O, ▶ and dragging to AIRBORNE until the spacing is met.
- **Changed:** The departure wake intervals are super→heavy 2 min, super→medium/light 3 min, heavy→medium/light 2 min, and medium→light 2 min.
- **Changed:** A runway picked on the hold short map shows as ON. The taxiway button grid has been removed; tap taxiways on the map instead.
- **Removed:** Southport (CYPG) departures no longer appear on the Winnipeg board.
