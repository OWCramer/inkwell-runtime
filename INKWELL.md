# Inkwell runtime

This is the Inkwell fork of [Cemu](https://github.com/cemu-project/Cemu) (MPL-2.0), branched
from v2.6. The Inkwell launcher starts it with a game and its own settings, so players never see
an emulator. Changes from upstream:

- **Online without a Wii U.** The Wii U system certificates (`ccerts`/`scerts`) are optional.
  When one is missing, connections go ahead without the client certificate and CA checks are
  left to the network's `disablesslverification` setting, which now covers the game's own
  HTTPS requests too. NSSL certificate exports report an empty certificate instead of trapping.
- **No emulator UI when started by the launcher.** With `--game`/`--title-id` the menu bar
  is never shown, and the window title is just "Inkwell".
- **Any-controller input.** An SDL controller entry whose GUID is all zeros binds to the Nth
  connected controller of any model, so the launcher can write input profiles up front.
- **Real LAN address on macOS and Linux.** `nn_ac` reported a fixed 192.168.0.100 outside
  Windows, so players on the same home network could not connect directly (error 118-0006).
  It now reports the address and subnet of the interface with the default route.
- **Branding.** Inkwell icon and app name on macOS, Windows and Linux.
- **CI.** `.github/workflows/inkwell.yml` builds Windows, macOS and Linux packages for the
  launcher's update manifest; `inkwell-v*` tags publish a release.

Source for every binary we ship is this branch, per MPL-2.0.
