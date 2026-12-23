# Contributing

Bug reports and pull requests are welcome.

## Set up

```bash
npm ci
npm run build
npm test
```

You don't need a BedJet to work on this. The tests use a fake BLE layer in
`tests/fakeBle.ts`.

## Where things are

- `src/bedjet/protocol.ts`: packet format ([documented here](docs/PROTOCOL.md))
- `src/bedjet/queue.ts`: runs one Bluetooth operation at a time
- `src/bedjet/transport.ts`: connecting, reconnecting and dead-link detection
- `src/accessory.ts`: the HomeKit thermostat and fan

## Reporting a bug

Include your Homebridge, Node.js and BlueZ versions, the hardware it runs on
(such as a Raspberry Pi 4), and the Homebridge log from around the problem.

## Pull requests

Keep each one to a single change, and add a test when you change behavior.
