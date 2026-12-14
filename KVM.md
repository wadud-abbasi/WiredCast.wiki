Mirroring and control are separate. Set up KVM only if you want to send input or use clipboard sharing. The steps below describe the tested iPad setup.

## Diagnostics and first use

1. Open WiredCast, select the device tab and click KVM settings below the preview. Select Diagnostics.
2. Choose Set up input. This prepares Python and the Apple connection libraries for your account. No separate Git, Xcode or Bluetooth setup is required.
3. Attach one unlocked iPad over USB and trust this computer. Under Connection, select USB cable, choose Discover and select its device code. Record which iPad the code identifies.
4. Return to Diagnostics and choose Check connection. If the Developer Mode setting is hidden on the iPad, choose Show Developer Mode.
5. On the iPad, open Settings and select Privacy & Security.
6. Enable Developer Mode, review Apple's warning, restart and confirm.
7. If the input service is still missing, choose Mount image in Diagnostics. This downloads a signed developer image and sends personalization identifiers and a nonce to Apple for a signing ticket. Check the connection again after the mount.
8. For network control, choose Pair LAN over USB while attached. This authorizes the PC to control that iPad on the local network. Repeat the device steps for each iPad. Test pointer moves the pointer without clicking.

![Diagnostics panel with input setup, Developer Mode, developer image and LAN pairing controls](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/diagnostics.png)

## Connection and shortcuts

Choose Auto (USB first) to prefer a cable and fall back to the same paired iPad on LAN. Select USB cable or Paired LAN to lock the control link to one route. A saved LAN code can appear even when the device is offline.

Choose Start control to save and connect. The Start control when mirroring connects checkbox is on by default. When enabled, KVM loads silently with the receiver for a saved device. Input and clipboard sharing wait for a picture on that tab. Verify the selected device before sharing because the AirPlay name alone cannot confirm identity. Clear it for manual activation. If clipboard sharing was saved, it resumes with control. Choose Stop to edit settings. Ctrl+Alt+Shift+Esc releases captured input. Swap Ctrl and Command lets Windows Ctrl shortcuts act as Command shortcuts on iPadOS.

![Connection settings for preview control, device selection, scrolling and emergency release](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/connection.png)

## Physical edge layout

1. On the first receiver, choose Physical device edge to work directly on the iPad without a preview.
2. Drag the teal device next to a monitor. Start and Length place the shared edge on that monitor.
3. Choose Start control and push the pointer through the shared edge. Cross back to return. Increase resistance if the pointer crosses accidentally.

![Layout panel placing the physical iPad to the left of the Windows monitors](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/layout.png)

[Share files](https://github.com/wadud-abbasi/WiredCast/wiki/Clipboard-and-files) · [Input troubleshooting](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#troubleshooting)
