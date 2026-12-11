# F16V-PoBit V3.1 Release Notes

**Updates:**

- **DCS Compatibility:** Updated integration for DCS World 2.9.33, including navigation, route imports, and aircraft-system interfaces.
- **PW-220 / PW-229 Visual Packages:** Added the PW-220 engine option. Updated nozzle geometry, intake details, metal finishes, heat-weathering effects, and internal liners. Both variants now share consistent nozzle animations while retaining their individual appearance.
- **Scorpion HMD:** Added a complete air-to-air missile DLZ beside the altitude readout, including range and closure cues, Rmin/Rmax, Raero/Ropt, maneuvering zones, A/F-pole information, launch timers, and datalink indications for supported missiles.
- **Beast Loadouts:** Expanded single- and dual-bomb options, including additional inboard-station configurations for GBU-38, GBU-54, GBU-12, CBU-103/105, and BDU-50 LGB. Added further BRU-57 dual GBU-12 configurations.
- **FCR ECM Status:** Added an ECM status readout to the FCR page, synchronized with the HUD. Available on the stock MFDs and CPD.
- **ALQ-213 Display Export:** Added an independent monitor output for the two-line ALQ-213 display, sharing the cockpit page content and brightness settings.
- **Exterior Configuration Options:** Added NO IFF and ECM lights & Link16 exterior options, together with country and Block presets.
- **Visual Installer:** Expanded aircraft presets and engine selection. Updated animated model previews, component detail views, selection indicators, and preview materials.

**Fixes:**

- **SMS and Mixed Loadouts:** Fixed overlapping weapon configurations when selecting GBU-54, missing GBU-54 identification text, and duplicate or incorrect zero-quantity air-to-air inventory rows. Improved weapon-family separation during TYPE/STEP selection and loadout changes.
- **Target Programming and Rearming:** Corrected SDB PRE target handling and stale target validity after rearming. Improved dual WCMD rack handling when changing between weapon types.
- **HUD / CPD / MFD:** Restored the TPOD reference diamond and corrected premature SPI suppression and duplicate target indications during weapon-power and targeting-mode transitions. Fixed a HUD page-loading error that could cause overlapping release symbols and limit indications. Moved FCR ECM text clear of the DCLT menu.
- **Targeting Display Stability:** Improved HUD and Scorpion target projection during aircraft movement. Removed an additional layer of Maverick AUTO display smoothing to improve seeker-cue responsiveness.
- **Scorpion HMD and NVG:** Corrected brightness-knob response and reduced excessive glow on colored symbols under NVG. Updated head and neck animation links, NVG light placement, and canopy reference-mark orientation.
- **Display Brightness:** Fixed CPD, ATD, and map brightness settings being unexpectedly changed by subsequent HUD DAY/AUTO/NIGHT switching. Manual brightness and contrast adjustments remain available.
- **Engine Operation and Sounds:** Corrected idle nozzle positions and cockpit nozzle-gauge synchronization. Added smoother movement between idle and military power, including gradual reopening when reducing throttle. Improved external opening/closing sound handling and removed obsolete cockpit sound definitions.
- **Models and Materials:** Corrected mirrored NO PUSH markings, nozzle-leaf overlap, internal liner interference, and unwanted skin coverage on duplicated engine surfaces. Updated AUX preview materials and UV handling, along with PIDS visibility and lens rendering.
- **Component Activation and Installation:** Made the installer’s applied selection determine which modules activate. Prevented leftover files from activating unselected ATD or other components. Fixed a configuration-reading error that could interrupt F-16C registration, and improved cleanup when changing or uninstalling components.
- **Stability and Resource Usage:** Addressed an identified graphics-state caching issue that could cause crashes during cockpit loading. Reduced duplicate visual resources and engine-package size through shared models, optimized texture atlases, and lossless resource storage.
