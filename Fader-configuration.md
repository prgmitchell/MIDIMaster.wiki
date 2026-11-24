# Fader configuration

Use a fader or rotary encoder to control a value, send feedback to the controller, and attach buttons for mute, solo or target assignment.

![Fader Configuration with the curve editor, live readout and modifiers](images/fader-config.png)

## Map a fader or knob

1. In **Bindings**, choose **Add Binding** and move the control. When the picker opens, choose what to control. For example, **Master** controls Windows output volume. Reopen **Target** from the row to change it later. [Target picker](Target-picker)
2. Check the row’s **Mode**. Use **Absolute** for controls that send their position, or **Relative** for encoders that send increments and decrements.
3. Click the pencil in **Actions** to open **Fader Configuration**. Edit **Name** or choose **Learn Fader** and move another control to change the input.
4. Move the fader. **Live** shows the target, percentage, main MIDI address and raw value. Choose **Save** to keep the configuration or **Cancel** to discard the draft.

If Learn finds a conflict, **Transfer Mapping** identifies the existing owner. Transferring another binding’s primary input removes that binding when you save. Cancel the transfer to keep its mapping.

## Curve and presets

The curve maps input travel to the target value. Choose a card and move the fader to check the response in **Live**.

| Curve | Response |
| --- | --- |
| Linear | Equal movements produce equal changes. |
| Exponential | Output rises quickly near the bottom of the fader’s travel. |
| Logarithmic | Output rises slowly near the bottom, giving finer control at low levels. |
| S-Curve | Small changes at both ends, larger changes in the middle. |
| Custom | Drag a dot to move it, double-click the line to add a dot, right-click an interior dot to remove it, or Alt-drag a segment to bend it. **Reset** restores the starting points. |

Open **Presets** to search **Built-in** and **My Curves**. **Save Current** stores the current shape under a name. Select a saved curve to copy it onto a binding. Use **Rename** or **Delete** in its preset entry. Deleting a preset leaves copies already applied to bindings intact.

## Outputs

![Fader feedback and LED outputs with their address and mode controls](images/fader-outputs.png)

Each binding starts with a **Feedback output** and an **LED output**. Use **+** to add another of either kind. Drag the grips to reorder rows, use **Learn** to capture an address, or enter it manually. The lock marks the two permanent rows. Added outputs can be disabled or removed.

| Output or field | What it controls |
| --- | --- |
| Feedback output | Sends the controlled value back to the hardware. Choose **Note**, **CC**, **Pitch Bend** or **Disabled**. Use the reset icon to return to the primary mapping. |
| Channel and Control | Channel is 1–16. For Note or CC, enter the note or controller number, 0–127. Pitch Bend uses the channel alone. |
| LED output · Existing | Uses the enabled feedback address. Its channel and control come from **Feedback output**. Pitch Bend always follows position, so a meter or always-lit indicator needs a separate LED address. |
| LED output · Automatic | Uses a known mapping for an X-TOUCH encoder ring or a supported Mackie channel meter. If the mapping is unknown, select a manual type. |
| LED output · Note or CC | Sends to a separate LED address on the paired MIDI output. Enter the address from the controller’s MIDI map if the LED sends no input that Learn can capture. |
| LED output · Mackie meter | Select strip 1–8 for a compatible controller in Mackie Control mode. The channel is fixed at 1. This also works with a named network MIDI route. |

**Follow Value** shows the controlled parameter. **Audio Reactive** shows the highest available audio peak across the binding’s targets and fades to dark in silence. **Always On** keeps the indicator lit. Windows master, application, playback and recording targets supply peaks, as do supported Wave Link channels, mixes and channel-in-mix targets. A muted or unavailable source contributes no level. Use separate addresses for independent lights and motor feedback.

### X-TOUCH MINI audio-reactive ring

![X-TOUCH MINI LED output with Type set to Automatic and Audio Reactive selected in the feedback-mode menu](images/fader-led-mode.png)

1. In **MIDI Routes**, pair the **X-TOUCH MINI** input with its output and choose **Apply Changes**.
2. Learn a rotary knob and give it an audio target. Use **Master** for the whole Windows output or an application for its own level.
3. In **Fader Configuration → Outputs**, set the permanent **LED output** type to **Automatic**. Open the feedback-mode icon immediately to the right of the address fields and choose **Audio Reactive**. Select **Save**.
4. Play audio through the selected target. The ring follows the audio while the knob controls volume. In standard mode, the factory Layer A knobs send CC 1–8. In Mackie Control mode, use a **Relative** binding for the encoder.

If the knob changes volume but the standard-mode ring stays dark, confirm the route sends to the X-TOUCH MINI output. MIDIMaster sends ring updates on the learned knob’s MIDI channel. The controller receives ring updates on its global channel, so the channels must match. [MIDI routes](MIDI-routes) · [Behringer MIDI map](https://mediadl.musictribe.com/media/PLM/data/docs/P0B3M/QSG_BE_0808-AAF_X-TOUCH-MINI_WW.pdf#page=10)

## Modifiers

Use **Modifiers → +**, choose a function, then press the MIDI button that will perform it. Each modifier has its own **Learn**, behavior menu and remove control. Drag the grip or focus it and press Alt+Up or Alt+Down to reorder.

| Modifier | Behavior |
| --- | --- |
| Mute | **Toggle** flips mute on each press. **Match** flips mute on each change between off and on, for a latching control. |
| Solo | Isolates the binding’s supported Windows audio or Wave Link sources. **Toggle** engages solo on one press and restores the previous mute states on the next. **Match** solos while the control is on. |
| Assign | Acts on the focused application. **Add** appends it to the target list. **Replace** makes it the sole target. **Clear** removes all targets, or assigns the focused app if the list is already empty. |
