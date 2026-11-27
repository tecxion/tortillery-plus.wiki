# Filamento

## Cargar y sacar

_Ajustes › Filamento_ (o _Utilidades › Cambiar filamento_). Eliges el material (PLA, ABS, PETG o TPU), la impresora
calienta a su temperatura y empuja o saca el filamento.

## Si se acaba el filamento imprimiendo

1. El sensor lo detecta, la impresora **pausa** y sube 20 mm.
2. En la pantalla sale _Sin filamento_ y por Telegram llega un aviso con foto.
3. **Aceptar** aparta el cabezal a la izquierda (la cama no se mueve, así que no se pierde la posición) y abre _Cargar
   filamento_: _Sacar_ y _Meter_ de 10, 50 o 100 mm y _Reanudar impresión_.
4. Mete el filamento nuevo, empuja hasta que salga limpio por la boquilla y pulsa _Reanudar_.

- **Las temperaturas no bajan solas** en esa pausa, para que la pieza no se despegue. Si vas a tardar, pulsa
  _Enfriar_ en Telegram (o `/enfriar`): apaga solo la boquilla, la cama sigue caliente y al reanudar vuelve a calentar.
- **No reanuda si el sensor sigue sin filamento**: seguiría imprimiendo al aire.
- **No empieza a imprimir sin filamento**: con el sensor activo, `PRINT_START` se para con un aviso.

## Cambio de color (M600)

Pon `M600` en el laminador en la capa donde quieras cambiar. La impresora pausa, avisa y abre la misma página _Cargar
filamento_, a la temperatura de la impresión.

## Si el extrusor patina y no carga

Si el extrusor agarra el filamento pero no lo empuja y patina, casi siempre es un **tapón en el hotend**, sobre todo con
PETG: al retraer mucho en caliente, el plástico blando sube a la zona fría y se endurece.

1. Calienta a la temperatura del material, abre la palanca del extrusor y saca el filamento.
2. Si la punta tiene una bola o está ensanchada, ese era el tapón: córtala en diagonal.
3. Empuja a mano con la boquilla caliente hasta que salga.
4. Si no pasa, haz una **extracción en frío**: empuja a mano caliente, deja bajar a unos 110 °C (PETG) y tira fuerte
   hacia arriba de una vez. Repite hasta que salga una punta limpia.

Para evitarlo: tras quedarte sin filamento, no hagas retracciones grandes; mete el nuevo y pulsa _Meter_.

## Apagar el sensor

Para una impresión concreta, en la consola de Mainsail:

```text
SET_FILAMENT_SENSOR SENSOR=fila ENABLE=0
```
