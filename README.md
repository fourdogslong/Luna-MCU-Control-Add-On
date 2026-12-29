# MCU Control for LUNA

<img src="icon.png" alt="MCU Control icon" width="96">

**Advanced hardware control for Universal Audio LUNA.**

MCU Control is an alternative to LUNA's native Mackie Control implementation, designed to turn compatible control surfaces into a flexible mixing, navigation and plug-in control environment. Combine multiple controllers, dedicate surfaces to different tasks, and customize how your hardware interacts with your session.

[**Download the latest release**](https://github.com/fourdogslong/Luna-MCU-Control-Add-On/releases/latest) · [**User manual**](docs/USER-MANUAL.md) · [Report an issue](https://github.com/fourdogslong/Luna-MCU-Control-Add-On/issues)

![Control Surfaces configuration](docs/images/control-surfaces.png)

## Key features

### Multi-surface control

- Configure up to six ports for an ordered bank of Mackie Control surfaces, extenders and an optional independent focus module.
- Synchronize banking and channel navigation across the combined mixer bank.
- Dedicate a focus module to the selected track independently of the main bank.
- Assign individual strips to dedicated tracks or leave them empty.
- Integrate generic MIDI input controllers alongside MCU hardware.
- Automatically reconnect configured devices when their MIDI ports become available.

### Mixing and navigation

- Motorized fader feedback, touch sensing, pan, mute, solo, record arm and track selection.
- Dedicated master fader on eight-strip main units, fader flip and optional channel metering.
- Bus spill for tracks routed directly to a bus.
- Across-track and selected-track send control, including level, pan, mute, pre/post-fader switching and destination selection.
- Transport, Read/Off, Touch and Latch automation, undo, markers, loop, click, jog and zoom.
- Two customizable Track Overview layouts for quick access to track parameters, extensions, inserts and sends.

### Extensions, plug-ins and instruments

- Control LUNA Console, Tape and Summing extensions across tracks or spread a selected track's parameters across multiple surfaces.
- Browse, insert, control, bypass, move and remove audio plug-ins from hardware.
- Browse and control virtual instruments and MIDI effects.
- Follow matching plug-in instances as track selection changes, with optional automatic editor visibility.
- Customize browser categories, manufacturer grouping, names and ordering.

### Advanced parameter mapping

- Create model-specific layouts with custom parameter order, empty slots and scribble labels.
- Independently assign rotary, push and fader targets on a strip.
- Cycle between alternate rotary parameters with a push.
- Customize encoder acceleration, speed, fine adjustment, ring display and push behavior.
- Flip continuous parameters onto physical faders.
- Save reusable EQ, Dynamics, Input and Channel Strip templates for automatic matching across compatible plug-ins.
- Use the bundled offline PluginDB catalog to improve template suggestions without network access.

![Plug-in layout editor](docs/images/plugin-layout.png)

### Independent surface workflows

- Select which surfaces participate in each mode and which display selection menus.
- Keep a mixer surface available while another controls plug-ins or extensions.
- Configure mixer availability, track-name visibility and applicable send-fader behavior per surface and mode.
- Customize assignment displays, including multiple outputs with independent MIDI addressing.

### Advanced button assignments

- Map hardware buttons to MCU and LUNA actions, including multi-action sequences.
- Configure press, double press and hold gestures with Shift, Option, Control and Alt modifiers.
- Learn controls directly from hardware.
- Use shared mappings, independent overrides or linked mapping groups.
- Customize channel-strip buttons for context-specific operations.

![Button assignments](docs/images/button-assignments.png)

### Track visibility and surface layouts

- Create up to 16 named visibility snapshots using track names, track types and manual selections.
- Automatically update rule-based snapshots when tracks are created, deleted or renamed.
- Recall snapshots from hardware and target specific surfaces.
- Choose how snapshots interact with dedicated channel assignments.
- Organize hardware access around drums, vocals, instruments, buses or other session groups.

![Surface layouts](docs/images/surface-layouts.png)

### Displays and customization

- Customize track, plug-in, extension and parameter scribble labels.
- Define reusable abbreviation rules and show live parameter values.
- Customize two-character mode labels and assignment display outputs.
- Optionally show volume values only on fader touch.
- Reverse rotary direction and LED feedback independently.

### Settings and persistence

- Store configurations, mappings, layouts and templates in LUNA preferences across updates.
- Export and import JSON settings backups.
- Keep control running in the background when the add-on window is closed.
- Optionally start control automatically when the add-on window opens.

## Requirements

- Universal Audio LUNA **3.1.2 or later**.
- Compatible Mackie Control hardware and/or generic MIDI input controllers.
- Working LUNA SDK MIDI input/output, including SysEx for hardware that requires MCU handshakes or LCD updates.

The add-on is built with LUNA Builder SDK 3.1.4. No SDK installation is required for users installing the packaged release.

## Installation and setup

1. Download the `.lunaaddon` file from the [latest release](https://github.com/fourdogslong/Luna-MCU-Control-Add-On/releases/latest) and open it in LUNA.
2. Open **Add Ons → Windows → MCU Control**.
3. Put your MCU hardware in Mackie Control mode. Disable native MCU assignments for the same ports in **LUNA Settings → Controllers**.
4. Open a session, add your surfaces, choose their MIDI ports and roles, and arrange them in physical order. Use distinct MIDI input names where possible.
5. Click **Start control** and operate each device to confirm MIDI communication.

Use **Stop control** before returning to native MCU control. Closing the window does not stop hardware control. To start automatically when opening the add-on, enable **Start MCU when Add On opens**.

## Documentation

The [**full user manual**](docs/USER-MANUAL.md) includes illustrated instructions for control surfaces, mode routing, plug-in mapping, templates, button assignments, assignment displays, track visibility and settings backups.


## Compatibility and limitations

MCU Control has undergone extensive development and testing. Hardware behavior can vary by controller and LUNA version. The add-on does not currently implement every native MCU feature: surface taper calibration, focused alternate-window control, Trim automation, the native marker dialog and cue assignment pages are listed as pending in the technical reference. LUNA 3.1.2 does not expose an application-launch trigger for add-ons.

## Feedback

Feedback, bug reports and feature suggestions are welcome, especially regarding different control surface configurations.

[Report an issue or request a feature](https://github.com/fourdogslong/Luna-MCU-Control-Add-On/issues).

## Support

If you enjoy this Add On and would like to support my work, consider [sponsoring me on GitHub](https://github.com/sponsors/fourdogslong).

## Acknowledgments

Built with the [Universal Audio LUNA Builder SDK](https://github.com/uaudio-labs/luna-builder-sdk). The bundled SDK license and notice are in `vendor/`. The offline plug-in catalog uses [PluginDB](https://github.com/blakebratcher/plugindb#license) data under CC0 1.0.
