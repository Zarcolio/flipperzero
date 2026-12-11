README · MD
# RAMSES RX
 
A Flipper Zero app that receives and decodes Honeywell **evohome** radio traffic (RAMSES II, 868.3 MHz).
 
Receive only: the app never transmits.
 
## Features
 
- Live view of all messages on the evohome network
- Zones: temperature, setpoint, mode, heat demand, open window
- Devices: every device heard, with all decoded values
- Detects radiator valves (HR92) turned to **OFF** on their dial
- System: system mode, hot water, boiler relay and OpenTherm values
- Log to SD card in `ramses_rf` packet-log format
- Diagnostics: automatic scan over frequencies, modulation profiles and input filters, signal monitor and raw recording (`.sub`)
- Internal radio or external CC1101 module
 
## Supported firmware
 
| File | Firmware |
|---|---|
| `ramses_rx_ofw.fap` | Official firmware 1.5.1 |
| `ramses_rx_mntm.fap` | Momentum mntm-012 |
| `ramses_rx_unlshd.fap` | Unleashed unlshd-097 |
| `ramses_rx_rm.fap` | RogueMaster |
 
If your firmware reports an API mismatch, build the app from source for your firmware version.
 
## Install
 
1. Copy the `.fap` for your firmware to `/ext/apps/Sub-GHz/` on the SD card.
2. Open **Apps → Sub-GHz → RAMSES RX**.
 
## Usage
 
The app starts in **Live** and listens immediately.
 
| Key | Action |
|---|---|
| Up / Down | Select a message |
| OK | Show the full decode |
| Left | Pause / resume |
| Back | Menu |
 
Devices report every few minutes. Turn a radiator dial to trigger a message.
 
## Build
 
With [ufbt](https://github.com/flipperdevices/flipperzero-ufbt):
 
```bash
ufbt
```
 
Or inside a firmware tree: copy this folder to `applications_user/ramses_rx` and run:
 
```bash
./fbt fap_ramses_rx
```
 
Decoder unit tests (no Flipper SDK needed):
 
```bash
cd tests && make && ./test_decoder && ./test_state
```
 
## Status
 
The decoder is tested against synthetic radio signals. Reception on real hardware is still being verified.
 
## Credits
 
The radio settings and the frame format follow [evofw3](https://github.com/ghoti57/evofw3). The payload layouts follow [ramses_rf](https://github.com/ramses-rf/ramses_rf).
 
