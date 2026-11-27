# Laminador

## G-code de inicio

`PRINT_START` sin parámetros funciona como el de siempre. **Con temperaturas** hace todo el inicio: calienta la cama,
hace home, mide una **malla adaptativa** solo bajo las piezas, calienta la boquilla aparcada junto a ellas (la gota
cae fuera) y hace la **línea de purga** delante de las piezas.

Sustituye el G-code de inicio de la impresora por:

- **OrcaSlicer**:

  ```text
  PRINT_START BED=[bed_temperature_initial_layer_single] EXTRUDER=[nozzle_temperature_initial_layer] MATERIAL=[filament_type]
  ```

- **Cura**:

  ```text
  PRINT_START BED={material_bed_temperature_layer_0} EXTRUDER={material_print_temperature_layer_0} MATERIAL={material_type}
  ```

| Parámetro   | Qué hace                                                                                |
| ----------- | --------------------------------------------------------------------------------------- |
| `MATERIAL=` | Aplica el pressure advance guardado para ese material (PLA, PETG, ABS/ASA o TPU).       |
| `PURGE=0`   | Sin línea de purga.                                                                     |

La malla adaptativa necesita **etiquetas de objetos** en el G-code. OrcaSlicer las pone por defecto ("Label
objects"). Con Cura, Moonraker las añade solo si el archivo se **sube** por Mainsail o desde el laminador (no a los
copiados a mano al USB). Sin etiquetas, mide la cama entera.

Con las etiquetas, además, puedes cancelar una pieza en Mainsail y seguir con las demás (`EXCLUDE_OBJECT`).

## Otros G-codes útiles

| Dónde en el laminador      | Qué poner              | Para qué                                     |
| -------------------------- | ---------------------- | -------------------------------------------- |
| Cambio de color en una capa | `M600`                | Pausa para cambiar el filamento.             |
| Antes del cambio de capa   | `TIMELAPSE_TAKE_FRAME` | Timelapse (si instalaste el extra).          |

## Tiempo de impresión

Moonraker pasa cada G-code que subes por **Klipper Estimator**, que calcula el tiempo con las velocidades y
aceleraciones reales de tu impresora. El tiempo restante de Mainsail y de la pantalla sale mucho más ajustado (solo en
los archivos subidos por Mainsail o el laminador).

Ejemplo de perfil comentado:
[`ejemplos/laminador.txt`](https://github.com/tecxion/tortillery-plus/blob/main/ejemplos/laminador.txt).
