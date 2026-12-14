## Choose the video route

| Connection | What to do |
| --- | --- |
| Ethernet or Wi-Fi | Join the same local network as the PC. Disconnect USB for automatic LAN selection on the first receiver. Allow local [Bonjour discovery](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Architecture.md#discovery). |
| USB-C with PC internet sharing | Use a data cable, unlock the iPad, trust the PC and approve the sharing prompt if requested. Wait for the USB network to become ready, then select WiredCast in Screen Mirroring. USB networking is experimental and currently targets Apple product ID 12AB. |
| Direct USB capture | Open USB connection and select Return to direct USB capture. Unlock the trusted iPad and select it if prompted. This video-only mode uses the USB capture driver and does not share PC internet. |

## Connect using AirPlay

1. Open WiredCast from Start. Check the receiver name above the preview.
2. On the iPad or iPhone, open Control Center and tap Screen Mirroring.
3. Choose the exact receiver name shown. When using USB sharing, wait for the USB network to become ready first.

The preview follows the active connection automatically. The header names the route. Select Connection details to see network addresses, sharing status and USB driver information. The bottom line reports the next step or live frame statistics. Retry restarts a failed connection. If Safari is offline while USB video works, see [USB sharing recovery](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Troubleshooting.md).

![Main receiver with the active route, connection details and preview controls](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/receiver.png)

The video route and [KVM input link](https://github.com/wadud-abbasi/WiredCast/wiki/KVM) are independent. You can control a LAN picture over USB. WiredCast does not need Bluetooth.

[Add another device](https://github.com/wadud-abbasi/WiredCast/wiki/Windows-and-startup) · [Screen Mirroring on Apple devices](https://support.apple.com/en-us/102661) · [Troubleshooting](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Troubleshooting.md)
