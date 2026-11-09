This page covers the STREAM 5000 and STREAM AC 5000 batteries in this fork.

## How a pack works

Linked batteries form a pack that behaves as one system:

- Settings such as the backup reserve apply to the whole pack, whichever battery receives them.
- Every battery reports the same pack totals, so they are not added or averaged.
- One battery is the master. Roles can change, so nothing here depends on a fixed master.
- The master also reports each battery by serial, so one Bluetooth link can show both.

The EcoFlow app groups batteries as Space > System > batteries. A `Pack Stream 5000` device matches one system.

## Devices

Add each battery as usual. The `Pack Stream 5000` device is created by itself once a battery reports its system, with the batteries under it. Their own entries (`EF-xxxxx`) only hold the Bluetooth connections and have no device: keep them, since removing one drops that connection.

## Pack Status

Use this sensor in automations. It stays available even when the rest of the pack is not.

| State | Meaning |
|---|---|
| `ready` | Every battery is connected and the pack's values are known |
| `degraded` | At least one battery is missing. Commands still work |
| `waiting` | Connected, but no full report has arrived yet |
| `offline` | No battery is connected |

## Commands

Pack controls go to the master, then to the other batteries if it can't be reached. If no battery answers, the command fails with an error rather than doing nothing. AC ports are per battery and need that battery's own link.

The backup reserve drives the battery: above the state of charge it charges from the grid, below it the battery covers the house, and equal to it the battery holds.

A setting shows its new value as soon as a battery accepts it. The next report confirms it, up to one Report Interval later, so a value a battery refused without an error goes back at that point.

## Pack Mode

Switches between self-consumption, AI mode and schedule, with the same command as the app. Time of use and emergency stop are left out: they exist in the schema but only fall back to self-consumption.

## Pack Standby

Holds the pack in any mode by setting Pack Max Output Power and Pack Max Charging Power to 0 W. The values from before are kept and come back when you turn standby off.

- While it is on, Home Assistant refuses to change these two limits, with an error.
- A change made elsewhere, such as in the app, ends standby and is kept as it is. Home Assistant writes nothing back: a limit still at 0 W stays at 0 W, and the old values are dropped.
- Standby survives a restart of Home Assistant.

Turning the backup reserve off keeps its level: the switch and the level are two separate settings, so seeing 58 % there is normal.

## Sensors disabled by default

Pack Grid Power mirrors Pack Battery Power, Load From Battery mostly repeats Pack AC Output Power, and Load From Grid mostly repeats House Grid Power. They start disabled and can be turned on. Load From Battery differs while the pack exports, and Load From Grid while it charges from the grid.

## Where the values come from

A battery's power, state of charge and solar inputs come from its own reports and from the master's, and the latest wins. Temperature, capacity, remaining times, role and AC ports only come from the battery's own link, so they stop updating while it is disconnected.

The batteries report figures measured after the inverter, without conversion losses. A smart plug on the battery's supply reads higher while charging.

## Report Interval

Batteries send a full report every 2 minutes without the app. The pack sets this to 30 s by default, between 10 and 120 s. A battery forgets it when its Bluetooth link drops, so it is sent again after each reconnection, up to 5 minutes later. The value shown goes back to 120 s until then. The app does not offer this setting, so it is an experimental addition.

## Known limitations

- The firmware version is not reported over Bluetooth, so it stays empty.
- Falling back from master to slave is covered by automated tests only, not yet on real hardware.
- Several packs are covered by automated tests only.
- Changing Pack Mode from Home Assistant has not been confirmed on real hardware; reading it has.
- Solar inputs and the backup port have not yet been checked against real solar production or a real load.
- The charging limit is capped at 3000 W, from what a unit reported rather than a limit found in the app.
- Telemetry can stay away for several minutes after a connection.

## Troubleshooting

**A battery will not connect (`No backend with an available connection slot`).** Home Assistant's Bluetooth adapter may not hear it, even if another scanner does. A Shelly or EcoFlow plug is a scan-only relay and can't connect. Restarting the battery has fixed this. Its main values still arrive through the master in the meantime.
