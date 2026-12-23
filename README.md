# Tab Recorder

**[Open Tab Recorder](https://brandons7.github.io/tab-recorder/)** in desktop Chrome or Microsoft Edge. No installation or GitHub account is required.

Record the sound from one browser tab, listen back, then save an MP3 or WAV on your device. Each recording can last up to 15 minutes, including time spent waiting for playback.

## Make your first recording

1. **Open two tabs in the same browser.** Keep the recorder in one. In the other, open the audio you want to capture and pause it at the beginning.
2. **In the recorder, click Record a tab.** Choose the tab containing the audio. Leave tab audio enabled and click **Share**. Sharing a window or an entire screen won’t work.
3. **Start playback in the audio tab.** The recorder waits for sound. Switch back to check that the clock is counting and the left and right audio meters are moving. Keep both tabs open and your computer awake.
4. **Click Stop recording** in the recorder when the audio ends. Listen to the preview. If a quiet opening or ending is missing, turn off **Trim silence at both ends** to restore it.
5. **Name and save your file.** Choose **MP3** or **WAV**, then click **Save MP3** or **Save WAV**. Choose a location if prompted. Otherwise, check your browser’s downloads. Verify the file before you close the recorder or start a new recording.

For a quick test, try a 10-second clip first. To share the tool with someone else, send them the [recorder link](https://brandons7.github.io/tab-recorder/). Your recording stays on your device.

## Recording options

| Control | What it does |
| --- | --- |
| File name | Leave it blank to use the recording date and time. |
| MP3 | Saves a smaller 256 kbps file for everyday listening. |
| WAV | Saves uncompressed 16-bit, 48 kHz audio for editing. |
| Trim silence at both ends | Removes quiet space before and after the audio, keeping a short margin. Pauses in the middle stay intact. |
| Hear while recording | Leave this on to listen as you record. Turn it off before recording to request silent playback. |
| Stop after | Enter minutes and seconds, such as **03:30**. The timer begins with the first sound and keeps counting during pauses or buffering. |

## Troubleshooting

- **The tab isn’t listed.** Check that both tabs are in the same desktop browser and profile. Open the recorder directly in its own tab.
- **The clock stays at zero.** Check playback in the selected tab. If needed, stop and reconnect with tab audio enabled. Chrome calls the option **Also share tab audio**. Edge may call it **Share with tab audio**.
- **The browser asks about screen sharing.** This is the browser’s way to grant access to a tab. The recorder accepts only a browser tab with audio and discards the picture. No video is saved.
- **The ending is cut short.** Turn off the optional timer if playback might stall. The 15-minute limit still applies.
- **Saving didn’t finish.** Keep the recorder open and try saving again. You can also choose WAV. Closing or refreshing the page clears unsaved audio.

## Privacy and permissions

The recorder processes audio locally. It does not request microphone access, upload recordings, or use analytics. The hosting provider receives the normal web request when you open the page. External links in the credits open only when you follow them.

Record only audio you have permission to keep. Get everyone’s consent before recording a conversation.

## Run a local copy

The complete app is in [index.html](index.html). Save the raw HTML file and open it in desktop Chrome or Edge. It includes the audio encoder, so the recorder itself can run offline. The source tab may still need internet access.

MP3 encoding uses [LAME](https://lame.sourceforge.io/) through [@breezystack/lamejs 1.2.7](https://github.com/shijinyu/lamejs/tree/1fb0ef5fa177413107e2e107d054a9b994e3f79c). The library notices and license text are under **Privacy & credits** in the app.
