# OBS Studio

Open **Plugins → OBS Studio** to connect a profile to OBS and make its controls available under **Integrations → OBS Studio** in the target picker.

![OBS Studio panel with host, password, port and connection controls](images/plugin-obs.png)

1. In OBS Studio, enable its WebSocket server and note the port and password.
2. Set **Host** to `localhost` for OBS on the same computer, or enter the address of the computer running OBS. Set **Port** to the server port (default **4455**). Enter the **Password** if authentication is enabled.
3. Select **Connect** and check the connection status. **Disconnect** ends the connection. **Auto connect** reconnects automatically for the active profile.

| Binding | Available controls |
| --- | --- |
| Fader or knob | Select an audio input to control its volume. |
| Button → Actions | Toggle, start or stop recording. Toggle streaming, virtual camera, replay buffer or studio mode. |
| Button → Scenes | Open a scene, then choose the scene name to switch to it, or a scene item to toggle its visibility or a named filter. |
| Button → Sources | Select a source to toggle mute or one of its filters. Filter choices follow the source’s current OBS configuration. |
