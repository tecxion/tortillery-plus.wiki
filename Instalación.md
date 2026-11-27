# Instalación

## Qué necesitas

- Una **Artillery Sidewinder X4 Pro o X4 Plus**.
- Un **lector de eMMC**: el adaptador USB para el módulo eMMC de la placa. Sin él, mira
  [Instalar sin adaptador](Instalar-sin-adaptador) (avanzado y con riesgos).
- [balenaEtcher](https://etcher.balena.io/) en tu PC.
- Opcional: un **pendrive FAT32** para actualizar más adelante, una **webcam USB** (cualquiera UVC) para fotos,
  timelapse y la IA, y un **bot de Telegram**.

## 1. Descarga

La imagen pesa demasiado para GitHub y está en
**[Terabox](https://1024terabox.com/s/1VxnkAWIMICElKzex2T21og)**. Descarga la carpeta `Tortillery+_1.1.5`:

| Archivo                                 | Para qué                                                                    |
| --------------------------------------- | --------------------------------------------------------------------------- |
| `IMAGEN_EMMC/Tortillery+_1.1.5.img`     | El sistema completo: Armbian, Klipper, Moonraker, Mainsail y la pantalla.   |
| `IMAGEN_EMMC/Tortillery+_1.1.5.img.sha256` | La huella para comprobar que la descarga está bien.                     |
| `USB/`                                  | Para actualizar por USB más adelante (no hace falta para instalar).         |
| `LEEME.txt`                             | Este resumen.                                                               |

Comprueba la huella en PowerShell; tiene que coincidir con la del `.sha256`:

```powershell
Get-FileHash -Algorithm SHA256 "C:\ruta\Tortillery+_1.1.5.img"
```

## 2. Graba la imagen

1. Apaga la impresora, quita el cable de corriente y saca la eMMC de la placa.
2. Ponla en el lector y conéctalo al PC.
3. En balenaEtcher elige la imagen, el lector como destino y pulsa _Flash_. Deja que verifique la escritura.
4. Si Windows pide formatear el disco, **cancela**.
5. Vuelve a poner la eMMC en la placa.

> [!IMPORTANT]
> Grabar la imagen **borra todo** lo que hubiera en la eMMC, también tu calibración. Si ya usabas Klipper, descarga
> antes `printer.cfg` desde Mainsail. Si ya tienes Tortillery o Tortillery+, no hace falta grabar: mira
> [Actualizar](Actualizar).

## 3. Primer arranque

1. **Enciende la impresora.** El primer arranque tarda unos minutos y lo hace todo solo: graba la placa y la pantalla
   y crea la identidad propia de la impresora (claves SSH, machine-id y `MCU_ID.cfg`). No la apagues.
2. **Elige el idioma y tu modelo** (X4 Pro o X4 Plus) en la pantalla. Mira la etiqueta de atrás: elegir mal puede
   chocar los ejes. La impresora se reinicia sola una vez.
3. **Bienvenida**: conecta el WiFi y nivela la cama. Las dos cosas se pueden hacer luego desde _Ajustes_. Pulsa
   _Terminar_.

Si algo falla en el primer arranque, se repite solo en el siguiente encendido hasta que la placa y la pantalla constan
grabadas. El detalle queda en `/var/log/tortillery-firstboot.log`.

## 4. Entra en Mainsail

En el navegador, cualquiera de las dos:

- **`http://tortilleryplus.local`**: el nombre de la impresora en tu red.
- **`http://<IP de la impresora>`**: la IP sale en la bienvenida y en _Ajustes_. Úsala si el nombre no funciona
  (algunos Android antiguos y algunas redes de empresa no lo resuelven).

## 5. Antes de la primera impresión

1. Ajusta el **Z-offset** y haz una **malla** ([Nivelación y calibración](Nivelación-y-calibración)).
2. Pon el **G-code de inicio** en tu laminador ([Laminador](Laminador)).
3. Opcional: [Telegram](Telegram), [IA y cámara](IA-y-cámara) y el **input shaper**.

## SSH (opcional)

No hace falta para usar la impresora. Usuario `mks`, contraseña `makerbase`:

```powershell
ssh mks@tortilleryplus.local
```

Cambia la contraseña nada más entrar con `passwd`. `root` no puede entrar por SSH con contraseña: usa `mks` y `sudo`.
Si grabas la imagen otra vez, la impresora tendrá claves SSH nuevas y `ssh` avisará de que han cambiado; bórralas con
`ssh-keygen -R tortilleryplus.local` (o con la IP).
