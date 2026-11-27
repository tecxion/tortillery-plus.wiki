# Seguridad y copias

## La impresora

- **Calentadores**: se apagan solos en pausas largas, y Klipper se para si un termistor se suelta ("ADC out of
  range").
- **Cancelar mientras calienta** apaga los calentadores sin error de extrusión en frío.
- **Watchdog**: si la pantalla se cuelga, se reinicia sola; si el sistema entero se cuelga, la placa se reinicia.
- **Sin filamento**: no empieza a imprimir ni reanuda sin filamento.

## Copias de la config

Cada vez que cambia `printer.cfg` (por ejemplo tras `SAVE_CONFIG`), se guarda una copia de `config/` en
`~/printer_data/backup/` y, si hay un pendrive puesto, en `USB/tortillery_backup/`. Se quedan las 5 últimas de cada
sitio. A mano: _Utilidades › Copia en el USB_ o la macro `COPIA_SEGURIDAD_USB`.

> [!WARNING]
> Las copias llevan `tortillery_ai.cfg` y `telegram.cfg`, con tu clave de la IA y tu token. No las compartas tal cual.

## Actualizaciones firmadas

- Desde Mainsail solo se instalan versiones **con la firma de Tortillery+**. Una versión sin firma válida no se
  instala y queda apuntado en `/var/log/tortillery-update.log`.
- El pendrive de actualización lleva `SHA256SUMS` y su firma (`SHA256SUMS.sig`): si un archivo se ha cambiado o la copia
  está corrupta, no graba la placa ni la pantalla.
- Nunca actualiza imprimiendo ni en pausa.

## Identidad propia

Cada impresora genera en su primer arranque sus propias claves SSH y su machine-id. Antes, todas las impresoras con la
misma imagen compartían claves SSH y podían recibir la misma IP.

## Tu parte

- Cambia la contraseña de `mks` con `passwd` nada más entrar por SSH.
- `root` no entra por SSH con contraseña: usa `mks` y `sudo`.
- No abras Mainsail a internet: para entrar desde fuera, [Tailscale u OctoEverywhere](Extras).
- Antes de pegar un log o un archivo de config, borra tus claves (token de Telegram y API keys).
