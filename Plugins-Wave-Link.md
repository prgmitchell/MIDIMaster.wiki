# Wave Link

Open **Plugins → Wave Link** to connect Elgato Wave Link and expose its channel and mix controls to MIDI bindings.

![Wave Link connection panel with application information and Auto connect](images/plugin-wavelink.png)

1. Start Wave Link, then select **Connect** in the panel. The panel shows connection status and application information when available.
2. Enable **Auto connect** for automatic connection with this profile, or use **Disconnect** to end the connection.
3. In the target picker, open **Integrations → Wave Link** and select a target.

| Target group | What it controls |
| --- | --- |
| Levels | Choose an entire mix, a channel, or one channel’s level in a specific mix. Faders adjust the level. A button can toggle mute. |
| Effects | On a button binding, select a channel effect and use **Toggle Effect** to switch it on or off. |
| Output Devices | On a button binding, use **Set Main Output** for a specific device or **Cycle Main Output** to move between available outputs. |

For a meter that follows a single channel in one mix, choose that channel-in-mix target and set its [fader LED output](Fader-configuration) to **Audio Reactive**.
