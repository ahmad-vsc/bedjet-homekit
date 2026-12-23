# homebridge-bedjet-v3

Control a BedJet V3 from Apple HomeKit — direct Bluetooth LE, no cloud.

Exposes a **Thermostat** (off / heat / cool + target temperature) and a
**Fan** (speed in 5% steps). Built around a BLE command queue and an
auto-reconnecting state machine, so it recovers from the stale-connection
failures (`DBusError: In Progress`, `ATT error: 0x0e`) that plagued older
BedJet plugins.

## Requirements

- Raspberry Pi (or any Linux host) running Homebridge with BlueZ 5.50+
- Node.js >= 18.15, Homebridge >= 1.8
- BedJet V3 within Bluetooth range. The BedJet allows **one** BLE client:
  close the BedJet phone app, or the plugin cannot connect.

## Install

The plugin isn't on npm yet, so build it from source on the Homebridge host:

```bash
git clone https://github.com/ahmad-vsc/bedjet-homekit.git
cd bedjet-homekit
npm ci
npm run build
npm pack
sudo npm install -g ./homebridge-bedjet-v3-*.tgz
```

### D-Bus permission (one-time)

node-ble talks to BlueZ over D-Bus. Allow the user that runs Homebridge
(usually `homebridge`) by creating `/etc/dbus-1/system.d/homebridge-bedjet.conf`:

```xml
<!DOCTYPE busconfig PUBLIC "-//freedesktop//DTD D-BUS Bus Configuration 1.0//EN"
  "http://www.freedesktop.org/standards/dbus/1.0/busconfig.dtd">
<busconfig>
  <policy user="homebridge">
    <allow own="org.bluez"/>
    <allow send_destination="org.bluez"/>
    <allow send_interface="org.bluez.GattCharacteristic1"/>
    <allow send_interface="org.bluez.GattDescriptor1"/>
    <allow send_interface="org.freedesktop.DBus.ObjectManager"/>
    <allow send_interface="org.freedesktop.DBus.Properties"/>
  </policy>
</busconfig>
```

Then `sudo systemctl restart dbus homebridge`.

## Find your BedJet's MAC address

```bash
npx homebridge-bedjet-v3 scan
```

## Configure

Via the Homebridge UI (recommended), or in `config.json`:

```json
{
  "platforms": [
    {
      "platform": "BedJetV3",
      "devices": [{ "name": "BedJet", "mac": "AA:BB:CC:DD:EE:FF" }]
    }
  ]
}
```

Advanced options (defaults shown):

- `"statusTimeoutSeconds": 15`: recycle the BLE connection after this much
  status silence. A healthy BedJet sends status several times per second, so
  15 seconds of silence means the link is dead. The minimum is 10; `0` turns the
  check off (not recommended).
- `"maxReconnectBackoffSeconds": 60`: longest wait between reconnect attempts.

Switching the thermostat to Cool also sets the fan to 40% and the target to
66°F, so cooling always starts from the same setting.

## Verification checklist (after install)

- [ ] BedJet appears in the Home app as Thermostat + Fan
  (note: the Thermostat tile's "current temperature" is the BedJet's outlet
  air temperature — the air it's blowing, per the device's own sensor — so
  expect ~35-40°C readings while heating; this matches the BedJet app's
  behavior, not room temperature)
- [ ] Set Heat + a target temperature → BedJet starts heating
- [ ] Change fan speed from the Fan tile → BedJet fan changes
- [ ] Turn off from Home app → BedJet stops
- [ ] Change mode on the BedJet remote → Home app reflects it within seconds
- [ ] Unplug the BedJet for a minute, plug back in → plugin reconnects by itself
- [ ] Open the BedJet phone app → Homebridge log says the app may be holding the connection
- [ ] Homebridge restart → accessory restored, still controllable

## Troubleshooting

- **"connect failed ... is the BedJet app open on your phone?"** — the BedJet
  accepts one BLE connection; force-close the phone app.
- **No devices found by scan** — check `bluetoothctl show` says `Powered: yes`,
  and that your user is in the `bluetooth` group.

## Development

```bash
npm ci
npm test
```

The tests use a fake BLE layer, so you don't need a BedJet to run them. See
[CONTRIBUTING.md](CONTRIBUTING.md) to help out, and
[docs/PROTOCOL.md](docs/PROTOCOL.md) for the BedJet V3 Bluetooth protocol if
you're building something else.

## License

[MIT](LICENSE)
