# La pantalla

<div align="center">
<img src="https://raw.githubusercontent.com/tecxion/tortillery-plus/main/assets/pantalla.png" alt="Pantallas de Tortillery+" width="640">
</div>

La pantalla de Tortillery+ está hecha sobre la de la Tortillery v0.5.2 y funciona con KlipperLCD. Todo está en español
o en inglés: el idioma se elige en el primer arranque y en _Ajustes › Idioma_.

## Menú principal

- **Barra de estado** arriba: WiFi, cámara, IA y Telegram, encendidos o apagados.
- **Imprimir**: archivos por carpetas, con los del pendrive en la carpeta `USB`. Muestra la miniatura y el tiempo
  estimado.
- **Durante la impresión**: progreso, capa, tiempo restante real, temperaturas, ajustes de velocidad, flujo y Z-offset,
  pausa y cancelar. Arriba a la izquierda, el botón rojo de **parada de emergencia**, con confirmación.

## Ajustes

Temperatura, WiFi, luz, filamento, soltar motores, avanzados, **Utilidades**, información (versión) y restaurar.

- **WiFi**: busca redes, conecta con la contraseña y olvida redes guardadas. Tocar la IP también lleva al WiFi.
- **Información**: versión de Tortillery+ y de Klipper.

## Nivelación

- **Malla automática**: eliges 5x5, 6x6, 7x7 o 9x9 puntos. La pantalla espera a que termine y avisa con el desnivel.
- **Tornillos de la cama**: con la sonda (te dice cuánto girar cada rueda) o a mano con papel.
- **Z-Offset (sonda)**.
- **Calibrar PID** del hotend y de la cama.
- **Calibración**: input shaper con aceleración máxima, pressure advance, extrusor (100 mm) y torsión del eje X.

Todo esto se explica en [Nivelación y calibración](Nivelación-y-calibración).

## Utilidades

| Opción                 | Qué hace                                                                          |
| ---------------------- | --------------------------------------------------------------------------------- |
| Luz LED                | 6 colores, color a medida (R, G, B) o que siga a la temperatura del hotend o la cama. Se guarda. |
| Ventilador de capa     | Enciende o ajusta el ventilador de capa.                                          |
| Mallas de la cama      | Cargar, guardar, borrar y medir mallas.                                           |
| Cambiar filamento      | Lleva a cargar o sacar filamento ([Filamento](Filamento)).                        |
| Copia en el USB        | Guarda la config (con la calibración) en el pendrive.                             |
| Mantenimiento          | Horas desde el último engrase de husillos y revisión de correas.                  |
| QR de Mainsail         | Abre Mainsail en el móvil.                                                        |
| Reiniciar firmware     | `FIRMWARE_RESTART` de Klipper.                                                    |
| Historial de errores   | Los últimos errores, con fecha.                                                   |
| Más...                 | Vigilancia con IA, QR de Telegram y contribuciones.                               |

## Cuando algo va mal

- Si Klipper se para, la pantalla dice el motivo **en español** (por ejemplo, "La boquilla no calienta" o "Sin
  comunicación con la placa") y ofrece reiniciar el firmware.
- Si Klipper no arranca, la pantalla de inicio muestra la IP y el motivo, para que puedas entrar por SSH.
- Si el programa de la pantalla se cuelga, se reinicia solo en unos minutos (watchdog). Si no, mira
  [Problemas comunes](Problemas-comunes).
