# Personalizar

**[Guía completa: Personalizar la impresora](https://github.com/tecxion/tortillery-plus/blob/main/printer/README.md)**,
con [ejemplos comentados](https://github.com/tecxion/tortillery-plus/tree/main/ejemplos).

## La regla de oro: `config/ajustes/`

`printer.cfg` y `macros.cfg` **se reescriben en cada actualización**. Si cambias algo en ellos a mano, lo pierdes.

Pon tus cambios en un archivo propio dentro de `config/ajustes/` (por ejemplo `ajustes/mis_ajustes.cfg`, desde
Mainsail › _Máquina_). Se carga al final de `printer.cfg`, así que lo que pongas ahí gana, y nunca se toca al
actualizar.

```ini
# ajustes/mis_ajustes.cfg
[printer]
max_accel: 8000

[extruder]
nozzle_diameter: 0.6
```

Después, _Reiniciar firmware_.

> [!IMPORTANT]
> Dos excepciones:
> - Lo que guarda `SAVE_CONFIG` (PID, `z_offset` de la sonda, mallas, input shaper) no va en `ajustes/`: Klipper daría
>   error. Se cambia calibrando.
> - El pressure advance, la aceleración máxima y `rotation_distance` calibrados en la pantalla están en
>   `tortillery_vars.cfg` y se aplican al arrancar, por encima de `ajustes/`.

## Qué se conserva al actualizar

| Archivo                     | Al actualizar                                        |
| --------------------------- | ---------------------------------------------------- |
| `printer.cfg`, `macros.cfg` | Se reescriben, conservando el bloque `SAVE_CONFIG`.  |
| `ajustes/*.cfg`             | Se conservan.                                        |
| `tortillery_vars.cfg`       | Se conserva.                                         |
| `tortillery_ai.cfg`         | Se conserva.                                         |
| `telegram.cfg`              | Se conserva.                                         |
| `moonraker.conf`            | Se conserva; solo se le añaden secciones que falten. |

## Cambios habituales

La guía explica, con el valor de serie de cada uno:

- Velocidad y aceleración.
- Calentadores que se apagan solos en pausas largas.
- Boquilla de otro tamaño o hotend distinto.
- Retracción del firmware (G10/G11).
- Sensibilidad del homing de X/Y.
- Precisión de la sonda.
- Ventilador de capa.
- Purga y aparcado.
- Recuperación tras corte de luz.
- Sensor de filamento.
- Moonraker, la cámara, la IA y Telegram.

Y también **lo que no conviene tocar**.
