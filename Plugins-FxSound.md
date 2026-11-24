# FxSound

Open **Plugins → FxSound** to connect to FxSound 1.2.11.0 or newer on Windows. Use bindings to change its EQ, effects, processing and presets.

![FxSound panel with connection status and Auto connect](images/plugin-fxsound.png)

1. Start FxSound as a normal Windows application. If setup started it as administrator, quit it from the tray and reopen it from Start.
2. Select **Connect**. The status shows whether MIDIMaster can reach FxSound. **Disconnect** ends the connection. **Auto connect** attaches when FxSound is running for the current profile.
3. In the target picker, open **Integrations → FxSound**.

| Binding target | Effect |
| --- | --- |
| EQ Low, EQ Mid, EQ High | A fader sets all bands in the group to the same gain from −12 to +12 dB. Low covers frequencies below 250 Hz, Mid runs from 250 Hz to below 4 kHz, and High starts at 4 kHz. |
| Individual EQ Bands | Adjusts the gain of one band. Its frequency appears in the picker. |
| Effects | Adjusts **Clarity**, **Ambience**, **Surround**, **Dynamic Boost** or **Bass Boost**, as exposed by FxSound. |
| Toggle Processing | A button switches FxSound processing on or off. |
| Reset EQ | A button resets EQ band gains. |
| Presets | A button selects a built-in or user-defined FxSound preset. Enable processing before switching presets. |
