# Select Action

After you choose a target for a button, this screen lists the operations that target supports. For example, a microphone can be muted or selected as the default recording device.

![Select Action for an audio device with Toggle Mute and Set Default Device](images/target-actions.png)

## Choose the button’s operation

1. Open **Target** on the button’s row and select an audio source, device, utility or integration. When **Select Action** opens, use **Search targets** to filter its list.
2. Select an action to apply it and return to the row. Use **Back** to choose another destination, or **×** to close the picker.
3. Press the mapped button, or use the row’s trigger control, to run the action.

| Target | Available actions |
| --- | --- |
| Master, Focus or application | **Toggle Mute** changes the target’s mute state. |
| Playback or recording device | **Toggle Mute** or **Set Default Device**. Add multiple devices of the same kind with **Set Default Device** to cycle through them on successive presses. |
| Media Controls | Play/pause, next track, previous track or stop. |
| Integration | The plugin lists the actions supported by the selected item. An OBS scene and an OBS audio input offer different actions. |

Capture commands and file-based utilities have their own selection steps. In a macro, pick a target first, then choose the operation in **Step Properties → Action Type**. [Target picker](Target-picker) · [Macro editor](Macro-editor)
