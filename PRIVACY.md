# Privacy Policy

**Govee Lighting Suite for Stream Deck**  
Effective date: December 7, 2026

Govee Lighting Suite does not collect, store, transmit, or sell personal data.
There is no account, no sign-in, no analytics, and no telemetry.

## What the plugin accesses

- **Govee API key.** If you add one, Stream Deck stores it in the plugin's global
  settings on your computer. The plugin sends it only to Govee's cloud API
  (`openapi.api.govee.com`) to list devices and send commands.
- **Local network.** When LAN control is enabled, the plugin sends discovery and
  control packets over UDP on your local network to your Govee lights.
- **Device data.** Light names, models, capabilities, scenes, snapshots and sensor
  readings are read from Govee or from the lights themselves and kept in memory or
  in Stream Deck settings on your computer.
- **Logs.** The plugin writes diagnostic logs under the Stream Deck plugin folder
  on your computer. They are not uploaded anywhere.

## What the plugin does not do

- It does not create an account or require one.
- It does not use analytics, telemetry or advertising identifiers.
- It does not send your API key, device list or commands anywhere other than
  Govee's API and your local network.
- It does not read files outside the plugin and Stream Deck settings folders.

## Third parties

Govee processes the requests you make through its API under Govee's own privacy
policy. Elgato/Stream Deck stores the plugin settings and logs on your computer
under its own policies. Govee Lighting Suite is unofficial and is not affiliated
with Govee or Elgato.

## Contact

Open an issue at <https://github.com/frmjar/govee-lighting-suite-site/issues>.
