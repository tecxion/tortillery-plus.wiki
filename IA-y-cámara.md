# IA y cámara

## Cámara

Cualquier webcam USB UVC (las normales de PC; USB-C con adaptador si hace falta) funciona sin configurar nada: al
arrancar o al enchufarla aparece en Mainsail como **camara**. No valen las cámaras que solo dan H.264 o necesitan su
propia app.

Comprobar: `ls /dev/v4l/by-id/` y `~/printer_data/logs/crowsnest.log`.

## Vigilancia con IA

Mientras imprimes, la IA mira una foto de la cámara cada cierto tiempo. Si ve un fallo (espagueti, pieza despegada,
atasco, bola de plástico en la boquilla o capa desplazada), **pausa la impresión**, te avisa por Telegram con la foto y
lo apunta en _Utilidades › Historial de errores_.

- Compara cada foto con otra de hace unos minutos: nota una pieza que se mueve o un espagueti que crece.
- Antes de pausar puede pedir confirmación a un segundo modelo (`modelo_confirmar`).
- **En vivo en Mainsail**: la cámara **ia** enseña la última foto revisada, con la pieza en verde, el fallo en rojo y el
  veredicto.
- Si la foto sale oscura, enciende la luz del cabezal para hacerla. De noche ningún modelo acierta: pon luz sobre la
  cama.

### Proveedores

Anthropic, OpenAI, Google, NVIDIA, **Ollama** (en tu PC, gratis) o cualquiera compatible con OpenAI. Cada foto es una
consulta de pago a tu proveedor, salvo con Ollama. Para ahorrar, no envía fotos repetidas y solo mira mientras
imprimes. Para que las cajas salgan bien ajustadas, el que mejor marca dónde están las cosas es Gemini
(`proveedor = google`).

### Activarla

En Mainsail › _Máquina_, abre `tortillery_ai.cfg`, elige `proveedor`, pon `api_key`, `modelo` (y `url` si hace falta) y
guarda. Qué hace cada opción: [Personalizar la impresora › IA](https://github.com/tecxion/tortillery-plus/blob/main/printer/README.md#-vigilancia-con-ia-tortillery_aicfg)
y el [ejemplo comentado](https://github.com/tecxion/tortillery-plus/blob/main/ejemplos/tortillery_ai.cfg).

### Marca tu cámara (recomendado)

Abre `http://tortilleryplus.local/ia` con la cama vacía. La impresora se pone en 4 posiciones; en cada foto tocas la
punta de la boquilla y las esquinas de la cama. Desde ahí la IA sabe cómo se mueven la cama y el cabezal en la foto y
mira solo la pieza, ampliada. Vale con la cámara en el marco, en la cama o en el cabezal. Si mueves la cámara, vuelve a
marcarla.

### Probarla

Por SSH, con la cámara mirando a la cama (o con una foto):

```bash
python3 /usr/local/bin/tortillery-ai.py --test [foto.jpg]
```

Deja en `config/ia_prueba.jpg` lo que ha visto, marcado. El log: `journalctl -u tortillery-ai -f`.

| Lo que pasa              | Qué hacer                                                                               |
| ------------------------ | --------------------------------------------------------------------------------------- |
| No detecta fallos        | Mira `ia_prueba.jpg`: si la cama no se ve, mueve la cámara o márcala.                   |
| Pausa sin motivo         | Sube `umbral:` o `confirmaciones:`, o pon un `modelo_confirmar:`.                       |
