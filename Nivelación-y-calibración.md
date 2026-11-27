# Nivelación y calibración

Orden recomendado tras instalar: **tornillos de la cama → Z-offset → malla → PID → input shaper → pressure advance**.
Lo demás (extrusor, torsión, escuadra, homing exacto) solo si lo necesitas.

## La sonda

La X4 mide con una sonda inductiva que va 17 mm a un lado de la boquilla. Desde la 1.1.5 baja a 3 mm/s, toca 3 veces
en cada punto y se queda con la mediana. Según las medidas de
[grumat](https://github.com/grumat/artillery-x4-pro_config/wiki/The-Inductive-Z%E2%80%90Probe), así varía menos de la
mitad que con los valores de fábrica. Si actualizas desde una versión anterior, vuelve a comprobar el Z-offset.

## Tornillos de la cama

_Nivelación › Tornillos de la cama_:

- **Medir (sonda)**: mide las esquinas y te dice cuánto girar cada rueda (CW horario, CCW antihorario).
- **Manual (papel)**: lleva la boquilla a cada esquina para ajustarla con un papel.

## Z-offset

_Nivelación › Z-Offset (sonda)_. Baja la boquilla con un papel debajo hasta que roce y guarda. Durante la impresión
también se ajusta en _Ajustes de impresión_.

## Malla automática

_Nivelación › Malla automática_ (o _Utilidades › Mallas de la cama › Medir_). Elige los puntos por lado:

| Puntos | Uso                                      |
| ------ | ---------------------------------------- |
| 5x5    | Rápida.                                  |
| 6x6    | La de siempre.                           |
| 7x7    | Más precisa.                             |
| 9x9    | La más precisa, pero son 81 puntos.      |

La pantalla se queda esperando hasta que termina y después avisa con el **desnivel** (diferencia entre el punto más
alto y el más bajo). Se guarda como `default` y Klipper se reinicia.

Además, si tu laminador llama a `PRINT_START` con temperaturas ([Laminador](Laminador)), cada impresión hace una
**malla adaptativa** solo bajo las piezas.

## PID

_Nivelación › Calibrar PID_, del hotend y de la cama, a la temperatura a la que imprimes. Se guarda solo
(`SAVE_CONFIG`).

## Calibración guiada

_Nivelación › Calibración_:

- **Input shaper y aceleración**: mide X e Y con el acelerómetro del cabezal, de 5 a 135 Hz, y enseña el tipo, la
  frecuencia y la aceleración máxima recomendada. _Guardar_ conserva las dos. Si vienes de una versión anterior a la
  1.1, **repítelo**: antes cortaba en 70 Hz y la resonancia de X de la X4 está en unos 100 Hz.
- **Pressure advance**: eliges el material e imprime 21 líneas. Elige la de grosor más uniforme (la 1 es la de
  delante; hay marcas en la 1, 6, 11, 16 y 21) y guarda. Se guarda **para ese material**: haz el patrón una vez con
  cada uno que uses.
- **Extrusor (100 mm)**: marca el filamento a 120 mm de la entrada, deja que empuje 100 mm, mide lo que queda hasta
  la marca y guarda. Corrige `rotation_distance`.
- **Torsión del eje X**: 3 puntos a lo largo de X con un papel. En cada uno baja con Z- (0,05 mm por pulsación) hasta
  que el papel roce y pulsa _Aceptar punto_. Cada pulsación sube y vuelve a bajar un momento: es normal, Klipper lo
  hace para compensar la holgura.

El pressure advance, la aceleración y `rotation_distance` se guardan en `config/tortillery_vars.cfg` y se aplican en
cada arranque.

## Escuadra de X/Y

Si X e Y no forman 90°, los cuadrados salen romboides.

1. Imprime `Tortillery/escuadra_PLA.gcode` (está en la lista de archivos; unos 10 min): un marco de 100 mm con un
   cuadradito macizo en la esquina **A**.
2. Mide por fuera con un calibre: **AC** (diagonal desde A), **BD** (la otra diagonal) y **AD** (lado delantero).
3. En la consola de Mainsail, con tus medidas: `CALIBRAR_ESCUADRA AC=141.2 BD=141.6 AD=100.1`.

Para quitarla: `QUITAR_ESCUADRA`. Si las diagonales se diferencian más de 4 mm, ajusta antes la mecánica.

## Homing exacto de X/Y

La X4 no tiene finales de carrera en X e Y: el driver del motor nota cuándo choca con el tope. Para comprobarlo, en la
consola de Mainsail y sin imprimir:

```text
PRUEBA_HOMING
```

| Resultado               | Qué hacer                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------- |
| 0,30 mm o menos         | Bien. Si quieres que reanude exacto tras un corte de luz: `FIJAR_HOMING`.          |
| Entre 0,30 y 2 mm       | Holgura: tensa la correa, aprieta el prisionero de la polea y repite.              |
| Más de 2 mm, o golpea   | Sensibilidad mal ajustada.                                                         |

Cómo ajustar la sensibilidad, paso a paso, en la
[guía de instalación](https://github.com/tecxion/tortillery-plus/blob/main/tortillery_plus/README.md#homing-exacto-de-xy-recomendado-para-la-recuperación-tras-corte-de-luz).

## Correas

Una referencia útil, de [grumat](https://github.com/grumat/artillery-x4-pro_config/wiki/Belt-Tension-Calibration):
con una app de afinador de correas en el móvil, unos **120 Hz en un tramo libre de 150 mm**. Flojas dan saltos de
capa y esquinas redondeadas; demasiado tensas, marcas verticales y desgaste.
