# Actualizar

Actualizar **no borra tu calibración**. El instalador conserva el bloque `SAVE_CONFIG` de `printer.cfg` (PID,
Z-offset, mallas e input shaper), `tortillery_vars.cfg` (pressure advance, aceleración y extrusor), la carpeta
`config/ajustes/`, `tortillery_ai.cfg` y `telegram.cfg`. Además, guarda una copia `.orig` de cada archivo que
reemplaza.

Lo que sí se pierde son los cambios hechos a mano en `printer.cfg`: ponlos en `config/ajustes/`
([Personalizar](Personalizar)).

## Desde Mainsail (lo normal)

_Máquina › Actualizar › `tortillery`_. Actualiza configs, macros y la pantalla (KlipperLCD) a la última versión
publicada.

- Solo instala **versiones firmadas** por Tortillery+. Una versión sin firma válida no se instala.
- Nunca actualiza mientras imprime: espera a que termine.
- Lo que ha hecho queda en `journalctl -u tortillery-update -n 50` y en `/var/log/tortillery-update.log`.
- El firmware de la pantalla (`.tft`) y de la placa (`klipper.bin`) no van por aquí: van por USB.

## Por USB, sin internet

La carpeta [`USB`](https://github.com/tecxion/tortillery-plus/tree/main/USB) del repositorio es siempre la última
versión, firmada.

1. Descarga el repositorio: botón verde **Code › Download ZIP** y descomprímelo.
2. Copia **todo lo que hay dentro** de la carpeta `USB` (no la carpeta, su contenido) a la raíz de un pendrive FAT32.
   Si quieres, añade `wifi.cfg` o `telegram.cfg`
   ([ejemplos](https://github.com/tecxion/tortillery-plus/tree/main/ejemplos/usb)).
3. Con la impresora apagada, pon el pendrive y enciéndela. Graba sola la placa y la pantalla, solo si han cambiado, y
   la pantalla vuelve a arrancar. Tarda unos minutos: no la apagues.
4. Por SSH, instala configs, macros y pantalla:

   ```bash
   sudo bash ~/printer_data/gcodes/USB/tortillery_plus/install.sh PRO     # o PLUS
   sudo reboot
   ```

5. Quita el pendrive.

> [!NOTE]
> La impresora comprueba la firma (`SHA256SUMS.sig`) antes de grabar nada. Si un archivo se ha cambiado o la copia
> está corrupta, no graba.

## Por SSH desde el PC, sin pendrive

Si solo cambian configs, macros o la pantalla (no el firmware de la placa ni el `.tft`), puedes copiar la carpeta
`USB` directamente. En PowerShell, en la carpeta donde descomprimiste el repositorio:

```powershell
scp -r .\USB mks@tortilleryplus.local:/tmp/tp
ssh mks@tortilleryplus.local
```

Y ya dentro de la impresora:

```bash
sudo bash /tmp/tp/tortillery_plus/install.sh PRO     # o PLUS
sudo reboot
```

## Desde la Tortillery original

No hace falta grabar la eMMC. Copia la carpeta `USB` a un pendrive, arranca con él puesto y, por SSH:

```bash
sudo bash ~/printer_data/gcodes/tortillery_plus/install.sh PRO     # o PLUS
sudo reboot
```

El instalador conserva la calibración del `printer.cfg` que ya tenías. Detalle completo en la
[guía de instalación](https://github.com/tecxion/tortillery-plus/blob/main/tortillery_plus/README.md#pasar-de-la-tortillery-original-a-tortillery-sin-grabar-la-emmc).

## ¿Qué versión tengo?

En la pantalla: _Ajustes › Información_. En Mainsail: _Máquina › Actualizar › `tortillery`_.

## Volver atrás

Graba en la eMMC la imagen que quieras (otra versión, la Tortillery original o el firmware de Artillery), igual que
grabaste esta. Antes, descarga tu `printer.cfg` desde Mainsail.
