# dtune

Tuning assistance for satellite communications.

## Overview
`dtune` is a **CUI** (command-line interface) tool designed for satellite communications.

It performs Doppler correction for **both** the uplink and the downlink. In "RX-fixed" mode, the tool reads the downlink frequency from your radio, calculates the Doppler shift, and automatically sets the uplink frequency. In "TX-fixed" mode, it reads the uplink frequency from your radio and sets the downlink frequency accordingly.

Note that `dtune` does not support loop testing. Instead, it calculates an offset value—based on the frequencies you manually adjusted during a loop test—which is then used for subsequent operations.

These offsets are saved in a file named `Calibr.csv`. At startup, the default offset is read from `Calibr.dat`.


## Requirements
- `predict` (server mode)
- Hamlib `rigctld` (v4.2 or later), Tested on ICOM IC-9700
- `Doppler.sqf` (SatPC32 format)

## Operation

### RX-fixed Mode (Default)
1. **Loop test**: On ICOM radios, press the **`SUB` button** to switch control to the Sub VFO (TX frequency), and rotate the dial until your signal is clearly audible and centered.
2. Enter **`u`** at the prompt and press Enter. This calculates the offset value and applies it to subsequent operation.
3. Tune the Main VFO to an unused frequency (to call CQ) or a station calling CQ.
4. Press **Enter (line feed)**. `dtune` sets the TX frequency. This brings your transmitted signal right onto your current receiving frequency.
5. As time passes, simply **press Enter** to update the TX frequency.

### TX-fixed Mode
* This is the reverse of RX-fixed mode (Main VFO is updated based on Sub VFO).

## Interactive Commands
- `(line feed)` : Update target frequency for current VFO.
- `u` : Update the calibration offset for rig and transponder frequency discrepancies, save to `Calibr.csv`.
- `m` : Toggle mode between CW and LSB.
- `x` : Toggle mode between RX-fixed and TX-fixed.
- `q` : Quit application.

## Example Output
```
% ruby dtune.rb XW-2F
Calibr_freq = -0.001199
doppler=-0.001929
* RIG down=145.981130	SAT down=145.983946
  RIG up  =435.353253	SAT up  =435.344855
(RX) . 
```
