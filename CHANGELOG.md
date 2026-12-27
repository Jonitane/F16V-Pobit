# F16V-PoBit V3.54 Release Notes

**Updates**

- **Rear-seat HUD TV** Hold TEST for five seconds to toggle between background video and HUD symbology alone. To switch back, move the selector out of TEST and hold TEST again for five seconds. A short test still shows the grayscale pattern and crosshair.

**Fixes**

- **F-16D fixed slots** When the aircraft owner has confirmed a two-seat configuration but the slot list shows only the pilot, you can request the rear seat under the same aircraft number. The list refreshes when the second seat appears. Owner approval, any required password and server confirmation still apply.

## How to update

Both crew members should use **V3.54 Release**. Close DCS World, check for updates and select **Download and install**. Only Core changes from V3.53. For a new installation, extract the [V3.53 complete package](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/download/v3.53/POBIT_F16V-V3.53.zip) and check for updates.

---

# F16V-PoBit V3.53 Release Notes

**Updates**

- **Digital Altimeter** Both seats now support the optional instrument. Altitude updates at 50 Hz in normal operation. White digits follow the instrument brightness control. Cold starts begin in STBY. Select ELEC after power-up for altitude tracking. In standby, altitude holds while pressure remains adjustable.
- **F-16D helmet displays** Each seat uses its own helmet selection with JHMCS, Scorpion HMD or Scorpion NVG. Rear-seat HMCS brightness now has key and axis bindings.
- **Cockpit flags** The [flag library](https://github.com/Jonitane/F16V-Pobit/releases/tag/national-flags-v2) adds 25 designs for a total of 55. The US flag is included. Download the others as needed.
- **ATD** R2 on the TAC page cycles through normal, PRI, PRI with U, and U. Unknown contacts now use a green U.
- **Exterior** Updated the paint finish on the dorsal spine, tail housing and conformal fuel tanks.
- **Installer 1.0.27** Added the Digital Altimeter option and a link to the [English and Chinese manual](https://jonitane.github.io/F16V-PoBit-Downloads/).

**Fixes**

- **F-16D multiplayer** Corrected seat switching and rear-seat requests in fixed slots. Explicit mission settings take priority, while AUTO and unspecified options follow the aircraft owner's preferences.
- **Fuel display** The CPD page selector, bottom label and SMS fuel bar now read FUEL. Fuel quantity selectors in the standard and CPD cockpits now include CFT markings. Each seat retains its FUEL page selection independently. The page buttons and physical selector no longer move each other.
- **Installation and recovery** Corrected Windows 10 access to legacy drag chute folders. When DCS restores the original cockpit model, the installer can verify the original or its backup before rebuilding.

## Installation

Close DCS World and keep your installer folder and backups. From V3.5 onward, check for updates and upgrade the installer to **1.0.27** first. After it restarts, check again and select **Download and install**. To use the new instrument, select **Digital Altimeter** in the update list and enable it under **Cockpit equipment**. Deselect CPD to see the altimeter. Confirm **V3.53 Release**.

For a new installation, extract the [V3.53 complete package](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/download/v3.53/POBIT_F16V-V3.53.zip) and run `F16V-PoBit.exe`.

---

# F16V-PoBit V3.5.4 Release Notes

**Updates**

- **Installer 1.0.18** The installer checks older component copies after an update. It removes a copy only when it matches a known release, no installation references it and the replacement is confirmed. It preserves modified folders, unknown files and original backups.
- **Update downloads** The installer can switch to a second catalog address if the first fails. Retrying keeps usable downloads and your selections.

**Fixes**

- **Cockpit textures** Shared Resources can now use matching TGA or DDS cockpit textures. If an archive is missing or unreadable, the installer checks other available sources.
- **F-16D throttle** Rapid throttle movement when flying solo or returning to solo flight could trigger an alignment prompt and block input. Small hardware axis movements could also override rear-seat keyboard throttle commands. Both issues are addressed. Two-crew handover protection remains in place.
- **Crew changes** Brief crew list changes as the other pilot leaves are less likely to reset instruments and controls repeatedly.

## How to update

Close DCS World and keep your installer folder and backups. Starting with V3.5, check for updates and upgrade the installer to **1.0.18** first. After it restarts, check again and select **Download and install**. Confirm **V3.5.4 Release**.

For a new installation, extract the [V3.5.3 complete package](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/download/v3.5.3/POBIT_F16V-V3.5.3.zip) first, then follow the update steps above.

---

# F16V-PoBit V3.5.3 Release Notes

**Updates**

- **F-16D** In single player, the throttle responds to your next axis input after a seat change without an alignment prompt. In multiplayer, fixed slots set to Auto use the aircraft owner's preferences for unspecified equipment.
- **Scorpion HMD** Identified flight members appear in blue. Other friendly aircraft appear in green within 80 nautical miles. The display also shows valid Link 16 surveillance tracks.
- **Installer 1.0.17** Required updates stay selected for both local and online packages. Optional components can still be deselected.

**Fixes**

- **Two-seat displays** Restored the rear HUD TV and right MFD repeater. Improved cursor tracking between seats and corrected targeting pod jumps after cursor zero.
- **CPD FULL** Corrected fuel routing, transfer indications and tank quantities. The display now distinguishes empty external tanks from missing tanks.
- **Pilot motion** Corrected head and neck position and restored the rear pilot's hand movements when toggling night vision or the visor in multiplayer.

## Installation

Close DCS World and keep your current installer folder and backups. For V3.5, V3.5.1 or V3.5.2, select **Release** if prompted and check for updates. Update the installer to **1.0.17** first. After it restarts, check again, include F-16D and Pilot Motion if offered, and select **Download and install**. Confirm **V3.5.3 Release**.

For a new installation, extract the [complete V3.5.3 package](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/download/v3.5.3/POBIT_F16V-V3.5.3.zip) to a writable folder outside DCS World and run `F16V-PoBit.exe`. The [English and Chinese manual](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/download/v3.5/POBIT_F16V-V3.5-User-Guide.html) is available separately.

---

# F16V-PoBit V3.5.2 Release Notes

**Updates**

- **CPD FULL** Fuel lines and valves now follow the fitted wing tanks, centerline tank and conformal fuel tanks. A fitted CFT still shows its closed valve when transfer is off.
- **Pilot motion** Updated torso, head and arm movement in both seats and in external views. Changing seats clears the previous crew member's body and hose offsets.

**Fixes**

- **F-16D rear seat** Raising or lowering the seat now moves the viewpoint in the same direction. The front seat keeps its original travel.
- **Ejection** The F-16D rear seat and its fittings now disappear from external views when the rear crew member ejects. The fixed rails stay in place.

## Install the update

Close DCS World. Open your V3.5 or V3.5.1 installer, choose **Release** if prompted, and check for updates. If the installer updates to 1.0.13, let it restart and check again. Select **Download and install** and keep Core, Shared Resources and DataLink selected together. Include the F-16D and Pilot Motion updates. An existing copy of DataLink 1.54 is reused.

Confirm **V3.5.2 Release** after updating. For a new installation, extract the [V3.5.1 complete package](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/download/v3.5.1/POBIT_F16V-V3.5.1.zip) and check for updates. The [English and Chinese user guide](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/download/v3.5/POBIT_F16V-V3.5-User-Guide.html) is a separate download.

---

# F16V-PoBit V3.5.1 Release Notes

**Updates**

- **Installer 1.0.13** The installer checks for its own update first and restarts before checking components. It now uses the Release channel only. Export all saved presets for an aircraft in one JSON file, preview conflicts and missing equipment, and import without replacing existing defaults.
- **CPD FULL** Select FULL from the format menu to see tank quantities, fuel flow and transfer status. Use the page controls to set external tank priority and manage CFT transfer.
- **F-16D** Updated the rear canopy, seat-specific cockpit controls and crew displays. Rear-seat mask and night vision movements are synchronized. A player in the rear seat takes control of pilot movements.
- **Aircraft configuration** Updated internal fuel capacity for the F-16D, including the aircraft without a rear crew member. The single-seat aircraft retains its existing capacity.

**Fixes**

- **F-16D installation** Fixed an error that could roll back installation when the Scorpion HMD was selected without NVG.

- **Cockpit equipment** Corrected missing single-seat instruments with some equipment combinations. Fixed flag selection and improved feedback when a preset requires unavailable equipment.
- **Multiplayer** Improved equipment selection for fixed slots and dynamic spawns. Updated rear-seat joining and cockpit refresh after changing seats.
- **Displays** Corrected fuel indications and button response on FULL. Fixed the black kneeboard after entering the F-16D or changing seats.

## Update the installer in V3.5.1

Close DCS World and check for updates in your existing folder. Allow installer 1.0.13 to restart. If you already have V3.5.1, your components stay in place.

## Updating from V3.5

1. Close DCS World. Keep the V3.5 installer folder, records and backups. In installer 1.0.5, choose **Release** and select **Check for updates**.
2. Allow installer 1.0.13 to download and restart. If no new check starts, select **Check for updates** again.
3. Select **Download and install** for Core, DataLink and F-16D. Keep Shared Resources selected with Core. An existing copy of Shared Resources 1.79 is reused.
4. Confirm that the installer shows **V3.5.1 Release**. The Core component has its own version number, 3.51.8.

V3.5 is the starting point for this update. Earlier installers may report an incompatible catalog. For a new installation, use the [V3.5.1 complete package](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/tag/v3.5.1). The [English and Chinese user guide](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/download/v3.5/POBIT_F16V-V3.5-User-Guide.html) is a separate download.

---

# F16V-PoBit V3.2 Release Notes

**Updates:**

- **Installer:** Save and recall component profiles, review pending changes and reuse local files when re-enabling components. The installer now shows the installed release beside the product name. The V3.2 package includes installer 1.0.1.
- **Cockpit:** Updated the HD cockpit textures, CPD surfaces and Scorpion helmet resources. HD cockpit textures and CPD can be selected independently.
- **WarHud:** The previous styles are now a single WarHud option above CPD. It uses the CG model.
- **Displays:** Updated HUD, HMD and CPD symbol positioning. The CPD map starts at brightness 012 and contrast 053. FLY starts at GRAY brightness 022 and contrast 085. Press CRS to view the overall brightness.
- **Avionics and stores:** Updated the DataLink connector for DCS World 2.9.34.31370, added the IRIS-T loadout icon and spread out GBU-53 preparation when carrying multiple stores.

**Fixes:**

- **CPD:** Corrected missing waypoint and target markers, incomplete colored text on SMS and the FLY background brightness control.
- **Weapon pages:** Revised video switching on WPN, restored the Maverick MAN/AUTO controls and fixed sensor-of-interest selection for AGM-84 when CPD is absent.
- **Lighting and night vision:** Restored the AUX tail lights and kept ASPIS II status lights independent of panel backlighting. The night vision display switches off earlier when raising the Scorpion goggles.
- **Component changes:** Improved handling of shared cockpit and helmet files when changing selections. ATD can be used without CPD.

Close DCS before updating. Keep your existing installer folder, records and backups. Let the installer update and restart first. If automatic checks are off, choose **Check for updates**. Review the components, then choose **Download and install**. For a fresh installation, extract the entire V3.2 archive and run `F16V-PoBit.exe` inside the extracted folder.

---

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
