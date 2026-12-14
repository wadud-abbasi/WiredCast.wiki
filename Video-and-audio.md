[Test the input link](https://github.com/wadud-abbasi/WiredCast/wiki/Clipboard-and-files#test-transfer-speeds) to measure file transfer speeds. AirPlay can use another route. Your device chooses the actual video bitrate.

## Change picture and sound settings

1. Open Receiver settings and select Video and audio.
2. Enter Width and Height in pixels. Use even numbers up to 1920 on the longer side and 1080 on the shorter side. For example, try 1600 × 900. The preview follows the incoming picture when you rotate the iPad, so you can leave the fields unchanged.
3. Check Keep aspect ratio to link the current dimensions. Changing either dimension updates the other. For example, starting at 1920 × 1080 and entering 1280 for width sets height to 720. Linked sizes round to even pixels and stay within the receiver limits. Clear the checkbox to edit independently.
4. Set the frame rate up to 60 fps, adjust volume or try GPU decoding. Apply saves the link setting and restarts the receiver. Reconnect from Screen Mirroring if needed. The iPad chooses the final video dimensions.

The bundled host decodes H.264. Larger AirPlay requests have caused the iPad to send an incompatible stream and disconnect within seconds. A lower frame rate cannot fix that format mismatch. Full screen scales the picture to your monitor independently of this limit.

![AirPlay resolution, frame rate, audio synchronization, volume and decoder settings](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/video.png)

![Linked dimensions at 1600 by 900 with Keep aspect ratio selected](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/video-linked.png)

## Connection and recovery

Set the AirPlay name, internet uplink, USB behavior and retry policy here. Choose Verbose when investigating a problem. Logs are under `%LOCALAPPDATA%\WiredCast\Logs`. Numbered receivers use separate log files. Return to Connection changes for everyday use.

![Connection and recovery options with a description of the selected receiver name](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/recovery.png)

## Can one iPad use a second desktop?

Open Receiver settings, choose iPad displays and run External Display Diagnostics to inspect active modes on one USB-connected iPad. This check leaves the primary preview running. The attached M3 iPad Air produced two simultaneous video streams, but the temporary window mirrored the same apps. Create iPad Extended Display stays disabled.

![WiredCast display diagnostics with desktop creation disabled](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/displays.png)

[Physical test results](https://github.com/wadud-abbasi/WiredCast/blob/main/FEASIBILITY.md) · [Build and run the probe](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Display-probe.md) · [Protocol research](https://github.com/wadud-abbasi/WiredCast/blob/main/EXTERNAL_DISPLAY_RESEARCH.md)
