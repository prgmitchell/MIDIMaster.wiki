# Soundboard editor

Use **Configure Soundboard** to play part or all of a local audio file from a MIDI button. Each clip has its own playback level, speed and output routing.

![Configure Soundboard showing an audio waveform, trim handles and playback routing](images/soundboard-editor.png)

## Assign and trim a clip

1. In a button’s **Target** picker, choose **Soundboard**. Choose **Pick Sound** and open an MP3, WAV, FLAC, OGG/Vorbis, M4A, MP4 or AAC file. Each file can be up to 100 MiB and 10 minutes long.
2. Use the play/pause button to audition the clip. Drag the waveform’s start and end handles to define the portion to play. **Start**, **Selection** and **End** show the time offsets and selected duration.
3. Set **Speed**, **Sound volume** and at least one playback destination. Choose **Save**, then press the button to play the clip. Use **Edit Sound** in the binding row to return.

## Playback controls

| Control | What it does |
| --- | --- |
| Trim start / Trim end | Set the boundaries on the original timeline. With a trim control focused, arrow keys move it by 10 ms, or 100 ms with Shift held. |
| Speed | Plays the selection at 0.50× to 2.00× speed, in increments of 0.05×. |
| Sound volume | Sets this clip’s playback level from 0% to 100%. |
| Monitor | Plays the clip through the selected **Output device**. Select a specific endpoint or **System default** to follow Windows. |
| Virtual microphone | Sends the clip to **MIDIMaster Virtual Microphone**. Enable routing in **Settings → Virtual Audio** and select this microphone in the receiving app. Enable **Monitor** as well to hear the clip locally. [Virtual Audio setup](Settings-Virtual-Audio) |
| Pick Sound | Replaces or relinks the file. A replacement starts with the full file selected and retains the clip’s volume, speed and routing. |
| Cancel | Discards the editor changes. |

Pressing the same button again restarts its clip. Clips on different buttons can overlap. Profile exports retain the file paths. When moving a profile to another PC, copy the audio files separately and use **Edit Sound → Pick Sound** to relink any missing files.
