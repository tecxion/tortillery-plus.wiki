# Telegram

La impresora te escribe por Telegram y le puedes mandar órdenes desde el móvil. Solo obedece a **tu** chat.

**[Guía completa de Telegram](https://github.com/tecxion/tortillery-plus/blob/main/telegram/README.md)**: crear el bot,
el token, el ID del chat, grupos y problemas.

## En tres pasos

1. En Telegram habla con **[@BotFather](https://t.me/BotFather)**, escribe `/newbot` y copia el **token**.
2. Mándale cualquier mensaje a tu bot nuevo: así la impresora sabe cuál es tu chat.
3. En Mainsail › _Máquina_, abre `telegram.cfg`, pega el token y guarda:

   ```ini
   [telegram]
   token: 123456789:AAH-tu-token
   chat_id:
   ```

En menos de un minuto llega "✅ Tortillery+: avisos de impresión activados" y el menú **/** del bot muestra las órdenes.

> [!IMPORTANT]
> **Un bot por impresora.** Con dos impresoras en el mismo bot llegan los avisos, pero no los botones ni las órdenes
> (`409 Conflict` en el log).

## Avisos

| Cuándo                        | Qué llega                                                              |
| ----------------------------- | ---------------------------------------------------------------------- |
| Empieza una impresión         | ▶️ El nombre del archivo.                                              |
| Se pausa                      | ⏸️ Foto y botones _Reanudar_, _Cancelar_ y _Otra foto_.                |
| La IA ve un fallo             | 🤖 Foto, qué ha visto y los mismos botones.                            |
| Se queda sin filamento        | 🧵 Foto y botones _Enfriar_, _Reanudar_ y _Cancelar_.                  |
| Vuelve la luz tras un corte   | ⚡ Cuándo se fue, por dónde iba y botones _Continuar_ y _Descartar_.   |
| Se cancela                    | ⏹️ También si cancelas desde la pantalla.                              |
| Termina                       | ✅ Foto y el tiempo que ha tardado.                                    |
| Error de Klipper              | ❌ El motivo.                                                          |
| Timelapse (si lo instalaste)  | 🎬 El vídeo.                                                           |
| Cada 200 h de impresión       | 🔧 Engrasar husillos y revisar correas.                                |

## Órdenes

| Orden        | Qué hace                                                                   |
| ------------ | -------------------------------------------------------------------------- |
| `/foto`      | Foto con el estado: archivo, %, tiempo, capa y temperaturas.               |
| `/estado`    | Lo mismo sin foto.                                                         |
| `/reanudar`  | Reanuda la impresión en pausa (no si falta filamento).                     |
| `/cancelar`  | Cancela la impresión.                                                      |
| `/enfriar`   | En pausa: apaga solo la boquilla; la cama sigue caliente.                  |
| `/continuar` | Tras un corte de luz: sigue la impresión.                                  |
| `/descartar` | Tras un corte de luz: olvida la impresión cortada.                         |
| `/ayuda`     | La lista de órdenes.                                                       |

En la pantalla, _Utilidades › Más... › QR de Telegram_ abre el bot en el móvil.

> [!WARNING]
> El token queda en `telegram.cfg`: quien tenga acceso a tu Mainsail puede verlo. Si se filtra, cámbialo con
> `/revoke` en @BotFather.
