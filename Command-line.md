Open PowerShell in the extracted project folder. If you already completed [Windows setup](https://github.com/edgarburgues/wfc-usb-connector/wiki/Windows-setup), skip to **Start a session**. For a CLI-only installation, bind the adapter to WinUSB as described there, then run:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe tools/fetch_slirp.py
```

### Start a session

This example uses channel 6, a four-hour limit and the Kaeru preset address recorded for the Pokémon Pearl test.

```powershell
.\.venv\Scripts\python.exe proto/ap.py run --channel 6 --seconds 14400 --dns 178.62.43.212
```

Keep that window open. Start registration on the DS and open a second PowerShell in the same folder:

```powershell
.\.venv\Scripts\python.exe proto/ap.py pending
```

Replace the example address below with your console's pending address:

```powershell
.\.venv\Scripts\python.exe proto/ap.py allow AA:BB:CC:DD:EE:FF
```

Continue on the DS. To finish, press **Ctrl+C** in the first window or run `.\.venv\Scripts\python.exe proto/ap.py stop` from the second. Wait for `RADIO OFF` before opening another session. [Full CLI reference](https://github.com/edgarburgues/wfc-usb-connector/blob/main/README.md#cli-setup-and-use).
