# Macros y comandos

## Macros de Tortillery+ (consola de Mainsail)

| Macro                    | Qué hace                                                                                       |
| ------------------------ | ---------------------------------------------------------------------------------------------- |
| `PRINT_START`            | Inicio de impresión. Con `BED=`, `EXTRUDER=` y `MATERIAL=` hace todo ([Laminador](Laminador)). |
| `PRINT_END`              | Fin de impresión: aparta el cabezal y apaga.                                                   |
| `M600`                   | Cambio de filamento ([Filamento](Filamento)).                                                  |
| `PRUEBA_HOMING`          | Mide cuánto varía el homing de X/Y. Sin imprimir.                                              |
| `FIJAR_HOMING`           | Tras `PRUEBA_HOMING`: guarda la fase de los motores para que el homing caiga siempre igual.    |
| `CALIBRAR_ESCUADRA`      | `AC= BD= AD=` (mm) tras imprimir la escuadra. Guarda y reinicia.                               |
| `QUITAR_ESCUADRA`        | Quita la corrección de escuadra.                                                               |
| `GUARDAR_PA`             | Guarda a mano el pressure advance de un material: `GUARDAR_PA MATERIAL=PETG VALOR=0.045`.      |
| `LUZ_LED`                | Luz del cabezal: `MODO=0` automática, `MODO=1 R= G= B=` (0 a 1) color, `MODO=2` hotend, `MODO=3` cama. |
| `SMART_PARK`             | Aparca la boquilla junto a las piezas mientras calienta.                                       |
| `LINE_PURGE`             | Línea de purga delante de las piezas.                                                          |
| `RESUME_INTERRUPTED`     | Continúa una impresión cortada por la luz ([Corte de luz](Corte-de-luz)).                      |
| `PLR_CLEAR`              | Olvida la impresión cortada.                                                                   |
| `COPIA_SEGURIDAD_USB`    | Guarda la config, con la calibración, en el pendrive.                                          |
| `MANTENIMIENTO_ESTADO`   | Horas desde el último mantenimiento.                                                           |
| `MANTENIMIENTO_HECHO`    | Marca el mantenimiento como hecho (husillos engrasados, correas revisadas).                    |
| `M300`                   | Pitido con tono (`S`), duración (`P`) y repeticiones (`B`).                                    |
| `GANTRY_LIGHT_ON` / `_OFF` | Luz del puente.                                                                              |

Comandos de Klipper que vienen bien:

| Comando                                     | Qué hace                                         |
| ------------------------------------------- | ------------------------------------------------ |
| `SET_FILAMENT_SENSOR SENSOR=fila ENABLE=0`  | Apaga el sensor de filamento (`ENABLE=1` lo enciende). |
| `FIRMWARE_RESTART`                          | Reinicia Klipper y la placa.                     |
| `SAVE_CONFIG`                               | Guarda la calibración y reinicia.                |

## Por SSH

| Para qué                                    | Comando                                                            |
| ------------------------------------------- | ------------------------------------------------------------------ |
| Ver la IP                                   | `hostname -I`                                                      |
| Estado de Klipper, Moonraker y la pantalla  | `systemctl status klipper moonraker KlipperLCD`                    |
| Reiniciar la pantalla                       | `sudo systemctl restart KlipperLCD`                                |
| Log de Klipper en directo                   | `tail -f ~/printer_data/logs/klippy.log`                           |
| Log de la pantalla                          | `tail -80 /tmp/KlipperLCD.log`                                     |
| Log de la IA y Telegram                     | `journalctl -u tortillery-ai -f`                                   |
| Log de las actualizaciones                  | `journalctl -u tortillery-update -n 50`                            |
| Log del primer arranque                     | `cat /var/log/tortillery-firstboot.log`                            |
| Reparar o reinstalar Tortillery+            | `sudo bash ~/tortillery/tortillery_plus/install.sh PRO` (o `PLUS`) |
| Redes WiFi / configurar la red              | `nmcli device wifi list` · `sudo nmtui`                            |
| Espacio libre                               | `df -h /`                                                          |
| Reiniciar / apagar                          | `sudo reboot` · `sudo poweroff`                                    |

> [!NOTE]
> Los logs del sistema van en memoria para gastar menos la eMMC: se pierden al apagar. Si algo falla, mira los logs
> **antes** de apagar la impresora.
