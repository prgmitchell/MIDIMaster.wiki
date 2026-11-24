# Virtual Audio

Open **Settings → Virtual Audio** to combine a physical microphone and selected Soundboard clips into one Windows recording device. Choose **MIDIMaster Virtual Microphone** in the app that should receive the mix.

![Virtual Audio settings for the MIDIMaster virtual microphone](images/settings-virtual-audio.png)

## Set up routing

1. Select **Install Virtual Audio** and approve the Windows prompt. Setup installs the signed USBIP driver and MIDIMaster audio service. USB devices may briefly reconnect.
2. If Windows requests a restart, choose **Restart Now** or **Later**. After restarting, return to **Virtual Audio**.
3. Enable **Routing** and select the physical **Microphone** to include. **Follow system default** tracks the Windows default recording device.
4. In each Soundboard clip you want to send, enable **Virtual microphone**. Enable **Monitor** on that clip as well if you want to hear it locally.

## Routing and levels

![Configured virtual microphone routing with gain controls, live levels and component health](images/settings-virtual-audio-routing.png)

| Control | What it does |
| --- | --- |
| Routing | Starts or stops the mix sent to the virtual microphone. If routing fails, check the status, then toggle routing off and on to retry. |
| Microphone | Selects one recording device or the system default. A saved device can be marked unavailable if it is disconnected. |
| Microphone gain | Adjusts the microphone input from −24 to +24 dB. The initial setting is 0 dB. |
| Soundboard gain | Adjusts the combined Soundboard level from −24 to +12 dB. The initial setting is −6 dB. |
| Levels | **Microphone** and **Soundboard** show the two inputs. **Final output** shows the mix. **Limiter** shows the amount of gain reduction in dB. |

## Component health and recovery

**Component health** shows the USBIP driver version, audio service status and virtual microphone availability. The available actions depend on the installation state.

| Action | When to use it |
| --- | --- |
| Update Virtual Audio | Installs the version of the audio service included with this copy of MIDIMaster when an update is available. |
| Repair Virtual Audio | Runs setup again to repair the device and service. A blocked driver version displays a specific explanation. Follow the instructions shown for that version. |
| Copy Diagnostics | Copies troubleshooting details when the panel reports that Virtual Audio needs attention. |
| Remove Virtual Audio | Removes the MIDIMaster virtual device and service. The shared USBIP driver stays installed. |
