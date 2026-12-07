# Support

## Requirements

- Stream Deck 7.1 or later.
- Windows 10/11 or macOS 12+.
- A Govee light or sensor added in the Govee Home app.
- Optional: a Govee API key for scenes, snapshots, music modes, segment effects,
  feature toggles, sensors, schedules and sequences.
- For LAN-only mode: LAN Control enabled for each light and the light on the same
  local network as the computer.

## Quick start

1. Install the plugin from Marketplace or open the `.streamDeckPlugin` file.
2. Add a Govee Lighting Suite action to a key or Stream Deck+ dial.
3. Pick a light or group.
4. Choose **Cloud + LAN** and add a Govee API key, or choose **Local network only**
   and enable LAN Control in the Govee app.

## Common issues

- **No devices in the picker.** Add the light in Govee Home, check the API key and
  press refresh. In LAN-only mode, enable LAN Control and check the subnet.
- **LAN-only finds nothing.** Check that the light and computer are on the same
  network, without guest isolation, and that nothing else is using UDP port 4002.
  See <https://app-h5.govee.com/user-manual/wlan-guide>.
- **A cloud-only action needs an API key.** Scenes, snapshots, sensors, music,
  segments, toggles, schedules and sequences use Govee's cloud API.
- **A command fails.** The key reverts to its real state and the error is logged in
  the plugin log. The native check/triangle overlay is disabled.
- **The category icon looks stale.** Restart Stream Deck once.

## Reporting a problem

Open an issue at <https://github.com/frmjar/govee-lighting-suite-site/issues> and
include the Stream Deck version, operating system, plugin version, light model,
what you pressed and the relevant log lines with the API key removed.
