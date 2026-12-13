<!-- markdownlint-disable-next-line MD041 -->

[![Build Firmware](https://github.com/MBMR3DWorks/ender3-v3-se-klipper-with-display/actions/workflows/build-firmware.yaml/badge.svg)](https://github.com/MBMR3DWorks/ender3-v3-se-klipper-with-display/actions/workflows/build-firmware.yaml)

[English](README.md) | **Español** | [Modificaciones](MODIFICACIONES.md)

# Ender 3 V3 SE Klipper con Pantalla Original — MBMR 3D Works

> [!NOTE]
> **Fork mantenido por [MBMR 3D Works](https://github.com/MBMR3DWorks)** del proyecto [jpcurti/ender3-v3-se-klipper-with-display](https://github.com/jpcurti/ender3-v3-se-klipper-with-display).
> Todo el mérito de la integración base de la pantalla original con Klipper es de **jpcurti**, **odwdinc**, **E4ST2W3ST**, **0xD34D** y el equipo de **Klipper** (ver [Créditos](#créditos)).

Este firmware modificado de [Klipper](https://www.klipper3d.org/) permite usar la **pantalla original de la Creality Ender 3 V3 SE** (modelo `TJC3224T132_011N_P04`) sin modificar el hardware, combinando el [serial bridge de E4ST2W3ST](https://github.com/Klipper3d/klipper/commit/6469418d73be6743a7130b50fdb5a57d311435ca) con la [interfaz de pantalla de jpcurti](https://github.com/jpcurti/E3V3SE_display_klipper) y el soporte de **PRTouch** proveniente de [0xD34D](https://github.com/0xD34D/klipper_ender3_v3_se).

![Imagen de demostración](e3v3se_docs/images/display_e3v3se_klipper.gif)

## Qué se probó (y en qué hardware)

| Dato | Valor |
|---|---|
| Impresora | Creality Ender 3 V3 SE (2023) |
| Placa | `CR4NS200320C13` (clon GD32F303 / compatible STM32F103, CH340 para USB-serie) |
| Pantalla | `TJC3224T132_011N_P04` con firmware **1.0.6** |
| Host | Notebook con Debian/Linux, Klipper + Moonraker + Mainsail (KIAUH) |
| Resultado | Pantalla, PRTouch, Mainsail, OrcaSlicer y OctoApp funcionando |

> Es lo que funcionó **en esta placa**. Otras revisiones de la V3 SE (como la `CR4NS200320C14` con STM32F401) pueden diferir en `menuconfig` y flasheo.

## Qué cambia respecto al proyecto original

Resumen de mejoras de este fork (ver el detalle técnico en [MODIFICACIONES.md](MODIFICACIONES.md)):

- **Menú de Movimiento completo en pantalla (`Control > Movimiento`):**
  - **Velocidad máxima (`Max Speed`):** ajuste en vivo de velocidad máxima XY (`SET_VELOCITY_LIMIT VELOCITY=...`), velocidad Z y velocidad E.
  - **Aceleración máxima (`Max Acceleration`):** ajuste en vivo de aceleración XY (`SET_VELOCITY_LIMIT ACCEL=...`), aceleración Z, aceleración E y `minimum_cruise_ratio`.
  - **Velocidad de esquina (`Max Corner` / SCV):** ajuste en línea de `square_corner_velocity` (`SET_VELOCITY_LIMIT SQUARE_CORNER_VELOCITY=...`).
  - **Distancia de rotación (`Steps-per-mm` / `Rotation Distance`):** ajuste en vivo del `rotation_distance` del extrusor mediante `SET_EXTRUDER_ROTATION_DISTANCE` y consulta de `rotation_distance` + `steps/mm` equivalentes para X, Y y Z.
- **Correcciones en `Tune`, `Temperatura` y ventilador de capa:**
  - En **Tune** durante la impresión ahora funcionan correctamente **Velocidad**, **Temp. boquilla (`M104`)**, **Temp. cama (`M140`)**, **Vel. ventilador (`M106`/`M107`)** y **Z-Offset**.
  - Soporte de ventilador de capa activado y autodetectado (`[fan]`), editor `HMI_FanSpeed` implementado, corrección de `Precalentar TPU`, `Enfriar` (apaga calentadores y fan) y límites `max_temp` leídos desde `printer.cfg`.
- **Mejoras de pantalla (`e3v3se_display.py`):** sin atenuado automático de brillo, el botón *Confirmar* al finalizar vuelve a la pantalla de impresión, el mensaje `M117` se muestra en el título durante la impresión, medidas fijas `220x220x250` e identidad de **MBMR 3D Works** en `Control > Info`.
- **`prtouch.py` y `serial_bridge.c`:** corrección del error interno de `PRTOUCH_PROBE_ZOFFSET` y protección defensiva para el IRQ de USART2.
- **Ejemplos listos para usar:** `printer.cfg` y `macros.cfg` en [`config/ejemplo-ender3-v3-se-mbmr/`](config/ejemplo-ender3-v3-se-mbmr/).

## Funciones soportadas

| Función | Estado | Notas |
|---|---|---|
| Imprimir archivo y vista previa | &check; | Muestra tiempo estimado, filamento y altura de capa |
| Ajustar impresión (`Tune`) | &check; | Velocidad (`M220`), boquilla, cama, fan y Z-offset |
| Pausar / reanudar / detener | &check; | Con ventana de confirmación |
| Mover ejes y Auto Home | &check; | X, Y, Z, E (protección contra extrusión en frío) |
| Ajustar Z-Offset | &check; | En `Preparar` y `Tune` |
| Desactivar motores | &check; | `M84` |
| Precalentar PLA / TPU y Enfriar | &check; | Apaga calentadores y ventilador de capa |
| Temp. boquilla / cama / fan | &check; | Comandos `M104`, `M140`, `M106`/`M107` |
| Velocidad máxima | &check; | Límites en tiempo de ejecución para XY, Z y E |
| Aceleración máxima | &check; | Límites en tiempo de ejecución para XY, Z, E y `Min Cruise` |
| Velocidad de esquina (SCV) | &check; | `SET_VELOCITY_LIMIT SQUARE_CORNER_VELOCITY` |
| Steps per-mm / Rotation Dist. | &check; | Ajuste en vivo de `rotation_distance` en E; lectura de X/Y/Z |
| Popup de calibración manual | &check; | Pasos seleccionables (`1.0`, `0.1`, `0.05`) |
| Menú de macros (`Misc`) | &check; | Configurable con `[e3v3se_display MACROn]` |

> [!NOTE]
> **Sobre `Steps per-mm` en Klipper:** Klipper no usa `steps/mm` en tiempo real como Marlin, sino `rotation_distance` en `printer.cfg`. Desde la pantalla podés modificar en vivo el `rotation_distance` del extrusor (`SET_EXTRUDER_ROTATION_DISTANCE`, ideal para calibrar flujo) y consultar el `rotation_distance` y los `steps/mm` equivalentes de X, Y y Z. Tanto los límites de movimiento como `rotation_distance` se aplican en la sesión actual; para hacerlos permanentes editá tu `printer.cfg`.

## Compilar el firmware

```sh
git clone https://github.com/MBMR3DWorks/ender3-v3-se-klipper-with-display
cd ender3-v3-se-klipper-with-display
make menuconfig
```

Configuración que **funcionó** en placa `CR4NS200320C13`:

| Opción | Valor |
|---|---|
| Enable extra low-level configuration options | **Activado** |
| Micro-controller Architecture | STMicroelectronics STM32 |
| Processor model | STM32F103 |
| Only 10KiB of RAM | Desactivado |
| Disable SWD at startup (for GigaDevice stm32f103 clones) | **Activado** (placa con chip GD) |
| Bootloader offset | **28KiB bootloader** |
| Clock Reference | 8 MHz crystal |
| Communication interface | Serial (on USART1 PA10/PA9) |
| Baud rate for serial port | `115200` |
| Enable serial bridge | **Activado** |
| &nbsp;&nbsp;USART2 | **Activado** |
| &nbsp;&nbsp;USART6 | Desactivado |
| Optimize stepper code for 'step on both edges' | **Desactivado** |
| GPIO pins to set at startup | vacío |

> [!IMPORTANT]
> **Revisión nueva de placa (`CR4NS200320C14`):**
> Podés verificar tu revisión en la pantalla en `Control > Info` (`Hardware version`). Si figura `CR4NS200320C14`, usá:
> - Processor model: `STM32F401`
> - Bootloader offset: `64KB bootloader`
> - Para flashear, colocá el `.bin` dentro de una carpeta llamada `STM32F4_UPDATE` en la SD en lugar de la raíz.

Después compilá:

```sh
make clean && make
```

El binario queda en `out/klipper.bin`.

## Flashear el firmware

La V3 SE se flashea con una tarjeta SD desde el bootloader de Creality, y es **muy sensible**:

1. **Formateá la SD en FAT32** (clusters de 4096). Una SD vieja o de solo lectura *no da error*: simplemente no guarda el archivo y el flasheo no ocurre.
2. Dejá **un solo archivo `.bin`** en la SD.
3. El nombre debe tener **al menos 3 caracteres** (por ejemplo `kv1.bin`) y ser **distinto al último que flasheaste**. Si repetís nombre, el bootloader lo ignora.
4. Apagá la impresora y **desenchufá el USB-C** antes de insertar la SD.
5. Encendé y esperá unos 30 s. Sacá la SD y revisá que el archivo ya no esté con ese nombre.
6. Verificá en `klippy.log` que la línea `Loaded MCU ...` tenga **la fecha de compilación de tu build**. Si muestra una fecha vieja, no se flasheó.

> **Tip:** usá siempre `/dev/serial/by-id/...` en `[mcu] serial:`. La ruta `by-path` cambia si movés el cable de puerto.

### Firmware de la pantalla (1.0.6)

La pantalla tiene **su propio firmware**, separado del de la placa. Si se comporta mal con el fork (textos cortados, pantallas que no responden), hay que volver a cargarle el **1.0.6**.

**Qué archivo:** del paquete oficial de Creality `Ender-3 V3 SE_HWCR4NS200320C13_SWV1.0.6_GD303` (descargalo del [Centro de descargas de Creality](https://www.creality.com/download)). Adentro hay dos cosas:

| Archivo | Para qué sirve | ¿Se usa con Klipper? |
|---|---|---|
| `TJC_SET/tjc.tft` | Firmware **de la pantalla** | **Sí**, es el que hace falta |
| `...SWV1.0.6_GD303.bin` | Firmware original **de la placa** | No (lo reemplaza Klipper) |

> Por tratarse de firmware propietario de Creality, **este repositorio no incluye esos archivos**. Descargalos de la fuente oficial.

**Cómo cargarlo:**

1. Formateá una microSD en **FAT32** con clusters de 4096. Conviene una tarjeta chica (8 a 16 GB).
2. Copiá la **carpeta completa `TJC_SET`** (con `tjc.tft` adentro) a la **raíz** de la microSD. No copies solo el `.tft`.
3. Con la impresora **apagada**, insertá la microSD en la ranura de la **propia pantalla** (no en la de la placa).
4. Encendé la impresora y esperá a que la pantalla muestre el avance de la actualización y el aviso de que terminó.
5. Esperá unos segundos más, apagá, sacá la microSD y volvé a encender.

> La actualización de la pantalla es independiente del firmware de Klipper de la placa.
> Si tenés Klipper instalado, **no** hace falta flashear el `.bin` de la placa del paquete de Creality.

## Configuración de Klipper

En [`config/ejemplo-ender3-v3-se-mbmr/`](config/ejemplo-ender3-v3-se-mbmr/) hay un `printer.cfg` y un `macros.cfg` completos. **Antes de usarlos cambiá**:

- `[mcu] serial:` por el de tu placa (`ls -l /dev/serial/by-id/`).
- `[virtual_sdcard] path:` por la ruta de gcodes de tu instancia (reemplazá `/home/USUARIO/...`).
- `z_offset`, PID y mesh: son de la máquina del autor. Calibrá los tuyos.
- También necesitás `prtouch.cfg` (de la [config de 0xD34D](https://github.com/0xD34D/klipper_ender3_v3_se)).

Sección de pantalla mínima:

```ini
[e3v3se_display]
language: spanish
logging: False
```

### Macros personalizadas en pantalla (`Misc`)

Podés agregar accesos directos a macros de Klipper en el menú **Misc** desde `printer.cfg`:

```ini
[e3v3se_display MACRO1]
gcode: G28
label: Home All
icon: 14
```

Para explorar los IDs de íconos disponibles en la pantalla, ejecutá `ENDER_SE_DISPLAY_ICON_FINDER` desde la consola de Klipper.

## Notas de uso

- **Varias impresoras en un mismo servidor:** cada instancia necesita su propio puerto de Moonraker y su propio `virtual_sdcard path`. Si no coinciden, Moonraker avisa con "GCode path ... does not match expected location".
- **Cerrar procesos que usen el puerto serie** (OctoPrint, etc.) antes de conectar Klipper.
- **`PRTOUCH_PROBE_ZOFFSET`** solo hace falta repetirlo si cambiás hotend, boquilla o sensor. Para uso diario alcanza con `G28` + `BED_MESH_CALIBRATE`.
- La pantalla muestra el mensaje `M117` en el título durante la impresión. Solo muestra caracteres ASCII (se quitan las tildes).

## Créditos

- **[jpcurti](https://github.com/jpcurti)**: proyecto base [ender3-v3-se-klipper-with-display](https://github.com/jpcurti/ender3-v3-se-klipper-with-display) y la [interfaz de pantalla](https://github.com/jpcurti/E3V3SE_display_klipper). **Todo el mérito del soporte de pantalla es suyo.**
- **[odwdinc](https://github.com/odwdinc)**: [DWIN_T5UIC1_LCD](https://github.com/odwdinc/DWIN_T5UIC1_LCD), base arquitectónica de la clase de control de pantalla.
- **[E4ST2W3ST](https://github.com/Klipper3d/klipper/commit/6469418d73be6743a7130b50fdb5a57d311435ca)**: el serial bridge de Klipper sobre el que se apoya la pantalla.
- **[0xD34D](https://github.com/0xD34D/klipper_ender3_v3_se)**: configuración de Klipper y soporte de PRTouch para la V3 SE.
- **[Klipper](https://www.klipper3d.org/)** (Kevin O'Connor y colaboradores).
- **[MBMR 3D Works](https://github.com/MBMR3DWorks)**: pruebas en hardware real, correcciones, menús de Motion/Tune/FanSpeed y esta documentación.
- Las modificaciones de este fork se desarrollaron con asistencia de IA (Antigravity, de Google DeepMind), dirigidas y verificadas por MBMR 3D Works en una impresora real.

## Licencia

GNU GPLv3, igual que Klipper y el proyecto original. Ver [COPYING](COPYING).
