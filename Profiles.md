# Profiles

Open **Profile** at the top of the window. A profile groups bindings, MIDI routes, plugin-specific preferences and on-screen display settings. Switching profiles loads that setup and can recall saved values for supported targets.

![Profile menu showing the active profile and controls to create, import or export a profile](images/profiles.png)

## Create or switch

1. Enter a **New profile name** and select **Create**, or press Enter. MIDIMaster opens the new, empty profile.
2. Set up its [MIDI routes](MIDI-routes) and add bindings. Edits are saved to the active profile.
3. To switch back, open **Profile** and select a saved name. A hardware button can also switch profiles using the **Switch Profile** action in the [target picker](Target-picker).

## Import, export and delete

| Control | What it does |
| --- | --- |
| Import profile (down arrow) | Open a profile JSON file. MIDIMaster loads the imported profile. If its name already exists, choose **Replace**, **Keep Both** or **Cancel**. |
| Export current profile (up arrow) | Save the active profile to a JSON file. Switch to the profile you want before exporting. Linked sound files stay at their original paths. |
| × beside a saved name | Select **Delete** to confirm or **Cancel** to keep it. Deleting the active profile returns you to **Default**. The built-in **Default** profile is protected from deletion. |
