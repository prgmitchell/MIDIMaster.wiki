# Open Application

Assign a MIDI button to launch an application or Windows shortcut with optional arguments.

![Open Application with the application chooser and optional parameters field](images/open-application.png)

## Choose an application or shortcut

1. Open a button’s **Target** field, select **Utilities**, then **Open Application**. In a macro, select **Open Application** as an action step’s target.
2. Click **Choose Application**, select an executable or `.lnk` shortcut, and check the path in **Application or shortcut**.
3. If the program accepts launch arguments, enter them in **Parameters (optional)**. For example, `--profile "My Profile"` passes a profile name containing a space. For a shortcut, MIDIMaster appends these parameters to the arguments saved in the shortcut.
4. Select **Save**. Press the mapped button to launch the application. To edit the path or arguments, select **Open Application** again in the picker. **Cancel** discards the current changes.

To bring an already-running application to the front, choose **Window Focus** in the target picker. [Target picker](Target-picker)
