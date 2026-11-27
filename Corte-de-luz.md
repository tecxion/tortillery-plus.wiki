# Corte de luz

Mientras imprime, la impresora guarda cada 5 s el archivo, el punto exacto del G-code y el estado (posición,
temperaturas, ventilador, velocidad y flujo). También en pausa guarda la altura real del cabezal.

## Al volver la luz

1. La pantalla pregunta si quieres continuar la impresión, con el nombre del archivo. Por Telegram llega el aviso con
   la hora del corte, por dónde iba (Z y % del archivo) y los botones _Continuar_ y _Descartar_.
2. **Antes de continuar, comprueba que la pieza sigue pegada a la cama.**
3. **Continuar** calienta, sube Z 5 mm, hace home de X e Y (Z no: la sonda chocaría con la pieza), purga, vuelve al
   punto guardado y sigue.
4. **Descartar** olvida la impresión cortada.

Lo que elijas en Telegram quita la pregunta de la pantalla, y al revés.

No reanuda si no hay filamento, si el archivo ya no está (el G-code tiene que seguir en el USB y el USB montado) o si
no hay margen para subir Z sobre la pieza.

## Limitaciones

- **Z no se vuelve a medir**: se da por hecho que el pórtico no se movió con la máquina apagada. Si lo moviste a mano,
  no reanudes.
- Puede quedar un pequeño hueco o una gota en el punto de reanudación.
- Usa la malla guardada `default`, no una medida al empezar esa impresión.
- Los objetos excluidos antes del corte vuelven a imprimirse.
- Si al reanudar la pieza sale desplazada en X/Y, ajusta el homing: `PRUEBA_HOMING` y `FIJAR_HOMING`
  ([Nivelación y calibración](Nivelación-y-calibración#homing-exacto-de-xy)).

## Comandos

| Comando              | Qué hace                                        |
| -------------------- | ----------------------------------------------- |
| `RESUME_INTERRUPTED` | Continúa la impresión cortada.                  |
| `PLR_CLEAR`          | Borra los datos de la impresión cortada.        |

Más detalle en [`plr/README.md`](https://github.com/tecxion/tortillery-plus/blob/main/plr/README.md).
