# Main window

Open **Bindings** in the left sidebar to see the controls in the active profile. Each row is one MIDI control. A row can operate several targets.

![Main window showing the profile, active MIDI input and output, binding filters and six fader rows](images/main-window.png)

## Find a binding

Use **All**, **Faders** or **Buttons** to filter the table, then narrow the results with **Search bindings**. **Comfortable view** and **Compact view**, beside **Add Binding**, change the row spacing. Drag the grip at the left of a row to change its order in the profile.

## Read or edit a row

| Column | What you can do |
| --- | --- |
| Name | Double-click the name to edit it. Press Enter to finish or Escape to cancel. |
| Mode | Pick **Absolute** for a position-based fader or knob, **Relative** for an encoder that sends increments, or **Toggle** or **Match** for a button. |
| Target | Open the [target picker](Target-picker) to assign apps, devices, actions or plugin targets. Select the × on a target to remove it. |
| Value | For a fader, drag the slider to change the value or click the speaker to mute. The percentage shows its current value. For a button, use the on-screen button to trigger the action or toggle its state. Macro and Soundboard bindings also offer an editor here. |
| Actions | The pencil opens [Configure Fader](Fader-configuration) or [Configure Button](Button-configuration). The trash button asks for confirmation before removing the binding. |

## Navigation and status

- **Profile** selects the active profile and opens the [profile menu](Profiles) for creating, importing, exporting and deleting profiles.
- **Input Device(s)** and **Output Device(s)** show the active MIDI ports. The sliders icon beside the output opens [MIDI Routes](MIDI-routes).
- **Add Binding** starts [MIDI learn](Add-binding).
- **Plugins** and **Settings** in the left sidebar open the [plugin browser](Plugins) and [settings screens](Settings). The bottom of the sidebar shows the installed app version.
- An update icon appears in the top bar when an update is available. Update controls are also in [Settings → General](Settings-General).

## Windows notification area

Click the MIDIMaster tray icon to show the window. Right-click it for **Show**, **Restart** and **Quit**. To keep mappings active when closing or minimizing the window, configure the tray options in [General](Settings-General).
