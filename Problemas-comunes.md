# Problemas comunes

Antes de nada: muchos cuelgues de la pantalla se arreglan apagando y encendiendo. Si se repite, apunta qué hiciste y
mira el log **antes de apagar**, porque los logs del sistema se pierden al apagar ([Macros y comandos](Macros-y-comandos#por-ssh)).

## La pantalla

| Lo que ves                                          | Qué hacer                                                                                       |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Se queda en el logo o no responde                   | Espera al primer arranque (varios minutos). Si sigue igual, por SSH: `sudo systemctl restart KlipperLCD`. |
| No muestra datos y los botones no hacen nada        | Desde la 1.1.5 se reinicia sola en unos minutos. Si no, `tail -80 /tmp/KlipperLCD.log` antes de apagar. |
| "falta printer.cfg (elige modelo)"                  | Imagen recién grabada: elige el modelo. Desde la 1.1.5 la impresora se reinicia sola al elegirlo. |
| Error de Klipper en la pantalla                     | La pantalla dice el motivo en español; pulsa _Reiniciar firmware_. El detalle, en Mainsail › _Máquina_ › `klippy.log`. |

## Red

| Lo que ves                                          | Qué hacer                                                                                       |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `tortilleryplus.local` no funciona                  | Usa la IP (_Ajustes_ en la pantalla). El nombre lo pone la 1.1.5; algunos Android y redes de empresa no lo resuelven. |
| SSH: "REMOTE HOST IDENTIFICATION HAS CHANGED"       | Grabaste la imagen otra vez y la impresora tiene claves nuevas: `ssh-keygen -R <IP>`.           |
| WiFi: contraseña mal escrita                        | Vuelve a conectar desde _Ajustes › WiFi_. Las demás redes guardadas no se borran.               |

## Impresión

| Lo que ves                                          | Qué hacer                                                                                       |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| No empieza: "Sin filamento"                         | Carga filamento o apaga el sensor: `SET_FILAMENT_SENSOR SENSOR=fila ENABLE=0`.                  |
| El extrusor patina y no carga                       | Tapón en el hotend: [Filamento](Filamento#si-el-extrusor-patina-y-no-carga).                    |
| Tras un corte, la pieza sale desplazada en X/Y      | `PRUEBA_HOMING` y, si varía 0,30 mm o menos, `FIJAR_HOMING` ([Nivelación y calibración](Nivelación-y-calibración#homing-exacto-de-xy)). |
| El homing golpea el tope o se para antes            | Sensibilidad del homing: [guía](https://github.com/tecxion/tortillery-plus/blob/main/tortillery_plus/README.md#homing-exacto-de-xy-recomendado-para-la-recuperación-tras-corte-de-luz). |
| Primera capa irregular                              | Tornillos de la cama, Z-offset y malla, en ese orden ([Nivelación y calibración](Nivelación-y-calibración)). |
| No aparece el pendrive                              | Formatéalo en FAT32 (o ext4). Sale en Mainsail y en la pantalla, en la carpeta `USB`.           |

## Actualizaciones, Telegram e IA

| Lo que ves                                          | Qué hacer                                                                                       |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| La actualización desde Mainsail no se instala       | Solo se instalan versiones firmadas y nunca imprimiendo: `journalctl -u tortillery-update`.     |
| Mainsail muestra `tortillery` como **INVALID**      | Pasa con la 1.0.1. Por SSH: `sudo bash ~/tortillery/tortillery_plus/install.sh PRO` (o `PLUS`). |
| Telegram: `409 Conflict`                            | Otro programa usa el mismo bot. Usa un bot por impresora.                                       |
| Telegram: no llega "avisos activados"               | Mándale un mensaje al bot, espera un minuto y revisa que el token esté entero.                  |
| La IA no detecta fallos o pausa sin motivo          | [IA y cámara](IA-y-cámara#probarla).                                                            |

## Pedir ayuda

Abre una [incidencia](https://github.com/tecxion/tortillery-plus/issues) o pregunta en
[Discord](https://discord.gg/QAbVYzxPKk) con:

- El modelo (X4 Pro o X4 Plus) y la versión de Tortillery+.
- Qué hiciste, qué esperabas y qué pasó. Una foto de la pantalla ayuda mucho.
- Los logs: `klippy.log` y `moonraker.log` (Mainsail › _Máquina_) y, si es la pantalla, `/tmp/KlipperLCD.log`.
