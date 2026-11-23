| Symptom | What to check |
| --- | --- |
| PowerShell cannot find `gui.py` or `requirements-gui.txt` | Open PowerShell inside the extracted directory that contains both files. Run the install commands from [Windows setup](https://github.com/edgarburgues/wfc-usb-connector/wiki/Windows-setup). |
| `USBError: [Errno 13] Access denied` | Stop any other desktop or CLI session using the adapter. Wait for `RADIO OFF` in its log, then retry. If it persists, check the WinUSB binding for USB ID `0411:008B`. |
| The DS is waiting for approval | Check **Your consoles** on the PC while the DS is searching with **Nintendo Wi-Fi USB Connector** selected. Click **Allow** beside your console. |
| The app reports missing network components | Stop the session and use **Setup → Install network components**. The installer downloads the pinned packages and checks their hashes. |
| The console connection test passes but a game fails | Record the feature and error code. Check the selected service against [DNS and compatibility](https://github.com/edgarburgues/wfc-usb-connector/wiki/DNS-and-compatibility). Stop and restart the session after changing the preset. |

### Check the PC network backend

From the directory where you installed the project, run:

```powershell
.\.venv\Scripts\python.exe tools/check_network.py
```

This checks DNS and HTTP through the network backend without using the USB adapter. It requires internet access and a response from the external connection-test service.

When [reporting a problem](https://github.com/edgarburgues/wfc-usb-connector/issues), include the Windows version, console model, game and exact message. The **Activity** log may contain console names and MAC addresses. Remove those identifiers before sharing an excerpt.
