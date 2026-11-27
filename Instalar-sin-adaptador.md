# Instalar sin adaptador de eMMC

Si no tienes lector de eMMC, hay un método para grabar la imagen **desde la propia impresora**: arrancas Linux desde un
pendrive y, desde ahí, escribes la imagen en la eMMC.

El método es de **Mustafa Yücel**
([su guía original, en turco](https://yucellmustafa.com.tr/blog/swx4-tortillery)). En el repositorio está traducido y
adaptado a Tortillery+:

- **[Guía en español](https://github.com/tecxion/tortillery-plus/blob/main/Actualizar%20sin%20adaptador/README.md)**
- **[Guide in English](https://github.com/tecxion/tortillery-plus/blob/main/Traducido/Actualizar%20sin%20adaptador/README.md)**

> [!CAUTION]
> Es un método **avanzado y con riesgo real de dejar la impresora sin arrancar**:
> - Borra la eMMC entera, y `dd` no avisa si te equivocas de disco.
> - Si se corta la luz a medias, solo se arregla con un lector de eMMC.
> - Solo vale para el **sistema de fábrica de Artillery**. Si ya tienes Tortillery o Tortillery+, no lo uses:
>   [actualiza](Actualizar) en su lugar.
> - Solo está probado en una X4 Pro, con la Tortillery original.
>
> Si puedes conseguir un lector de eMMC, usa la [instalación normal](Instalación).

## Resumen del método

1. Grabas la imagen en un pendrive de 64 GB con balenaEtcher.
2. Por la consola serie (cable USB-C y PuTTY a 1500000 baudios) añades al arranque de la impresora una opción para
   arrancar desde el pendrive.
3. Arrancas desde el pendrive, haces una copia de la eMMC y le pasas la imagen por WiFi.
4. Escribes la imagen en la eMMC con `dd` y lo compruebas con `cmp`.
5. Quitas el pendrive y arrancas: a partir de ahí es el [primer arranque normal](Instalación#3-primer-arranque).

Cada paso, con sus comandos y comprobaciones, está en la guía.
