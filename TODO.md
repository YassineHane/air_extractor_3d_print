TODO list

- [x] Design ring connector with 0.32mm gap (transparent film is 0.3mm)
- [x] Test print with previous design
- [x] Design utility gutter with up-to-date radius for the transparent sheet.
        Keep in mind to have a 0.33mm (transparent film is 0.3mm) clearance for the transparent sheet
- [x] Test small print with previous design
- [x] Test full-size print wiht previous design
- [x] Design gutter addon for connector ring
- [x] Add rotation-latch design into the connector ring (later dropped in favour of the plug pegs)
- [x] Test the connector ring rotation-latch design (dropped)
- [x] Design plug connexion system for the connector ring
- [x] Make plug connector smaller to print for better fit
- [x] Make transparent sheet blocker in connector ring smaller (currently cannot fit the paper through because of warping in print)
- [x] test print
- [x] Design leg for connector ring (3mm thick)
- [x] Change the gutter position and height in the leg
- [x] Make feet connector sturdier
- [x] Design printer output angled connector
- [x] Increase feet size: not needed for now, current feet hold the weight (revisit if a joint sags)
- [ ] Make the peg fit reproducible (pegs print lying flat, too tight, varies from peg to peg):
        try a thickness that's a whole number of 0.2 mm layers (2.6 / 2.8 mm), or print upright with supports.
        The 4 long hose-end pegs (peg_long_hose_end, 53.2 mm) use the same 2.70 mm section: test one first
- [x] Rigidify the cleat lip with an end wall: short cleats 2 mm (cleat_short, x18), hose-end cleat 3 mm;
        the vertical run 2 cleats stay wall-less (cleat_vertical_run, x5) because their tongue fills the groove
- [x] Hose-end joint r1_u01: run adapter gets a 10 mm plug into the leg bore (2 mm wall, 0.2 mm clearance) and
        4 long flush pegs through adapter + leg + ring; both hose adapters at 512 segments (STLs in ready_to_print/)
- [ ] Test print the hose-end joint: plug fit in the leg bore (PLUG_CLEAR in build_printer_hose.py) and long peg fit
- [ ] Print and glue printer_adapter_cradle (crescent under the printer output connector, holds up the
        printer hose adapter's flange; built by build_printer_hose.py, CRADLE_* parameters): print standing on its
        front face with a brim, glue it with the adapter in place so it sits flush under the flange
- [ ] Print and glue printer_adapter_guide (centring sleeve in the printer connector's outlet bore, 8 mm sticking
        out into the printer hose adapter; GUIDE_* parameters in build_printer_hose.py): print as exported
        (chamfered tip up), try it dry in both bores, then glue it in up to the groove
- [x] Add the 4 peg holes to the elbow rings (standard ring holes, in elbow_connector.blend and in the
        3 elbow models of room_layout.blend; STLs in ready_to_print/elbow_connector{,_twist,_side}.stl)
- [ ] Design angle connector: elbow_connector.blend is still a draft (redesign)
- [ ] Design fan interface connector (later): 60 mm 5 V fan with its frame cut off, rotor in a
        ring-sized housing, blade-tip clearance = bypass, tuned in test runs
- [ ] Decide booster positions by testing: airflow at the window with no booster,
        1 at mid-route, then 2 at 1/3 and 2/3
- [ ] Booster power: tap the chamber LED line (24 V) with a Y-splitter on its connector, then a 24 V -> 5 V
        step-down converter. Measure the LED line first, set the converter to 5.0 V before connecting the fans,
        run 24 AWG two-core wire in the gutter's wire channel. Fallback: USB charger on the printer's power strip
- [ ] Find a way to make the K1C rear fan run during every print (ideally 100%; stock firmware only
        switches it on above ~35-37 °C chamber temperature, and nothing in the current slicer settings turns it on)
- [ ] Convert ring_connectors_v4_cleaned.blend and utility_gutter.blend from metres to the mm setup
        (unit scale 0.001, scale objects and positions x1000 without applying, auto-merge 1.0),
        check by re-exporting utility_gutter.stl in mm
- [ ] Update the ring diagram to the v4 sizes (Ring 1 Ø64.1166, Ring 4 Ø79.092) and write documentation/ring_connector.md
- [ ] Later: inline switch and/or speed control for the boosters (lower the converter's output voltage
        or use a small PWM fan controller; a plain potentiometer in series would run hot)
- [ ] Later: window-end adapter
- [ ] Later: LED add-on for the gutter
