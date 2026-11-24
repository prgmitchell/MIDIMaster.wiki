# MIDI routes

Open the sliders icon beside **Output Device(s)** in the top bar. A MIDI route pairs the input that sends control movements with the output that receives feedback for motors and lights.

![MIDI Routes showing an enabled input and output pair and the controls for applying changes](images/midi-routes.png)

## Connect a controller

1. Select **Add Route**. MIDIMaster selects an unused input and, when available, a matching output.
2. Choose the controller under **Input Device(s)**. Under **Output Device(s)** choose the port that should receive feedback. For a single USB controller, these usually have the same name.
3. Leave the route checked and select **Apply Changes**. The top bar shows the connected ports. A **+N** badge indicates additional active routes.

## Manage routes

| Control or status | Meaning |
| --- | --- |
| Input / Output | Each input can appear once. Several routes can use the same output, indicated by **Shared**. |
| Checkbox | Clear to disable a route while keeping its settings. Check it again to re-enable it, then apply. |
| Trash | Remove the row from this profile’s route list when you apply changes. |
| Apply Changes | Validate and activate the edited route list. |
| Cancel / × | Close the editor and discard pending edits. |
| Disable All | Immediately disable all saved routes and disconnect MIDI. Re-enable the routes you need and apply. |

If a saved device is unplugged, MIDIMaster keeps the route and retries it while other available routes continue working. Reopen **MIDI Routes** after connecting a device to refresh the lists. If several devices have the same name, select the intended ports manually.

For LED rings that follow the audio playing through a binding, see [Fader configuration](Fader-configuration).
