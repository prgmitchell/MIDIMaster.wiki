# Button configuration

A button can mute audio, trigger a command, switch profiles or run a macro or sound. The binding’s **Target** determines what it does. **Button Configuration** sets the MIDI input and indicator light.

![Button Configuration with button light, indicator output and live MIDI state](images/button-config.png)

## Map a button

1. In **Bindings**, select **Add Binding** and press the hardware button. When the picker opens, choose a destination and select its action. For a microphone mute, choose the microphone under **Recording Devices**, then **Toggle Mute**. [Target picker](Target-picker)
2. Check the row’s **Mode**. For mute, **Toggle** flips mute on each press of a momentary button. **Match** flips mute whenever a latching control changes between on and off.
3. Click the row’s pencil to open **Button Configuration**. Edit **Name** or use **Learn Button** to replace the primary MIDI mapping. A **Transfer Mapping** prompt identifies the previous owner. Taking another binding’s primary input removes that binding when saved.
4. Press the button and check **Live**. It shows the on/off state, main MIDI address and value. Choose **Save** to keep changes or **Cancel** to discard them.

## Button light

| Setting | When the LED lights |
| --- | --- |
| Disabled | Disables button-light feedback. |
| When Mapped | Lights when the button has a complete, available assignment. For a hotkey this includes the recorded combination. |
| When On | Lights when the target reports an active state, such as muted. For actions without a reported state it follows the button input. |
| When Off | Inverts the reported state, or the input state for actions without state feedback. |
| While Pressed | Follows the physical button press and release. |

Under **Indicator output**, choose **Note** or **CC**, **Channel** 1–16 and **Control** 0–127. Use the learn icon if the LED’s address can be captured from the controller. The reset icon restores the primary button’s address. Select the controller’s output in **MIDI Routes** so it can receive the feedback.

## Edit an action

Use the row’s **Target** menu to change a destination or action. For a button with a macro or clip, the **Value** column also provides **Edit Macro** or **Edit Sound**. A single button can combine ordinary targets with one macro or one sound. [Macro editor](Macro-editor) · [Soundboard editor](Soundboard-editor)
