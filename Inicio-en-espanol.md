### Prepara Windows

Necesitas el Nintendo Wi-Fi USB Connector original, Windows 10 u 11 de 64 bits, Python 3.12 de 64 bits con el lanzador `py` y acceso a internet. Conecta el adaptador directamente al PC y sigue la [guía de WinUSB](https://github.com/edgarburgues/wfc-usb-connector/blob/main/driver/README.md). En Zadig, comprueba que el dispositivo seleccionado tiene el identificador **0411:008B** antes de instalar el controlador.

[Descarga el ZIP del proyecto](https://github.com/edgarburgues/wfc-usb-connector/archive/refs/heads/main.zip), extráelo y abre PowerShell en la carpeta donde aparece `gui.py`. Ejecuta:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-gui.txt
.\.venv\Scripts\python.exe tools/fetch_slirp.py
.\.venv\Scripts\python.exe gui.py
```

### Registra la consola

1. En **Overview**, elige el servicio DNS. Para reproducir la prueba documentada de Regalo Misterioso en Pokémon Perla, selecciona el canal **6** y **Kaeru WFC / Wiimmfi**. Pulsa **Start connection**.
2. Entra en los ajustes de la Conexión Wi-Fi de Nintendo desde un juego compatible de DS y elige el **Conector USB Wi-Fi de Nintendo**.
3. Cuando aparezca tu consola en **Your consoles**, pulsa **Allow**, continúa en la DS y ejecuta la prueba de conexión. Después, comprueba la función en el propio juego.
4. Detén la sesión al terminar. Para la siguiente basta con abrir PowerShell en la misma carpeta y ejecutar la última línea del bloque anterior.

Si aparece **Access denied**, cierra cualquier otra sesión que esté usando el adaptador y espera a ver `RADIO OFF`. Si la prueba de conexión pasa y el juego falla, anota el servicio, la función y el código de error. La prueba de Pokémon Perla se registró el 25 de septiembre de 2026. Wii y multijugador siguen pendientes de validación. [Resultados en hardware](https://github.com/edgarburgues/wfc-usb-connector/blob/main/docs/HARDWARE.md#successful-mystery-gift-test-2026-09-25).
