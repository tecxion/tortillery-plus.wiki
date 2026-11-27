# Extras

La imagen no trae ninguno instalado. Se instalan uno a uno por SSH, y volver a ejecutarlos solo los actualiza.

```bash
sudo bash ~/tortillery/tortillery_plus/extras.sh tailscale   # Mainsail y SSH desde fuera de casa
bash ~/tortillery/tortillery_plus/extras.sh octoeverywhere    # acceso remoto, avisos y cámara desde la app
sudo bash ~/tortillery/tortillery_plus/extras.sh timelapse   # vídeo de cada impresión (necesita cámara)
bash ~/tortillery/tortillery_plus/extras.sh shaketune         # gráficas de correas y vibraciones
bash ~/tortillery/tortillery_plus/extras.sh mobileraker       # avisos push en el móvil
```

Si `~/tortillery` no existe (la impresora no tenía internet al instalar), usa la ruta del pendrive:
`~/printer_data/gcodes/USB/tortillery_plus/extras.sh`.

| Extra              | Notas                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------- |
| **Tailscale**      | Abre el enlace que imprime para iniciar sesión. Añade `100.64.0.0/10` a `trusted_clients` de Moonraker para que Mainsail conecte por Tailscale. |
| **OctoEverywhere** | Su instalador enseña el enlace para vincular la impresora. Su Gadget detecta fallos gratis.              |
| **Timelapse**      | En el laminador, G-code "antes del cambio de capa": `TIMELAPSE_TAKE_FRAME`. Los vídeos salen en Mainsail › Timelapse y, con Telegram, te llegan al bot (hasta 50 MB). |
| **Shake&Tune**     | En Mainsail: `COMPARE_BELTS_RESPONSES` y `AXES_SHAPER_CALIBRATION`.                                     |
| **Mobileraker**    | Instala la app, añade la impresora con `http://<IP>` y activa las notificaciones.                       |

Sus macros van en `config/extras/`, que `printer.cfg` incluye: reinstalar Tortillery+ no las quita.

> [!CAUTION]
> No abras Mainsail directamente a internet (abriendo puertos en el router). Para entrar desde fuera, usa Tailscale u
> OctoEverywhere.
