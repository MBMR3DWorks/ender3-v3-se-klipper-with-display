# Modificaciones de MBMR 3D Works sobre jpcurti/ender3-v3-se-klipper-with-display

Base: commit `0f707cd6` ("docs: Add information for newer printers (#155)") de
[jpcurti/ender3-v3-se-klipper-with-display](https://github.com/jpcurti/ender3-v3-se-klipper-with-display).

Cambios realizados al poner el proyecto a andar y completarlo en una Ender 3 V3 SE real
(placa `CR4NS200320C13`, pantalla `TJC3224T132_011N_P04`). Para ver el diff exacto respecto al original:

```sh
git diff 0f707cd6 -- klippy/extras/e3v3se_display.py klippy/extras/printerInterface.py klippy/extras/prtouch.py src/stm32/serial_bridge.c
```

## 1. `klippy/extras/e3v3se_display.py` y `klippy/extras/printerInterface.py`

### Ajustes iniciales de pantalla (en hardware real)

| Cambio | Motivo |
|---|---|
| `display_dim_timeout = 0` y la condición de atenuado solo corre si `display_dim_timeout > 0` | La pantalla bajaba el brillo a los 300 s. Con `0` queda siempre encendida. |
| Al cerrar el popup *Confirmar* desde `PrintProcess`, vuelve a `Goto_PrintProcess()` | Antes mandaba al menú principal en medio de una impresión. |
| Nueva función `Draw_Print_Header()` | Muestra en el título el mensaje `M117` activo durante la impresión. Usa `font_8x16`, recorta a 28 caracteres (`...`) y filtra a **ASCII** (normaliza y quita tildes) porque la pantalla no dibuja otros caracteres. Si no hay mensaje, dibuja el título "Imprimiendo" original. |
| El bloque que mostraba cada mensaje de `display_status` como popup ahora actualiza el título solo si estás en `PrintProcess` | Evita popups por cada `M117`. |
| Tamaño de máquina fijo `"220x220x250"` en la pantalla de info | El valor viene de `pd.MACHINE_SIZE`, que no refleja el área real de la V3 SE. Está fijo a propósito; si tu máquina es distinta, editá esa línea. |
| Firma "MBMR 3D WORKS" y `https://github.com/MBMR3DWorks` en la pantalla de info (fuente `font_6x12`, centrada) | Identifica este fork. **Si lo usás para tu fork, cambiá estas dos líneas** (`line1` y `line2`). |

### Menús faltantes de Movimiento y correcciones en Tune / FanSpeed

| Cambio | Detalle |
|---|---|
| `Control > Motion > Max Speed` | Nuevo submenú (`Draw_MaxSpeed_Menu`, `HMI_MaxSpeed`, `HMI_MaxFeedspeedXYZE`) para ajustar en tiempo real `XY Speed` (`SET_VELOCITY_LIMIT VELOCITY=...`), `Z Speed` (`kin.max_z_velocity`) y `E Speed` (`extruder.max_e_velocity`), respetando límites entre XY y Z. |
| `Control > Motion > Max Acceleration` | Nuevo submenú (`Draw_MaxAccel_Menu`, `HMI_MaxAcceleration`, `HMI_MaxAccelerationXYZE`) para ajustar en tiempo real `XY Accel` (`SET_VELOCITY_LIMIT ACCEL=...`), `Z Accel` (`kin.max_z_accel`), `E Accel` (`extruder.max_e_accel`) y `Min Cruise` (`SET_VELOCITY_LIMIT MINIMUM_CRUISE_RATIO=...`). |
| `Control > Motion > Max Corner` (SCV) | Edición en línea de `square_corner_velocity` (`HMI_MaxJerkXYZE`) enviando `SET_VELOCITY_LIMIT SQUARE_CORNER_VELOCITY=...`. |
| `Control > Motion > Rotation Distance` (`Steps-per-mm`) | Nuevo submenú (`Draw_Step_Menu`, `HMI_Step`, `HMI_StepXYZE`). Como Klipper no usa `steps/mm` en tiempo real sino `rotation_distance`, muestra `rotation_distance` para X/Y/Z/E, permite ajustar `E` en vivo con `SET_EXTRUDER_ROTATION_DISTANCE` y muestra un popup informativo para X/Y/Z con sus `steps/mm` equivalentes y recordatorio de editar `printer.cfg`. |
| Corrección de índices y soporte de ventilador (`HAS_FAN`, `HMI_FanSpeed`) | Se corrigieron constantes duplicadas (`TUNE_CASE_FAN`, `TEMP_CASE_FAN`, `PREHEAT_CASE_FAN`, `MOTION_CASE_JERK`), se habilitó `HAS_FAN` autodetectando `[fan]` al iniciar, se implementó `HMI_FanSpeed` + `setFanSpeed()` (`M106`/`M107`) y se implementó `zero_fan_speeds()`. |
| Correcciones en `Tune` y `Temperatura` | Se corrigieron `HMI_Tune`, `HMI_PrintSpeed` (`EncoderRateLimit` y rango `10..500`), `HMI_ETemp` (envío de `M104` en modo Tune), `HMI_BedTemp` (fila correcta `TUNE_CASE_BED` y envío de `M140` en modo Tune), se eliminaron llamadas heredadas `move_screen_area` que causaban artefactos y se corrigió `preheat("TPU")` + lectura automática de `max_temp` de `printer.cfg`. |

| Fix `Timer too close` al hacer Home desde pantalla (`TJC3224.py`, `printerInterface.py`, `e3v3se_display.py`) | Se reemplazó `time.sleep()` bloqueante por `reactor.pause()`, se combinan paquetes cortos en un solo envío del serial bridge (`<= 44` bytes), se evita redibujar la barra de estado durante `G28` (`Last_Prepare` / `home_flag`) y se ejecutan los comandos G-code y macros desde pantalla de forma asíncrona con `reactor.register_callback` + `gcode.run_script()`. |

## 2. `klippy/extras/prtouch.py`

Línea ~432, en `cmd_PRTOUCH_PROBE_ZOFFSET`:

```diff
-        z_probe[2] = homing_origin[2] + z_adjust - start_z_offset
+        z_probe = list(z_probe); z_probe[2] = homing_origin[2] + z_offset - start_z_offset
```

- **Síntoma:** `Internal error on command:"PRTOUCH_PROBE_ZOFFSET"` y Klipper en estado *Shutdown*.
- **Causa 1:** `z_probe` es una tupla y no admite asignar por índice. Se convierte a lista antes.
- **Causa 2:** se usaba `z_adjust` en lugar de `z_offset`, lo que guardaba un `z_offset` incorrecto en `SAVE_CONFIG`.
  Con el cambio, el offset guardado coincide con el valor "Calculated z_offset" que imprime el comando.

## 3. `src/stm32/serial_bridge.c`

Dos líneas defensivas, relacionadas con el IRQ de USART2:

```diff
 void serial_bridge_handle_uart_irq(serial_bridge_config_t* config){
+    if (!config) { USART2->CR1 = 0; return; }
...
 serial_bridge_init(void)
 {
+    enable_pclock((uint32_t)USART2); USART2->CR1 = 0;
```

- El IRQ de USART2 se habilita con prioridad 0 en el init, pero el handler asume que la config ya está activa. Si llega una interrupción antes de que Klipper configure el bridge, el handler recibiría `NULL` sin limpiar la bandera, y el IRQ podría repetirse sin fin y dejar al MCU sin responder.
- Los parches desactivan USART2 al iniciar y lo apagan si el handler recibe `NULL`.
- **Nota honesta:** los problemas de flasheo que tuvimos al principio se debieron a la SD (ver abajo), no a este código. Estos parches son **defensivos**; no se probó que sean estrictamente necesarios. No molestan, y el firmware con ellos funciona.

## 4. Configuración de ejemplo

`config/ejemplo-ender3-v3-se-mbmr/printer.cfg` y `macros.cfg`, saneados (sin rutas ni IPs personales):

- Pantalla activa en español con `logging: False`.
- Macro `_CLIENT_VARIABLE` con `user_cancel_macro: "_LIMPIAR_M117"` y `_LIMPIAR_M117` (ejecuta `M117` vacío) para que el mensaje del título se borre al cancelar una impresión.
- `max_velocity: 500`, `max_accel: 4000`, `square_corner_velocity: 8.5`.
- `PRINT_START`, `PRINT_END` y purga adaptativa en `macros.cfg`.

## 5. Lecciones del proceso de flasheo

Registradas porque costaron horas y no estaban claras en la documentación:

- Una SD en mal estado o de solo lectura **no da error**: simplemente el archivo no se guarda.
- Si el nombre del `.bin` es igual al último flasheado, el bootloader lo ignora. Hay que usar un nombre nuevo cada vez, de **3 o más caracteres**.
- Para comprobar si flasheó, mirá la fecha de compilación en `Loaded MCU ...` del `klippy.log`.
- Si otro programa (por ejemplo OctoPrint) mantiene abierto el puerto serie, Klipper da `Timeout on connect`.
- La pantalla tiene su propio firmware; si funciona mal, reflasheá el **1.0.6**.

## Cómo volver al original

El fork mantiene el historial del proyecto de jpcurti. Para ver o recuperar el estado original:

```sh
git checkout 0f707cd6
```
