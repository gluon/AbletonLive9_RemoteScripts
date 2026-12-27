# Ableton Live 9.6 MIDI Remote Scripts

Unofficial repository for Ableton Live 9.6 MIDI Remote Scripts Python sources, by Julien Bayle / Structure Void.

> **This repository is a frozen archive.** It is kept as a reference for Live 9. It is not developed any further, and issues and pull requests are closed.

## Sources for the other versions of Live

| Live version | Repository |
| --- | --- |
| Live 12 | [AbletonLive12_MIDIRemoteScripts](https://github.com/gluon/AbletonLive12_MIDIRemoteScripts) |
| Live 11 | [AbletonLive11_MIDIRemoteScripts](https://github.com/gluon/AbletonLive11_MIDIRemoteScripts) |
| Live 10.1 | [AbletonLive10.1_MIDIRemoteScripts](https://github.com/gluon/AbletonLive10.1_MIDIRemoteScripts) |
| Live 9.6 | this repository |

## Documentation

The unofficial documentation these scripts never had: [midiremotescripts.structure-void.com](https://midiremotescripts.structure-void.com?utm_source=github&utm_medium=readme&utm_campaign=live9)

It covers the Live Object Model from Live 9 to Live 12 ([Live 9 reference](https://midiremotescripts.structure-void.com/reference/live9/Live.runtime/)), the framework itself, and how to go from an idea to a working script.

## Controlling Live from other software

If you want to control Live rather than write a Remote Script, have a look at [LiveOSCQuery](https://github.com/gluon/LiveOSCQuery). It is a free and open source Remote Script that exposes Live as an OSCQuery server, for Live 12.1 and later ([more about it](https://structure-void.com/tools/liveoscquery/)).

## What is in here

- Most folders hold the decompiled Python sources of the scripts shipped with Live 9, up to Live 9.6.
- A few folders were added by hand or contributed: `LiveControl_2_0`, `LiveControl_2_1_3`, `LiveControl_2_1_31` and `LiveControl_2_1_32` (LiveControl, for Lemur), `Nocturn2`, `Novation_Impulse2` and `nanoKontrol`.
- Some modules in `_Tools` and `ableton/v2` are only available as `.pyc` files.
- The Push 2 and `pushbase` sources from Live 9.7.1 were never merged. They can be read in [pull request #39](https://github.com/gluon/AbletonLive9_RemoteScripts/pull/39).

## Known decompilation issues

These files are meant to be read. Many of them will not run as they are if you put them in place of the original `.pyc` files.

- Assertions are often badly restored. You will find `raise condition or AssertionError` where the original was an `assert`, and code wrongly indented under a `raise AssertionError`, so it is never reached ([#37](https://github.com/gluon/AbletonLive9_RemoteScripts/issues/37), [#21](https://github.com/gluon/AbletonLive9_RemoteScripts/issues/21)).
- In `_Framework/TransportComponent.py`, `self.arrangement_overdub_toggle` should read `self._arrangement_overdub_toggle` ([#35](https://github.com/gluon/AbletonLive9_RemoteScripts/issues/35)).

If you try them anyway, keep a copy of your original `MIDI Remote Scripts` folder.

## Support

No support is given, only source files. Please don't contact Ableton about this repository.
