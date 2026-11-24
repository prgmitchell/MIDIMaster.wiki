# Macro editor

A macro runs a sequence of actions from one MIDI button. Use a wait between actions that need a delay, or a parallel group for actions that should start together.

![Configure Macro showing the ordered steps and the selected step’s properties](images/macro-editor.png)

## Build a sequence

1. Open a button’s **Target** field and select **Macro**. Use **Edit Macro** in the binding row to reopen **Configure Macro** later.
2. Enter a **Macro Name**. Under **Add Step**, choose **Add Action**, **Add Wait** or **Add Parallel**.
3. Select each step in **Macro Steps** and complete its **Step Properties**. For an action, select a **Target** first, then an **Action Type**.
4. Choose **Save** and press the mapped button to run the sequence. **Cancel** discards your editor changes.

## Step types

| Step | Properties and behavior |
| --- | --- |
| Action | Select a compatible Windows or integration target and one of its actions. Commands such as **Media Play/Pause** run once. For **Hotkey**, use **Learn Hotkey** or **Change Hotkey** to record the combination. |
| Value action | **Set Value** sets a supported target to the specified value. Enter **0–100%** or move the slider. For example, set an application to 30% before playing media. |
| State action | For mute, choose **Toggle**, **Mute** or **Unmute**. For a supported effect, choose **Toggle**, **On** or **Off**. An explicit state gives the same result each time the macro runs. |
| Wait | Enter the delay in **Seconds**, up to 60 seconds per wait. The next step starts after the delay. |
| Parallel Group | Select the group and choose **Add Action** to add up to eight actions. The sequence continues after the grouped actions finish. |

A macro supports up to 25 top-level steps. Use button utilities, audio destinations and supported plugin actions as step targets. **Macro**, **Soundboard** and **Switch Profile** are separate button assignments.

## Reorder and edit

Drag a top-level step to reorder the sequence, or drag a child action within its parallel group. Open a step’s menu to **Duplicate** or **Delete** it. **Previous step** and **Next step** move between entries without changing their order. [Target picker](Target-picker)
