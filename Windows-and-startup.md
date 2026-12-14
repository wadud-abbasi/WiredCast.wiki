## Watch in a window or use the main menu preview

1. Connect in Screen Mirroring. Each device opens in its own window when the first picture arrives. An open main menu stays open. When the menu is hidden, only the device window appears. The yellow Alt+Enter hint fades away.
2. Press Alt+Enter to fill the monitor. Press Esc or Alt+Enter to restore the window. Rotation keeps the picture in proportion.
3. Close the window to return to the preview in the main menu. KVM follows the picture automatically in Mirrored picture mode. Black bars stay outside device control.
4. Select Open in another window to move the picture out again. If you open the main menu while the window is still open, select Show preview here to bring it back.

![Window with the receiver name and connection instructions](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/preview.png)

![The temporary Alt+Enter hint at the bottom left of the window](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/preview-hint.png)

## Switch between devices

1. Select Add device. A ribbon appears above the preview. Each tab has its own AirPlay name, such as WiredCast-2.
2. Open Screen Mirroring on the next device and choose the name shown on its tab.
3. Open KVM settings for that tab. Choose the matching trusted device code and select Start control once to save it. AirPlay names and device codes are separate. Check this assignment again before reusing a tab for another device.
4. Keep device windows open side by side. Close KVM settings and other settings dialogs before switching tabs. Selecting a tab changes the main menu without closing any device window. Closing KVM settings keeps control available in the background. Choose Stop first to end input.
5. Select Remove device to stop an extra receiver. Its saved settings remain available for that number.

Device 1 owns the USB adapter and the PC's internet sharing configuration. Extra tabs use LAN video to avoid interrupting that connection. A pale yellow USB reminder appears briefly in the lower left when you select an extra tab. KVM can still use a USB cable with a LAN preview.

![Device 2 with a temporary USB reminder at the lower left](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/additional.png)

![Device 1 with its window open and Show preview here available in the main menu](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/window-open.png)

WiredCast provides up to eight receiver slots. Available bandwidth and decoding capacity determine how many streams run smoothly. Separate listeners and window routing have been tested. Simultaneous video and input with several physical iPads still need [hardware verification](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Test-results.md).

## Startup and the notification area

1. WiredCast starts in the notification area at Windows sign-in. Setup adds a sign-in task for the installing account. It runs without administrator rights and checks the Windows Startup apps setting. Windows can delay the regular startup entry. Only one receiver starts.
2. Right-click the WiredCast icon near the clock and select Open WiredCast. You can also double-click the icon or search for WiredCast in Start.
3. Change Start WiredCast at sign-in to enable or disable automatic launch. WiredCast stays listed in Task Manager under Startup apps. Reopen the tray menu to see changes made there.
4. All devices share one WiredCast icon. Choose Stop all KVM input to release control without ending video. To adjust input, choose Open WiredCast, select the device tab and click KVM settings under the preview.
5. Close the main menu to hide it. Restart WiredCast ends active sessions and starts the app again. Exit WiredCast stops the receivers and releases sharing.

![Notification menu with sign-in, Help, restart and exit controls](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/tray.png)

## Get help

Right-click the WiredCast icon near the clock and open Help. User guide, [Frequently asked questions](https://github.com/wadud-abbasi/WiredCast/wiki/Frequently-asked-questions) and [Documentation](https://github.com/wadud-abbasi/WiredCast/wiki/Documentation) open the wiki in your default browser. Open logs folder opens File Explorer on this PC. See [Logs and tests](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Troubleshooting.md#logs-and-tests) for help choosing a log.

![Help menu with the three wiki pages and Open logs folder](https://raw.githubusercontent.com/wadud-abbasi/WiredCast/main/docs/images/help.png)

[Configure KVM](https://github.com/wadud-abbasi/WiredCast/wiki/KVM) · [Multi-USB investigation](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Multi-USB.md)
