# Target picker

Open the **Target** field in a binding row to choose what its fader or button controls. The picker lists choices supported by that type of control.

![Select Targets showing the category list, search field and available targets](images/target-picker.png)

## Select a target

1. Choose **All Targets** or a category on the left. The count shows how many entries are in that category. **Search targets** filters the current list by name, description or tag.
2. Select an entry. An integration, **Monitor Brightness**, or a utility with several commands opens a submenu. Use **Back** to move up a level. For buttons, choose an action when prompted. [Select Action](Select-action)
3. Reopen **Target** to add another destination. Use the **×** on a target tag to remove it. **Switch Profile** takes one profile and replaces the row’s other targets.

## Audio, devices and displays

| Picker entry | What it controls |
| --- | --- |
| Built-in · Master | Volume of the current Windows output device, or its mute state on a button. |
| Built-in · Focus | The audio of the currently focused application. It follows focus as you change windows. |
| Built-in · Monitor Brightness | A fader or knob adjusts one display or **All Monitors**. The monitor must support DDC/CI brightness control. |
| Applications | Select an application with a detected Windows audio session. Start playback in an app to make its session discoverable. |
| Playback Devices | Select a specific output such as speakers or headphones. A fader adjusts the endpoint level. A button offers **Toggle Mute** or **Set Default Device**. |
| Recording Devices | Select an input such as a microphone. A fader adjusts the recording level. A button can mute it or make it the default recording device. |

To cycle Windows outputs, assign **Set Default Device** to two or more playback devices on the same button. Each press advances to the next one. The same workflow works with recording devices.

## Button utilities

| Utility | Selection or action |
| --- | --- |
| Media Controls | **Media Play/Pause**, **Media Next Track**, **Media Previous Track** or **Media Stop**. |
| Window Focus | Choose a running application with a focusable window. A press brings it to the front. |
| Capture Controls | **Full Screenshot** sends Win+Print Screen. **Snip Screenshot** opens Windows snipping with Win+Shift+S. **Toggle Screen Recording** sends Win+Alt+R. |
| Hotkey | Record a keyboard key or combination such as Ctrl+Shift+S. [Hotkey setup](Hotkey) |
| Open Application | Launch an executable or Windows shortcut, with optional arguments. [Open Application setup](Open-application) |
| AutoHotkey Script | Select an `.ahk` file. Pressing the button launches it through the Windows file association for AutoHotkey. |
| Switch Profile | Choose the saved profile to load, including its bindings, routes and profile-specific settings. |
| Macro | Add ordered actions, waits and parallel groups. [Macro editor](Macro-editor) |
| Soundboard | Pick a local audio clip, edit its playback and select its destinations. [Soundboard editor](Soundboard-editor) |

## Integration targets

Select **Integrations**, the plugin, then a target. A button may offer several actions for the same item. The available items come from the connected integration and may change with its configuration.

| Bundled integration | Examples of targets |
| --- | --- |
| OBS Studio | Audio inputs, scenes, source visibility, media and streaming or recording actions. |
| Wave Link | A channel, a mix output or a specific channel within a mix. To control Game in a particular mix, choose that channel-in-mix entry. |
| Voicemeeter | Strip and bus controls, routes, hardware devices, MacroButtons and presets. |
| FxSound | EQ groups or bands, effects, processing and presets. |
| Philips Hue | An individual light or a room/group. A fader adjusts brightness. A button can toggle, turn on or turn off a light or group. |

If a saved target reads **Unavailable**, start the application, reconnect the device, or connect the integration in **Plugins**. MIDIMaster retains the assignment while the target is offline. [Plugins](Plugins)
