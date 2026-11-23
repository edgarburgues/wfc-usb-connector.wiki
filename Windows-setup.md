## What you need

An original Nintendo Wi-Fi USB Connector (USB ID `0411:008B`), Windows 10 or 11 x64, 64-bit Python 3.12 with the Windows Python launcher, and an internet connection. The project's physical adapter test used Windows 11.

## Set up the adapter

1. Plug the connector directly into a USB port on the PC.
2. Follow the [project's WinUSB guide](https://github.com/edgarburgues/wfc-usb-connector/blob/main/driver/README.md) to open Zadig. Under **Options → List All Devices**, find **Nintendo Wi-Fi USB Connector** and match **both** halves of the USB ID before installing WinUSB. The installation changes the driver for the selected device.
3. Check the adapter in PowerShell. Its status should be `OK`.

```powershell
Get-PnpDevice -InstanceId 'USB\VID_0411&PID_008B*'
```

## Install and launch the app

[Download the source ZIP](https://github.com/edgarburgues/wfc-usb-connector/archive/refs/heads/main.zip) and extract it. Open a regular PowerShell window in the directory that contains `gui.py`. Run these commands there:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-gui.txt
.\.venv\Scripts\python.exe tools/fetch_slirp.py
.\.venv\Scripts\python.exe gui.py
```

The first three commands prepare the local environment. For later sessions, run just the last command. Once **Overview** opens, [connect your console](https://github.com/edgarburgues/wfc-usb-connector/wiki/Connect-your-console).
