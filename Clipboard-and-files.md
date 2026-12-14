1. [Configure KVM](https://github.com/wadud-abbasi/WiredCast/wiki/KVM) for the intended device.
2. Choose Stop if control is active. Select Clipboard and enable Universal Clipboard.
3. Choose Start control. Copy a new item after the connection is ready.

## Clipboard and file transfers

Universal Clipboard is optional. Only one iPad can share the Windows clipboard at a time. New copies can replace clipboard contents even when another window is active. Stop sharing before copying sensitive material.

- To the device — Click Send files to choose files, drag them onto the picture or button, or copy them in Explorer. Choose Find apps to also save dropped documents in the selected app’s WiredCast folder under On My iPad.
- Messages — Turn on Documents, including PDFs and Word files to request Paste after a document drop. Focus the message field first. For mixed drops, enable both paste options. Verify the draft before sending. If Messages ignores a document, paste it into Files and share it from there. See [Messages attachment instructions](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#attach-files-in-messages).
- To Windows — Copy in Files or Photos, then drag Drag file from device into Explorer. Hover for the filename. A name such as `Device-1.docx` means the source app supplied Word document data without a usable filename. It is the first staged item in that copy.
- Limits — Up to 32 files and 32 MiB per transfer. Zip folders first. Save incoming files outside the temporary cache to keep them.

![Clipboard options for saving files and pasting documents or media](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/clipboard.png)

A drop uses the clipboard and can request Paste in the focused app. Its coordinates do not select an app or destination folder. For details, see the [file transfer reference](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#drag-files-between-windows-and-ipad).

## Test transfer speeds

Open KVM settings, select Clipboard, and click Test link. The test uses temporary data to measure transfers in both directions over the selected input link. You can run it during control with clipboard sharing off. Results appear beside the test. If a different video setting is suggested, choose Review video to see the change and decide whether to restart AirPlay. AirPlay may use a different route, and the iPad chooses its bitrate.

[Adjust video and audio](https://github.com/wadud-abbasi/WiredCast/wiki/Video-and-audio)
