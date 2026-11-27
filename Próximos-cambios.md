# Próximos cambios

Ideas en las que se trabajará. No hay fecha: Tortillery+ 1.1.5 sigue en **beta**.

## BLTouch (u otra sonda) en lugar de la sonda de serie

Hoy no se puede hacer desde `ajustes/`: un archivo incluido cambia opciones, pero no borra secciones, y `[probe]` (la
sonda de serie, en PA8) y `[bltouch]` no pueden estar a la vez. El plan:

- Pones tu `[bltouch]`, con los pines de tu cableado, en `ajustes/bltouch.cfg`.
- Al generar `printer.cfg`, Tortillery+ ve ese archivo y quita el `[probe]` de serie, así que sobrevive a las
  actualizaciones.
- El homing lee el Z-offset de `bltouch` si existe, y si no, de `probe`.
- Un ejemplo comentado y su explicación en la guía de personalizar.

Pines libres de la placa, según el
[mapa de pines de grumat](https://github.com/grumat/artillery-x4-pro_config/wiki/Mainboard-MCU-Pinout): PA2, PB3 y PB4.

## ¿Tienes una idea?

Ábrela como [incidencia](https://github.com/tecxion/tortillery-plus/issues) o coméntala en
[Discord](https://discord.gg/QAbVYzxPKk).

Lo que ya ha cambiado, versión a versión:
[CAMBIOS.md](https://github.com/tecxion/tortillery-plus/blob/main/tortillery_plus/CAMBIOS.md).
