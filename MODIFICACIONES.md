# Modificaciones de MBMR 3D Works sobre jpcurti/ender3-v3-se-klipper-with-display

Base: commit `0f707cd6` ("docs: Add information for newer printers (#155)") de
[jpcurti/ender3-v3-se-klipper-with-display](https://github.com/jpcurti/ender3-v3-se-klipper-with-display).

Cambios realizados al poner el proyecto a andar en una Ender 3 V3 SE real
(placa `CR4NS200320C13`, pantalla `TJC3224T132_011N_P04`). Para ver el diff exacto:

```sh
git diff 0f707cd6 -- klippy/extras/e3v3se_display.py klippy/extras/prtouch.py src/stm32/serial_bridge.c
```

## 1. `klippy/extras/e3v3se_display.py`

| Cambio | Motivo |
|---|---|
| `display_dim_timeout = 0` y la condición de atenuado solo corre si `display_dim_timeout > 0` | La pantalla bajaba el brillo a los 300 s. Con `0` queda siempre encendida. |
| Al cerrar el popup *Confirmar* desde `PrintProcess`, vuelve a `Goto_PrintProcess()` | Antes mandaba al menú principal en medio de una impresión. |
| Nueva función `Draw_Print_Header()` | Muestra en el título el mensaje `M117` activo durante la impresión. Usa `font_8x16`, recorta a 28 caracteres (`...`) y filtra a **ASCII** (normaliza y quita tildes) porque la pantalla no dibuja otros caracteres. Si no hay mensaje, dibuja el título "Imprimiendo" original. |
| El bloque que mostraba cada mensaje de `display_status` como popup ahora actualiza el título solo si estás en `PrintProcess` | Evita popups por cada `M117`. |
| Tamaño de máquina fijo `"220x220x250"` en la pantalla de info | El valor viene de `pd.MACHINE_SIZE`, que no refleja el área real de la V3 SE. Está fijo a propósito; si tu máquina es distinta, editá esa línea. |
| Firma "MBMR 3D WORKS" y `https://github.com/MBMR3DWorks` en la pantalla de info (fuente `font_6x12`, centrada) | Identifica este fork. **Si lo usás para tu fork, cambiá estas dos líneas** (`line1` y `line2`). |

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
