# Vacuum-Insulated Window Prototype Session (2026-12-28)

Summary of the vacuum-insulated window prototype discussion from the December 28, 2026 voice conversation.

## 1. Design Target

- **Gap:** 1 mm between glass panes.
- **Vacuum level:** 0.001 torr.
- **Pre-purge:** Argon pre-purge before pump-down. Argon is inert, permeates more slowly than air, and provides a graceful failure mode since it has roughly 40% lower thermal conductivity than air.
- **Radiation control:** Low-e coating is the critical insulation lever once gas conduction is eliminated.

## 2. Pump and Service Model

- **Ownership:** The homeowner does not own a vacuum pump. A regional service technician owns the pump and re-evacuates windows periodically.
- **Service pump:** Two-stage oil-sealed rotary vane pump (Edwards RV3/RV5/RV12 class, ~1.5e-3 torr ultimate vacuum; roughly $1,400 used, $3,000-$5,000 rebuilt).
- **Argon supply:** Cylinder cost is trivial (~$20-$30 per 100 cu ft, enough for hundreds of service calls per cylinder).
- **Vacuum floor:** A roughing pump reaching a few microns is sufficient because argon handles the remaining conduction work.
- **Oil backstreaming and service port:** Oil backstreaming is managed with a getter cartridge in a side chamber sealed by an O-ring face seal, so the main window vacuum never sees atmosphere. Service access uses a brass needle valve with a PTFE seat behind the window trim.

## 3. Pressure Monitoring

- **Cadence:** Annual checking is sufficient; no continuous monitoring.
- **Sensor and readout:** Passive NFC tag (credit-card style, ~20-30 cents in volume) paired with a mechanical threshold switch (small bellows or Bourdon tube flipping a contact at 0.01 torr) that stores the last state and cycle count. The homeowner taps a phone to the window to read a number.
- **Rejected approach:** Piezo sensing is dynamic-only and was dropped.
- **Ultra-low-cost fallback:** A purely mechanical red-flag piston indicator exists at under a dime, but it gives no numbers.

## 4. Support Pillars

- **Material and process:** Silica aerogel made via a freeze-dried route (not supercritical) for cost. Freeze-drying produces a denser skin, higher stiffness, and ~30% of supercritical insulation performance, which is adequate for 1 mm pillars.
- **In-house cast-and-slice:** Cast sol-gel from TMOS/TEOS in capillary tubes, freeze-dry, then score and snap at 1 mm intervals like breaking chocolate.
- **Placement jig:** Drilled acrylic or aluminum plate on a 50 mm grid; press-fit pillars into the holes, place on the pane, and lift the plate away.
- **Bonding progression:**
  - UV adhesive for assembly stability only.
  - Low-temperature glass frit (400-500°C) as the permanent bond.
  - Femtosecond laser welding as the long-term qualification target (zero outgassing).
- **Testing phases:**
  - **Phase 1:** Crush strength at 2:1, 3:1, and 4:1 aspect ratios, fracture behavior, thermal conductivity, and outgassing over a week.
  - **Phase 2:** Frit-bonded single pillars on scrap glass subjected to 100 thermal cycles from -20°C to 80°C.
  - **Phase 3:** Sealed 1-inch pane with service valve, argon purge, and month-long pressure decay monitoring.

## 5. Extreme Environment Note

- Near a SpaceX launch facility (160+ dB acoustic environment), vacuum-insulated windows are disqualified; a conventional wider-gap argon IGU is preferred.
- This is a boundary test, not a real target use case.

## 6. Open Questions Carried Forward

- Glass surviving 100 kN/m² atmospheric load at scale without spacers.
- Aerogel pillar crush resistance under load.
- Multi-pillar laser welding with realistic gap tolerance.
- Prototype pump-down pressure decay over time.
