Start with the [illustrated user guide](https://github.com/wadud-abbasi/WiredCast/wiki) for setup or the [frequently asked questions](https://github.com/wadud-abbasi/WiredCast/wiki/Frequently-asked-questions) for quick fixes. The references below open Markdown pages on GitHub from the main branch.

## Using WiredCast

| I want to… | Read |
| --- | --- |
| Fix missing receivers, disconnects or USB errors | [Troubleshooting](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Troubleshooting.md) |
| Set up control or adjust pointer behavior | [KVM setup](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#first-setup) and [layout and calibration](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#layout-input-and-calibration) |
| Copy documents, photos or text | [Universal Clipboard](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#universal-clipboard) and [file transfers](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/README.md#drag-files-between-windows-and-ipad) |
| Understand startup, USB sharing and device tabs | [How WiredCast chooses and manages connections](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Architecture.md) |
| Find logs and prepare a bug report | [Logs and tests](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Troubleshooting.md#logs-and-tests) |

## What has been tested?

1. [Receiver test results](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Test-results.md) and [KVM hardware checks](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/docs/PHYSICAL_TESTS.md) cover video, control and the checks that still need hardware.
2. [Multiple USB devices](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Multi-USB.md) explains what two simultaneous device connections established and why extra tabs still use LAN video.
3. [External display findings](https://github.com/wadud-abbasi/WiredCast/blob/main/FEASIBILITY.md) and [display protocol research](https://github.com/wadud-abbasi/WiredCast/blob/main/EXTERNAL_DISPLAY_RESEARCH.md) explain why a second stream still mirrors the iPad.
4. [KVM feasibility](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/docs/FEASIBILITY.md) and [USB protocol research](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/docs/USB_PROTOCOL_RESEARCH.md) describe the input methods considered.

## Building and investigating

1. [Build and package WiredCast](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Build.md) covers the repository layout, tools and Windows packages.
2. [KVM architecture](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/docs/ARCHITECTURE.md) describes how input reaches the selected device.
3. [Display probe](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Display-probe.md) explains how to run the display diagnostics and interpret the results.
4. [Dependencies and credits](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Dependencies.md) and [KVM third-party licenses](https://github.com/wadud-abbasi/WiredCast/blob/main/kvm/licenses/THIRD_PARTY_LICENSES.md) identify the components used by WiredCast.

## Release notes

[1.0.3](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Release-1.0.3.md) · [1.0.2](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Release-1.0.2.md) · [1.0.1](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Release-1.0.1.md) · [1.0](https://github.com/wadud-abbasi/WiredCast/blob/main/docs/Release-1.0.md) · [Downloads and checksums](https://github.com/wadud-abbasi/WiredCast/releases)
