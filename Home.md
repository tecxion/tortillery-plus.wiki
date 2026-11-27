<div align="center">

<img src="https://raw.githubusercontent.com/tecxion/tortillery-plus/main/assets/logo_fblanco.png" alt="Tortillery+" width="180">

# Wiki de Tortillery+

**Klipper, Mainsail y una pantalla táctil nueva para la Artillery Sidewinder X4 Pro y X4 Plus**

[Repositorio](https://github.com/tecxion/tortillery-plus) · [Descarga](https://1024terabox.com/s/1VxnkAWIMICElKzex2T21og) · [Novedades](https://github.com/tecxion/tortillery-plus/blob/main/tortillery_plus/CAMBIOS.md) · [🇬🇧 English](English)

</div>

---

Tortillery+ es una imagen para la eMMC de la placa de la X4 que trae Klipper, Moonraker y Mainsail ya instalados y una
pantalla táctil nueva. Grabas la imagen, enciendes la impresora y la pantalla te guía: modelo, idioma, WiFi y
nivelación. Sin SSH, sin editar archivos y conservando tu calibración en cada actualización.

**Versión actual: 1.1.5 (beta).** Klipper 0.14.0, Moonraker 0.11.0 y Mainsail 2.19.0.

## Empezar

| Si quieres...                                   | Lee                                                      |
| ----------------------------------------------- | -------------------------------------------------------- |
| Instalar Tortillery+ por primera vez            | [Instalación](Instalación)                               |
| Instalar sin lector de eMMC                     | [Instalar sin adaptador](Instalar-sin-adaptador)         |
| Pasar a una versión nueva                       | [Actualizar](Actualizar)                                 |
| Saber qué hace cada menú de la pantalla         | [La pantalla](La-pantalla)                               |
| Dejar la primera capa perfecta                  | [Nivelación y calibración](Nivelación-y-calibración)     |
| Cargar, cambiar o quedarte sin filamento        | [Filamento](Filamento)                                   |
| Reanudar tras un corte de luz                   | [Corte de luz](Corte-de-luz)                             |
| Recibir avisos en el móvil                      | [Telegram](Telegram)                                     |
| Que una IA vigile tus impresiones               | [IA y cámara](IA-y-cámara)                               |
| Configurar OrcaSlicer o Cura                    | [Laminador](Laminador)                                   |
| Cambiar ajustes sin perderlos al actualizar     | [Personalizar](Personalizar)                             |
| Conocer las macros y los comandos               | [Macros y comandos](Macros-y-comandos)                   |
| Acceso remoto, timelapse y otros extras         | [Extras](Extras)                                         |
| Arreglar algo que no funciona                   | [Problemas comunes](Problemas-comunes)                   |
| Saber qué viene después                         | [Próximos cambios](Próximos-cambios)                     |

## Qué trae

- 🖥️ **Pantalla nueva**: WiFi desde la pantalla, archivos por carpetas con USB, tiempo restante real, errores en
  español, parada de emergencia y calibración guiada.
- 🎯 **Calibración guiada**: malla de 5x5 a 9x9, input shaper con aceleración máxima, pressure advance por material,
  extrusor, torsión del eje X y escuadra X/Y.
- ⚡ **Corte de luz**: guarda el estado cada 5 s y al volver la luz ofrece reanudar.
- 🧵 **Sin filamento**: avisa, aparta el cabezal y te guía para cargar el nuevo sin bajar las temperaturas.
- 📷 **Cámara automática**: cualquier webcam USB aparece en Mainsail sin configurar nada.
- 🤖 **Vigilancia con IA**: detecta espagueti, piezas despegadas, atascos, bolas en la boquilla y capas desplazadas.
- 💬 **Telegram**: avisos con foto y botones, y órdenes como `/foto` o `/reanudar`.
- 🔄 **Actualizaciones**: desde Mainsail (solo versiones firmadas) o por USB sin internet.
- 🛡️ **Más segura**: apaga los calentadores en pausas largas, detecta un termistor suelto, se vigila sola (watchdog)
  y hace copias automáticas de la config.

## Ayuda

- ¿Algo no funciona? Mira [Problemas comunes](Problemas-comunes) o abre una
  [incidencia](https://github.com/tecxion/tortillery-plus/issues) con tu modelo, tu versión y los logs.
- También en [Discord](https://discord.gg/QAbVYzxPKk).

> [!WARNING]
> Antes de pegar un log o un archivo de config en cualquier sitio, borra tus claves: el token de Telegram y las API
> keys de la IA.
