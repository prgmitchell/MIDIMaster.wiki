# Voicemeeter

Open **Plugins → Voicemeeter** to control Voicemeeter Standard, Banana or Potato. The dashboard shows the connected edition, input strips, output buses and live signal levels.

![Voicemeeter dashboard with connection controls, target setup and live channels](images/plugin-voicemeeter.png)

## Connect and configure targets

1. Start Voicemeeter and select **Connect**. To start it from MIDIMaster, choose the installed edition under **Edition used by the Launch button** and select **Launch**.
2. Enable **Auto connect when Voicemeeter is running** to attach automatically for this profile. **Disconnect** ends the connection.
3. Optionally enter **MacroButton aliases** or **Preset slots**, one numbered label per line, such as `1: Stream mute` or `1: Headphones`. Choose **Save target setup**. MacroButtons use numbers 1–80 and preset slots use 1–256.

**Show** brings up the mixer window. **Refresh** reloads device assignments and channel state. **Restart engine** asks for confirmation and briefly interrupts audio. **Live channels** displays strip and bus meters while the dashboard is visible.

## Binding targets

Open **Integrations → Voicemeeter** in the target picker. Available controls depend on the edition and whether a strip is physical or virtual.

| Target group | Available controls |
| --- | --- |
| Input Strips · fader | Gain, pan left/right and front/rear, Color X/Y, Audibility, compressor, gate, limiter, modulation FX X/Y, low/mid/high EQ, denoiser, and reverb, delay and external FX 1/2 sends. |
| Input Strips · button | Mute, solo, mono, mute center, EQ on or A/B, and post-fader switches for reverb, delay and FX 1/2. |
| Output Buses · fader | Gain and reverb, delay and FX 1/2 return levels. |
| Output Buses · button | Mute, mono/stereo reverse, EQ on or A/B, select and monitor. Bus modes include Normal, Mix Down A/B, Stereo Repeat, Composite, TV Mix, Up Mix 2.1/4.1/6.1, Center Only, LFE Only and Rear Only. |
| Strip Routing | On a button binding, choose a strip and an A or B bus to toggle that assignment. |
| Hardware Devices | On a button binding, choose a hardware input or output slot, then a device or **Clear device**. Changing devices may interrupt audio. |
| MacroButtons | Select one of 80 buttons and choose **Toggle** or **Push / Release**. Aliases from the dashboard appear here. |
| Presets | Select a configured slot to recall it with a button. |
| Engine Actions | Map a button to **Show Voicemeeter** or **Restart Audio Engine**. |
