## Connecting and mirroring

### Why doesn't WiredCast appear in Screen Mirroring?

Check the name above the preview. On Ethernet or Wi-Fi, put both devices on the same local network and check that it allows Bonjour discovery. On USB with internet sharing, unlock the device, trust the PC and wait for the USB network to be ready. Open Control Center, tap Screen Mirroring and select the name for your tab.

[Choose a connection](https://github.com/wadud-abbasi/WiredCast/wiki/Connections) · [How discovery works](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Architecture.md#discovery)

### Can I mirror two devices over USB?

Device 1 manages the USB video connection and Windows internet sharing. Use Add device for each additional LAN stream. Each tab has its own AirPlay name. You can still use a USB cable for KVM input on a LAN stream. [Read the two-device USB test results](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Multi-USB.md#what-we-measured).

### Why does video work while Safari is offline?

Direct USB capture carries video only. To share the PC's connection, use Automatic connection on a supported USB device and check the sharing status in Connection details. Try a fresh page in Safari. If it fails, [check the USB address and DHCP](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Troubleshooting.md#reconnecting-and-changing-ports).

### Why is the USB sharing service stopped?

It runs on demand. If Windows keeps asking for approval on ordinary connections, enable WiredCast USB sharing during setup with the same Windows account you use for WiredCast. Driver and USB mode changes still require approval. [How automatic sharing works](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Architecture.md#automatic-usb-sharing).

### Why does Screen Mirroring disconnect after a few seconds?

A larger video request can cause the device to send a format the H.264 receiver cannot decode. In Receiver settings, select Video and audio, set Width to 1920 and Height to 1080, apply and reconnect. For other causes, [check the capture log and symptoms](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Troubleshooting.md).

## Windows and control

### Where are the KVM settings?

1. Right-click WiredCast near the clock and choose Open WiredCast.
2. Select the tab for the device you want to control.
3. Click KVM settings under the preview. Check the selected device code before starting control.

The tray still offers Stop all KVM input. Press Ctrl+Alt+Shift+Esc to release captured input. [KVM setup with screenshots](https://github.com/wadud-abbasi/WiredCast/wiki/KVM) · [Input link options](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#which-input-link)

### Do I need Developer Mode to mirror?

No. AirPlay works without it. For Apple-based keyboard, mouse and clipboard access, use Diagnostics in KVM settings to check trust, Developer Mode and the developer image. [Follow the input setup steps](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#first-setup).

### Why is there no window at sign-in?

WiredCast starts near the clock. Double-click its icon to open it. A saved KVM connection waits for a picture on its tab when Start control when mirroring connects is checked. If the icon is missing, check Startup apps in Task Manager. [Sign-in and KVM behavior](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Architecture.md#sign-in-and-kvm).

### How do I use full screen or return to the preview?

Select Open in another window, click that window and press Alt+Enter. Press Esc to leave full screen. Close the window or choose Show preview here to bring the picture back into WiredCast. [Window controls and device tabs](https://github.com/wadud-abbasi/WiredCast/wiki/Windows-and-startup).

### Can I move an app onto an independent iPad desktop?

No. The [external display tests](https://github.com/wadud-abbasi/WiredCast/blob/main/FEASIBILITY.md) produced a second picture showing the same apps. To see two different devices side by side, use Add device and open each picture in its own window.

## Files and troubleshooting

### Why did my dropped document disappear in Messages?

A drop puts the document on the clipboard. The focused app decides whether it can paste that format. Focus the draft and enable document pasting in Clipboard before dropping. If the attachment is missing, paste into Files and use Share from there. [Messages attachment instructions](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#attach-files-in-messages).

### Why did only one device receive my copy?

One device at a time can share the Windows clipboard. Enable Universal Clipboard on the intended tab, start control and make a fresh copy. Zip folders first. Each transfer can contain up to 32 files totaling 32 MiB. [Clipboard options and limits](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#universal-clipboard).

### Where can I test transfer speed?

Select a device in KVM settings under Connection. Open Clipboard and choose Test link. It measures transfers in both directions over the input link. AirPlay may take a different route and the device chooses its video bitrate. [Interpreting the results](https://github.com/wadud-abbasi/WiredCast/wiki/Clipboard-and-files#test-transfer-speeds).

### Which logs should I check?

Right-click WiredCast near the clock, open Help and choose Open logs folder. Check `connections.log` for connection changes and `capture.log` for video problems. Remove device identifiers and local addresses before sharing excerpts. [Logs and tests](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Troubleshooting.md#logs-and-tests).

[Documentation index](https://github.com/wadud-abbasi/WiredCast/wiki/Documentation) · [Report a problem](https://github.com/wadud-abbasi/WiredCast/issues)
