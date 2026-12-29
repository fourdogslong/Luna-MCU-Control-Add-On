# MCU Control user manual

MCU Control connects Mackie Control (MCU) surfaces, extenders, and generic MIDI controllers to Universal Audio LUNA. Use it to mix, navigate, control plug-ins and extensions, and customize what each surface shows and does.

This guide describes version **0.2.362**. Screenshots show the add-on running against a sample session and devices. Your LUNA session, installed plug-ins, and saved assignments determine what appears in the window.

## Contents

- [1. Control Surfaces](#1-control-surfaces)
- [2. Plugins / Scribbles](#2-plugins--scribbles)
  - [Plugin parameter scanning](#plugin-parameter-scanning)
  - [Template layout](#template-layout)
  - [Plugin layout](#plugin-layout)
  - [Edit an individual slot](#edit-an-individual-slot)
  - [Learn a generic MIDI device](#learn-a-generic-midi-device)
- [3. Button Assignments](#3-button-assignments)
- [4. Assignment Display](#4-assignment-display)
- [5. Surface Layouts](#5-surface-layouts)
- [6. Settings Backups](#6-settings-backups)
- [Troubleshooting](#troubleshooting)

## 1. Control Surfaces

Set up MIDI devices, arrange the main unit and extenders, and decide which strips are available in each mode. This is also where you start and stop hardware control.

![Control Surfaces with controller setup on the left and Surface Behaviour on the right](images/control-surfaces.png)

*Use **Search add-on** to jump to a feature, **?** to show or hide hints, and the theme picker to switch between **Default** and **Light**. The top bar shows control status and device counts.*

### Add and order devices

Open the `.lunaaddon` package in LUNA, then choose **Add Ons → Windows → MCU Control**. Open a session and put your MCU hardware in Mackie Control mode. If LUNA’s built-in controller setup uses the same ports, disable those assignments in **LUNA Settings → Controllers**.

1. Click **Stop control** if control is running, then click **Add surface**.
2. Choose the protocol and give the surface a descriptive name. For MCU, use **Main surface** for the primary unit, **Extender** for additional banks, or **Focus module** for an independent control that follows the selected channel.
3. Select the device’s MIDI ports. For a generic MIDI device, choose its input, then set up its controls in **Button Assignments** or **Plugins / Scribbles**.
4. Set the strip count for MCU units and use the row arrows to match the physical order of your surfaces. Click **Start control** and operate each device to confirm it’s sending MIDI.

**Default MIDI input** under **New instrument tracks** tells MCU Control which MIDI device to assign when a new instrument track needs an input. If the track receives MIDI from a control surface, a button press can reach the instrument as a note while it also operates the mixer. Select your playing keyboard to keep those button presses out of the instrument’s input. Choose **Use LUNA’s default** if your LUNA input setup already does this.

### Bank, mix, and navigate

*The shortcuts in this guide describe the bundled button mappings.*

| Control | Bundled behavior |
| --- | --- |
| Bank / Channel | Move by one bank or one track. Bank width depends on the participating strips. |
| Pan/Surround | Open Pan or return to Volume. Push a pan V-Pot to reset it. |
| Send / Alt + Send | Open Send across tracks / Selected Track Send. Use Up and Down to change send slots. Push a destination or empty send to choose a bus. |
| Send + V-Pot press | Jump to the numbered send slot. Hold Send while pressing the V-Pot. |
| Flip | Put the continuous V-Pot assignment on the fader where supported. |
| Select | Select a track. The default Shift + Select adds a range and Control + Select adds one track. |
| Record Arm | Arm an audio or instrument track or spill a bus from its strip. |
| Mode/Zoom / Scrub | Use arrows for zoom and track height in Mode/Zoom. Turn the jog wheel for beat-by-beat movement in Scrub. |

### Surface Behaviour

![Annotated Surface Behaviour panel. Callouts 1–5 identify Bank navigation, Surface feedback, Rotary response, Startup and modes, and Plugins, Instruments and Extensions.](images/surface-behaviour-annotated.png)

1. **Bank navigation** controls whether the bank follows selections, respects LUNA’s collapsed folders, or scrolls the mixer. **Reveal selected track and show its number on Select** also enables track-number feedback on supported assignment displays.
2. **Surface feedback** controls scribbles, meters, and whether idle faders show values.
3. **Rotary response** controls how turns translate into movement. **Linear** uses a fixed response. **Classic** supports optional acceleration on supported continuous controls. Detent sensitivity sets how much turning advances a stepped control.
4. **Startup and modes** includes **Start MCU when Add On opens** and memory for each mode’s last view or page within a session. Enable **Restore the last controlled plugin or instrument** to also remember the controlled instance where applicable.
5. **Plugins, Instruments and Extensions** controls selection-menu labels, parameter/value display, plug-in window following, and the V-Pot LED indication for alternates and toggles.

### Mode surfaces

Use **Mode surfaces** to decide which unit shows a mode’s controls and where its menus appear. In a main-and-extender setup, you can browse the selected track’s inserts on the extender while keeping the main unit available for mixing.

![Mode surfaces settings for the main unit and an extender](images/mode-surfaces.png)

**Example with a main unit and an extender**

1. Select **Selected Track Plugins Mode** and enable **Choose surfaces for this mode**.
2. Enable **Open on** and **Show track names** for both units. Leave **Offline for this mode** off on both units so the regular mode settings keep their mixer controls available.
3. Enable **Show menus here** on the extender only. On the extender, turn **Show track names inside menu** off and **Offline inside menu** on. The insert list uses the extender’s scribbles and V-Pots. Its normal mixer strips are suspended while you browse, and the main unit continues to control the mixer.
4. Push a V-Pot on the extender to open a plug-in. The menu settings end and the regular mode settings resume.

Across-track modes and their selected-track counterparts have separate settings.

| Option | Effect |
| --- | --- |
| **Open on** | Give this surface the selected mode’s controls. |
| **Show track names** | Keep track names on the scribbles. When it’s off, supported views can show parameter names and values. See [Customize scribble labels](#customize-scribble-labels) for abbreviations and custom labels. |
| **Offline for this mode** | Remove the surface’s normal mixer controls and its strips from banking. Controls assigned by the mode remain available. |
| **Offline faders in this mode** | Follow the global setting, leave offline faders in place, or park them at −∞. |
| **Show menus here** | Show the selection or insert menu on this surface. **Show track names inside menu** and **Offline inside menu** apply while that menu is open. Opening the plug-in’s parameter page resumes the mode’s normal settings. |
| **Use faders for send level** | In supported Send modes, let faders on an offline surface control the send level assigned to their strip. In Selected Track Send, use the fader under **Level**. |

Closing the window leaves control running in the background. Click **Stop control** to release the ports.

## 2. Plugins / Scribbles

Choose what your hardware controls when a plug-in or extension is open. Use parameter scanning to populate the editor, then build reusable templates, customize individual models, and set the labels shown on the hardware.

![Extensions and Plugins Layout with the catalog, available parameters, and Template layout tab](images/plugins-scribbles.png)

### Plugin parameter scanning

Scanning makes a plug-in’s controls available to **Template layout** and **Plugin layout**, even when you don’t have an instance open. Scan when you first set up your library or when a newly installed model has no cached parameters. If you only need one model, load it in LUNA, select it in **Installed plugins and extensions**, and click **Refresh parameters**.

1. With a session open, expand **Extensions and Plugins Layout → Plugin parameter scanning** and click **Scan installed plugins**. LUNA temporarily loads candidates on scan tracks, reads their parameters, and removes the scan tracks afterward.
2. Enable **Slow scan** if plug-ins need longer to load. Click **Stop scan** to stop and keep the parameters already cached.
3. If models are listed under **Plugins that could not be scanned**, use the retry controls. Enable **Include plugins from interrupted scans** if you want to retry those models too. For a model that repeatedly fails, load it manually and use **Refresh parameters**.

### Control a plug-in from the surface

Choose a plug-in or instrument view using your assigned mode button. In a selected-track list, push the V-Pot below a loaded insert to open its parameters. Push an empty insert to open the browser. Use the arrows to change pages or move through the available slots.

*To check how the arrows and V-Pots behave in a mode, select it in [Button Assignments](#3-button-assignments).*

Across-track **Plugins Mode** shows one insert position across the bank. **Selected Track Plugins Mode** shows the inserts of one track. Across-track Instrument and Extension modes follow the same distinction. The **EQ** button opens or exits selected-track Console with the bundled mappings.

| Bypass shortcut | Action |
| --- | --- |
| **Name/Value** in the bundled plug-in modes | Bypasses the opened plug-in. The LED is on when the plug-in is active. |
| **Mute press** in **Selected Track Plugins Mode** | Bypasses the insert shown on that strip of the surface displaying the insert list. The Mute LED lights when the insert is active. |
| **Mute hold** in **Plugins Mode** | Bypasses the insert shown on that track’s strip. Tap to mute the track when mixer controls are available. The Mute LED follows track mute. |

*Strip bypass needs a loaded insert on the strip. In Plugins Mode a Mute tap takes effect on release so the add-on can distinguish a tap from a hold.*

### Template layout

Use **Template layout** to define a control order you can reuse across plug-in models. A slot can list several parameter names in priority order. The first name available on the model supplies the control. **Plugin layout** shows and edits the resulting mapping for one model and surface.

![Annotated Template layout showing the catalog, available parameters, template controls, family matching, slot tools, selected slot, and parameter options.](images/template-layout-annotated.png)

**Learn a slot from a live control.** Select a plug-in loaded in your session. Click **Learn** in the slot, then move the desired control in the plug-in within 30 seconds. The learned parameter becomes the first choice. Previous choices stay in the list as fallbacks. Click **Cancel** to leave the slot unchanged.

*Pause automation while learning. The first matching change from any instance of the same plug-in can be captured. If only cached parameters are available, insert the plug-in and click **Refresh parameters**.*

#### Build a reusable mapping

1. **Installed plugins and extensions.** Select a model to see the parameters it provides. Search by name or manufacturer. The dropdown beneath each plug-in shows its template assignment. **Auto** means the add-on selected a template for it. **Edited** indicates a manual layout for the model.
2. **Available parameters.** Select a template slot, then click **Add** next to a parameter to put it first in the slot’s priority list. **Add again** lets you reuse a parameter that already appears in the template. If the list is missing or outdated, load an instance in LUNA and click **Refresh parameters**.
3. **Template.** Choose the template to edit. **Create** starts a new one. **Create from current layout** starts with the selected model’s current slots. **Duplicate** makes a separate copy you can edit. Use **Rename** and **Delete template** to manage the list.
4. **Plugin family matching.** Add model names or fragments, one per line. **Recognize common families from the template name** can match names such as 1176. An explicit assignment takes priority over family matching, and family rules take priority over automatic category matches.
5. **Slot tools.** Use **Add slot** to create another position. **Append unmatched parameters** adds controls the template didn’t place after its defined slots. Turn it off to keep the mapping within the template’s slots. **Previous slots** and **Next slots** change which group of slots you see in the editor.
6. **Selected slot.** The position number determines where the control lands. Put each possible parameter name on its own line, with the preferred name first. Use the position number, arrows, or grip to reorder. A template can also define the slot’s label, push behavior, rotary alternates, ring style, and fader assignment.
7. **Slot and parameter options.** Select an available parameter and choose a **Slot**. Use **Add parameter option** to add it as another accepted name for that slot, or **Add rotary alternate** to add a separate control you can switch to from the V-Pot.

*An unmatched template slot keeps its position. Check **Plugin assignment preview** lower in the middle column before deciding whether to move or remove any blank slots.*

#### Template slot options

The template can carry these options along with the parameter names. The editor shows the choices that apply to the slot’s input mode.

| Option | What it does |
| --- | --- |
| **Position, parameter names, and label** | Choose where the slot lands, list its fallback names, and enter a custom scribble label or use **Blank scribble**. |
| **Dual, Button, or Rotary** | **Dual** uses turn and press, **Button** uses press, and **Rotary** uses turn. |
| **Push action** | **Automatic** resets a continuous parameter or toggles or advances a stepped one. **Cycle positions** advances a stepped control. **Reset to default** restores the default value. **Do nothing** disables the press. |
| **Push target** | By default, the press acts on the main parameter. In a Dual slot, choose **Edit push target…** to list candidate names for a separate press target. The first available match is used. |
| **Rotary alternates** | List additional parameters for the same V-Pot. Press the V-Pot to cycle what the turn controls. Each alternate can inherit the slot’s ring style or use its own. With alternates present, the usual push action and separate push target are unavailable. |
| **Speed and Reverse rotary** | Adjust how far a turn moves a continuous control and which direction it moves. |
| **Title, Ring, and Reverse LED feedback** | Show the parameter name or live value on the scribble, choose the V-Pot’s ring style, and invert the on/off indication where supported. |
| **Fader target** | Keep the fader on **Track volume** or list candidate parameters for a separate fader mapping. |

*To capture an exact reset value from a loaded plug-in, use **Grab default value** in [Plugin layout](#edit-an-individual-slot).*

#### Example: keep compressor controls in the same places

Create or duplicate a Compressor template. Set slot 1 to look for **Threshold** first and **Thresh** second. Put **Ratio** in slot 2 and **Attack** in slot 3. On a model that exposes **Thresh**, it still lands in slot 1. Select each compressor you want to support and inspect the preview. Add another name where a slot comes up empty, or leave that position reserved.

*A fallback name helps the same slot work on different plug-ins. A rotary alternate gives the V-Pot a different control to turn on the current plug-in.*

### Plugin layout

Use **Plugin layout** to change the actual mapping for a particular plug-in or extension. This is where you can move one model’s controls, set a push target, or give a surface its own mapping.

![Annotated Plugin layout showing the model, available parameters, surface selector, template tools, automatic slot limit, layout controls, and assignment preview.](images/plugin-layout-annotated.png)

**Learn a slot on one surface.** Check the surface name at the top, click **Learn** on the slot, then move a control in the loaded plug-in or extension. This replaces the primary parameter just like the slot dropdown. You can learn a parameter even when a search hides it. For extensions, choose the correct section first.

#### Choose what you’re editing

1. **Installed plugins and extensions.** Select the model you want to edit. For a console extension, choose the available section or API Vision EQ model before editing its page.
2. **Available parameters.** Click **Add** or **Add again** to append a slot. You can also replace the parameter on an existing slot directly in the layout.
3. **Surface.** **Shared mode (MCU only)** spreads the mapping across participating MCU units. Select a named device to see its routing options. **Follow Shared layout** uses the common mapping. **Keep mixer controls (ignore plugin)** keeps the device on mixer controls. **Use Surface layout** gives the device its own slots. Where offered, a pin can follow the selected track or target a specific track.
4. **Layout templates.** Choose a template and click **Recall** to apply it. **Save** makes a reusable template from the current layout. For consoles, save one section or save the available sections as a **Channel Strip**. To map a plug-in in parameter order, select **None · Auto-map parameters**, then confirm **Apply None**. This clears the saved layout for that model on Shared and the selected surface.
5. **Maximum slot number for auto mapped plugins.** This caps automatic mapping. A template can define more slots. With **Auto-map plugins** off on a generic MIDI device, applying **None** leaves an empty layout for manual assignment.
6. **Shared Layout or surface layout.** **Add blank** reserves a position. **Clear all blanks** closes gaps. **Clear All** empties the layout. **Restore page defaults** returns the page to its automatic or inherited mapping. Use the grip, position number, or arrows to move a slot.
7. **Plugin assignment preview.** Scroll below the parameter list to check what each slot will control and where it lands. For MCU layouts, check the groups by surface and page after recalling a template or changing the order.

*Changing the template in the installed list can replace saved layouts for that model. If you already edited a layout by hand, check the confirmation before applying the change.*

#### Edit an individual slot

![Annotated close-up of a plug-in slot showing the position and parameter, scribble label, input mode, push and reset controls, and rotary options.](images/plugin-slot-annotated.png)

| Callout | What to set |
| --- | --- |
| **1. Position and parameter** | Choose the control the slot uses. Move the slot with the grip, position number, or arrows. **Remove** deletes the slot. |
| **2. Scribble label** | Enter a custom label or use **Blank scribble**. **Title** can show a name or live value when available. |
| **3. Input mode** | **Dual** uses a V-Pot’s turn and press. **Button** uses its press. **Rotary** uses its turn. The editor shows the options that apply to the selected mode. |
| **4. Push and reset** | Choose **Automatic**, **Cycle positions**, **Reset to default**, or **Do nothing**. **Push target** lets the press act on a separate parameter. For a custom reset, set the target to the desired value in a loaded plug-in in LUNA and click **Grab default value**. |
| **5. Rotary, display, and fader** | **Speed** changes how far a turn moves a continuous parameter. **Ring** changes the LED ring style. **Add rotary alternate** lets the V-Pot press switch what the turn controls. Each alternate can have its own ring style. **Fader** can target a separate parameter or stay on track volume. Use **Reverse rotary** and **Reverse LED feedback** where needed. |

*Remove rotary alternates before choosing a separate Push target. With alternates present, the press switches between the rotary controls.*

#### Example: turn for threshold, press to reset

Choose **Threshold** as the slot’s parameter and leave the slot in **Dual**. Keep **Push target** set to **Use rotary parameter**, set the threshold to the desired reset point in LUNA, then click **Grab default value**. Turn the V-Pot to change the threshold and press it to return to the captured value. If you want the press to operate a different parameter, choose that parameter as the **Push target** and set the appropriate push behavior.

#### Learn a generic MIDI device

Bind the knobs or switches of a generic MIDI controller to the slots in a plug-in layout.

![MIDI controls for a demo MIDI controller showing page setup, MIDI Learn buttons, and per-slot input modes.](images/generic-midi-controls.png)

Configure the controller’s MIDI input in **Control Surfaces** and click **Start control** to enable learning. In **Plugin layout**, select the named MIDI device and choose **Use Surface layout**. Expand **MIDI controls**, set **Slots per page** and **Number of pages**, then select **Edit MIDI page**. Click **Learn** beside a slot and turn the knob or press the switch. You can also learn **Previous page** and **Next page** controls to navigate from the device.

- **Absolute** follows the knob’s position. **Pickup** waits for the physical position to reach the current value, which helps prevent a jump when you switch targets.
- **Relative** reads increments from an endless encoder. Choose the MIDI format or turn in both directions during Learn.
- **Follow button**, **Toggle**, and **Cycle** suit different switches. Use press-only cycle for one advance per press. Both-edge cycle can help with latching switches that send alternating states.

### Options

In **Options**, configure automatic category templates and extension-specific behavior, including API Vision EQ and Unison controls and the extension cycle order.

### Customize scribble labels

- Use **Plugin Scribble abbreviations** for parameters and **Track name Scribble abbreviations** for tracks. Enter one rule per line in the form `Parameter or track name=Label`, such as `High Frequency Gain=HF G` or `Lead Vocal=Ld Vox`, then click **Save abbreviations** in that panel. The add-on automatically uses the saved rules when it generates matching hardware labels. A manual slot label takes priority. To return a slot to automatic naming, clear its custom label and leave **Blank scribble** unchecked.
- To build abbreviation rules from labels you already use, enable **Learn abbreviations from manual scribble names** before typing a custom label into a slot in **Template layout** or **Plugin layout**. The add-on learns that parameter-name abbreviation for other matching slots that use automatic labels. Click **Import saved scribble names** to collect existing manually entered labels from your templates and layouts. Use **Blank scribble** when you want a slot to display no label.
- Use **Plugin browser names and order** to edit the **Upper row**, **Lower row**, and **Short name** labels for menu entries. You can also reorder entries or create custom categories.

## 3. Button Assignments

Decide what each hardware button, V-Pot, or jog direction does. Use shared assignments for general controls and mode or surface overrides for specific workflows.

![Button Assignments showing the MCU button list, action catalog, and assigned actions](images/button-assignments.png)

1. Choose **Mode** and **Surface**. **Main (shared defaults)** supplies general behavior. Choose a specific mode to override it only there. Use shared mappings, a linked group, or an independent surface as appropriate.
2. Choose **Modifiers** and **Gesture**. **Press**, **Double press**, and **Hold** are separate assignments. A double-press or hold assignment can delay the plain press while the add-on distinguishes the gesture.
3. Find the physical control in **MCU button** or click **Learn from surface** and operate it. The list includes separate V-Pot presses and turns, plus clockwise and anticlockwise jog directions. On a generic MIDI device, check the incoming MIDI channel and choose **Latching CC button** when appropriate.
4. Pick an action from **LUNA or MCU action**. Use its category and search fields to narrow the list. The **Assigned actions** column shows what runs for the selected button and combo. Hover over an action in the catalog to see its assigned controls in the **Action assignments** panel.
5. Click **Add another action** to build a sequence. Drag to reorder or move an action between available combos. Use **Copy all combos** and **Paste all combos** to transfer visible combos to another compatible control. The destination keeps combos that the source didn’t contain.

**Learn LUNA parameter** adds an action from a control you move in LUNA. A learned mixer control assigned to a strip follows that strip’s current track. A learned plug-in parameter also needs a matching model in the matching insert on that track. Use a turn assignment for continuous control from a V-Pot.

Actions labeled **Contextual** respond to the active view or track type. For instance, a V-Pot press can open a plug-in in an insert list. An **Enter … / Exit** action opens a particular mode or returns Home. A **Cycle …** action steps through the available views. Use **Reset selection to default** on the selected mode, button, modifier combination, and gesture. Use **Undo** and **Redo** for recent edits in this tab.

These are examples of actions you can assign. Use the action search or category filter to explore the rest.

| Example | Search for this action |
| --- | --- |
| Open an extension across tracks | **Enter Console Mode**, **Enter Tape Mode**, or **Enter Summing Mode** |
| Open or cycle Track Overview | **Enter Track Overview A / Exit**, **Enter Track Overview B / Exit**, or **Cycle Track Overview** |
| Put strip bypass on a different channel button or in an Instrument mode | **Toggle bypass of plug-in shown on this strip** |
| Show the track number from a button | **Show track number** |

## 4. Assignment Display

Configure the small mode display on supported hardware. It can show a short code for the current mode or page, or show the selected track number.

![Assignment Display showing mode labels and configurable MIDI outputs](images/assignment-display.png)

Under **Mode labels**, enter up to two characters for each view. Use the decimal dots when the hardware supports them. **Reset** restores the bundled label for a row.

Under **Display outputs by surface**, choose the surface and match its MIDI channel and CC addresses. Standard MCU defaults are MIDI channel **1**, left **CC 75**, and right **CC 74**. Leave one CC blank for a one-character display.

Enable **Reveal selected track and show its number on Select** under **Control Surfaces**. **Track number display duration** sets how long the number replaces a mode label. On a blank mode display, it stays visible. Tracks 1–9 use a leading zero. From track 100 onward, the display cycles through 01–99 with the right dot lit where supported.

## 5. Surface Layouts

Choose which tracks occupy the physical strips and which ones appear when you bank. Save strip assignments as presets, recall track filters as visibility snapshots, or arrange the focused track’s controls in Track Overview.

![Surface Layouts showing Channel assignments, Visibility snapshots, and Tracks in snapshot](images/surface-layouts.png)

### Channel assignments

Choose a **Surface** and optionally a second one. Set each strip’s behavior, then save related assignments as a named **Channel assignment preset**.

| Assignment | Behavior |
| --- | --- |
| **Default** | Use the next track in the bank. |
| **Pin track** | Keep a specific track, including Main, on the strip as you bank. The track can also appear in the regular bank. |
| **Follow focused channel** | Follow the track selected in LUNA. |
| **Track type only** | Bank this strip through tracks of the chosen type. |
| **Empty** | Leave this strip disconnected. |

**Example with a main surface and a bus extender.** Select the main surface and leave its strips on **Default** so they continue banking normally. Select the extender, or display it as the **Second surface**. Set each extender strip to **Track type only**, then choose **Bus** for each strip. The main surface keeps its normal bank and the extender’s assigned strips bank through buses. Save the setup as a channel assignment preset to recall it later.

### Visibility snapshots

Save a track filter you can recall for the entire session or for a specific surface.

1. Choose a **Snapshot** slot, name it, and choose a **Target surface**. **All** applies visibility in LUNA. A named surface filters its own banked channels.
2. Set membership using the individual track checkboxes, **Capture visible tracks**, or **Automatic membership**. Rules match any selected track type or name phrase. Use one phrase per line and quote a phrase to require boundaries against surrounding letters. Individual checkbox edits override the rules.
3. Set **Recall priority**. **Keep both** keeps dedicated strips and filters the normal bank. **Visibility wins** applies the snapshot to every strip, including Empty strips. **Channel assignments win** allows dedicated strips to retain tracks outside the snapshot.
4. Click **Recall** to activate it. **Exit snapshot / Show all** clears the active filter while keeping the snapshot available. **Reset saved snapshot** erases the saved snapshot in that slot.

You can recall a saved snapshot from your controller. In [Button Assignments](#3-button-assignments), choose an action in **Track Visibility** such as **Recall Drums** for a snapshot named Drums, then assign it to a hardware button. **Exit snapshot / Show all** is also available as an action.

### Track Overview

![Track Overview showing the A/B selector and editable Volume, Pan, extension, insert, and send slots](images/track-overview.png)

With the bundled mappings, press **Track** for A or **Alt + Track** for B, then press **Track** again to return Home. Choose **Track Overview A** or **B** in **Edit layout**, then add and order slots for the focused track’s volume, pan, extensions, inserts, sends, or cues. A custom slot label is remembered for the chosen parameter.

On the surface, the names and values occupy separate scribble rows. Push an empty supported slot to open its picker. Use Left and Right for pages, or Up and Down to select another track. **Override channel assignments in Track Overview** applies to the occupied overview strips. **Skip Insert 1 when the layout shows a loaded Console** can be set separately for A and B.

## 6. Settings Backups

Save your MCU Control configuration so you can restore it later or move it to another computer.

![Settings Backups with Export settings and Import settings](images/settings-backups.png)

**Export settings** opens a JSON backup. Click **Copy backup**, paste it into a plain-text file, and save it with a `.json` extension. The backup includes your device setup, assignments, plug-in templates and layouts, names, visibility settings, and display preferences.

**Import settings** replaces the current configuration and stops control. Export the current settings first if you may need them again. After importing on another computer, check the device ports before clicking **Start control**. Backups can contain device and track names, so review them before sharing.

## Troubleshooting

Start with the symptom you see on the surface, then check the matching settings in the add-on.

| Symptom | Check |
| --- | --- |
| A device shows **Awaiting MIDI** | Operate a control to send its first MIDI message. Check the hardware mode, selected input, and selected output. |
| A port is marked **Unavailable** | Verify that the device is visible in LUNA. A matching port can reconnect automatically. If the name changed or more than one port has that name, stop control and reselect the ports. |
| Two controls respond to one press | Check LUNA’s own controller assignments first. Then inspect the button’s mode, surface, modifiers, and assigned action sequence. |
| A plug-in opens with empty or unexpected slots | Check the selected model, assigned template, parameter cache, and surface layout. Use **Refresh parameters** with an instance loaded and check the preview for unmatched slots or a page boundary. |
| The extender has the menu and the main surface has the mixer | Check **Show menus here** and **Offline inside menu** for each surface. Check **Open on** and **Offline for this mode** for the view that follows. |
| A track or strip disappears while banking | Check its channel assignment, the active visibility snapshot, LUNA folder state, and whether the surface is offline in the active mode. |
| A Mute tap responds on release in Plugins Mode | The same button also has a hold action. Check **Hold duration** and the assigned gestures in **Button Assignments**. |
