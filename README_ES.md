# Klipper modificado para la Creality Ender 3 V3 SE con soporte de pantalla (versión en español)

> **Fork mantenido por [MBMR 3D Works](https://github.com/MBMR3DWorks)** del proyecto
> [jpcurti/ender3-v3-se-klipper-with-display](https://github.com/jpcurti/ender3-v3-se-klipper-with-display).
> Todo el trabajo de base (integración de la pantalla original con Klipper) es de **jpcurti**.
> Este fork solo agrega correcciones y documentación en español surgidas al ponerlo a andar en una impresora real.
> Ver [Créditos](#créditos) y [MODIFICACIONES.md](MODIFICACIONES.md).

Este Klipper modificado permite usar la **pantalla original de la Ender 3 V3 SE** (modelo `TJC3224T132_011N_P04`)
sin modificar el hardware. Combina el [serial bridge de E4ST2W3ST](https://github.com/Klipper3d/klipper/commit/6469418d73be6743a7130b50fdb5a57d311435ca)
con la [interfaz de pantalla de jpcurti](https://github.com/jpcurti/E3V3SE_display_klipper).
También incluye el sensor de presión **PRTouch** (viene de la config de [0xD34D](https://github.com/0xD34D/klipper_ender3_v3_se)).

## Qué se probó (y en qué hardware)

| Dato | Valor |
|---|---|
| Impresora | Creality Ender 3 V3 SE (2023) |
| Placa | `CR4NS200320C13` (clon GD32F303 / compatible STM32F103, CH340 para USB-serie) |
| Pantalla | `TJC3224T132_011N_P04` con firmware **1.0.6** |
| Host | Notebook con Debian/Linux, Klipper + Moonraker + Mainsail (KIAUH) |
| Resultado | Pantalla, PRTouch, Mainsail, OrcaSlicer y OctoApp funcionando |

> Es lo que funcionó **en esta placa**. Otras revisiones de la V3 SE pueden diferir.

## Qué cambia respecto al original

Resumen (el detalle técnico está en [MODIFICACIONES.md](MODIFICACIONES.md)):

- **Pantalla (`e3v3se_display.py`)**: sin atenuado de pantalla, el botón *Confirmar* vuelve a la pantalla de impresión,
  el mensaje `M117` se muestra en el título durante la impresión, medidas fijas `220x220x250` y firma de MBMR 3D Works.
- **`prtouch.py`**: corrección del error interno de `PRTOUCH_PROBE_ZOFFSET` (guardaba un offset incorrecto y apagaba Klipper).
- **`serial_bridge.c`**: protección para que el IRQ de USART2 no entre en bucle si llega sin configurar.
- **Ejemplos** de `printer.cfg` y `macros.cfg` en [`config/ejemplo-ender3-v3-se-mbmr/`](config/ejemplo-ender3-v3-se-mbmr/).

## Compilar el firmware

```sh
git clone https://github.com/MBMR3DWorks/ender3-v3-se-klipper-with-display
cd ender3-v3-se-klipper-with-display
make menuconfig
```

Configuración que **funcionó**:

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

Después:

```sh
make clean && make
```

El binario queda en `out/klipper.bin`.

## Flashear el firmware (lo que más tiempo nos hizo perder)

La V3 SE se flashea con una tarjeta SD desde el bootloader de Creality, y es **muy sensible**:

1. **Formateá la SD en FAT32** (clusters de 4096). Una SD vieja o de solo lectura *no da error*: simplemente no guarda el archivo y el flasheo no ocurre.
2. Dejá **un solo archivo `.bin`** en la SD.
3. El nombre debe tener **al menos 3 caracteres** (por ejemplo `kv1.bin`) y ser **distinto al último que flasheaste**. Si repetís nombre, el bootloader lo ignora.
4. Apagá la impresora y **desenchufá el USB-C** antes de insertar la SD.
5. Encendé y esperá unos 30 s. Sacá la SD y revisá que el archivo ya no esté con ese nombre.
6. Verificá en `klippy.log` que la línea `Loaded MCU ...` tenga **la fecha de compilación de tu build**. Si muestra una fecha vieja, no se flasheó.

> **Tip:** usá siempre `/dev/serial/by-id/...` en `[mcu] serial:`. La ruta `by-path` cambia si movés el cable de puerto.

### Firmware de la pantalla

Si la pantalla se comporta mal (textos cortados, pantallas que no responden), hace falta **volver a flashear el firmware 1.0.6 de la propia pantalla**
(la pantalla tiene su propio firmware, separado del de la placa). Seguí el procedimiento del proyecto original / de Creality para tu modelo `TJC3224T132_011N_P04`.

## Configuración de Klipper

En `config/ejemplo-ender3-v3-se-mbmr/` hay un `printer.cfg` y un `macros.cfg` completos. **Antes de usarlos cambiá**:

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

## Notas de uso

- **Varias impresoras en un mismo servidor:** cada instancia necesita su propio puerto de Moonraker y su propio `virtual_sdcard path`. Si no coinciden, Moonraker avisa con "GCode path ... does not match expected location".
- **Cerrar procesos que usen el puerto serie** (OctoPrint, etc.) antes de conectar Klipper.
- **`PRTOUCH_PROBE_ZOFFSET`** solo hace falta repetirlo si cambiás hotend, boquilla o sensor. Para uso diario alcanza con `G28` + `BED_MESH_CALIBRATE`.
- La pantalla muestra el mensaje `M117` en el título durante la impresión. Solo muestra caracteres ASCII (se quitan las tildes).

## Créditos

- **[jpcurti](https://github.com/jpcurti)**: proyecto base [ender3-v3-se-klipper-with-display](https://github.com/jpcurti/ender3-v3-se-klipper-with-display) y la [interfaz de pantalla](https://github.com/jpcurti/E3V3SE_display_klipper). **Todo el mérito del soporte de pantalla es suyo.**
- **[E4ST2W3ST](https://github.com/Klipper3d/klipper/commit/6469418d73be6743a7130b50fdb5a57d311435ca)**: el serial bridge de Klipper sobre el que se apoya la pantalla.
- **[0xD34D](https://github.com/0xD34D/klipper_ender3_v3_se)**: configuración de Klipper y soporte de PRTouch para la V3 SE.
- **[Klipper](https://www.klipper3d.org/)** (Kevin O'Connor y colaboradores).
- **MBMR 3D Works**: pruebas en hardware real, correcciones y esta documentación.
- Las modificaciones de este fork se desarrollaron con asistencia de IA (Antigravity, de Google DeepMind), dirigidas y verificadas por MBMR 3D Works en una impresora real.

## Licencia

GNU GPLv3, igual que Klipper y el proyecto original. Ver [COPYING](COPYING).
