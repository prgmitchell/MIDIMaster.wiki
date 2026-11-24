# Add Binding

Open **Bindings → Add Binding** to learn a control from a connected MIDI device. One movement identifies the input port, MIDI channel and message for the new row.

![Waiting for MIDI Input dialog prompting you to move a control](images/add-binding.png)

## Learn a control

1. Check that your controller has an enabled [MIDI route](MIDI-routes).
2. Select **Add Binding**. When **Waiting for MIDI Input** appears, move the fader, turn the knob or press the button you want to assign. Use the × to cancel listening.
3. MIDIMaster creates a row and opens the [target picker](Target-picker). For example, choose **Master** to adjust Windows output volume.
4. Try the control, then double-click the new row’s name to rename it. Use the pencil for [fader settings](Fader-configuration) or [button settings](Button-configuration).

## When the control is already assigned

If it is already the main control of another binding, MIDIMaster identifies the existing binding. Edit that row or learn a different control. If the control is assigned to a modifier or indicator, **Transfer** moves that mapping to the new binding. **Cancel** keeps its previous assignment.
