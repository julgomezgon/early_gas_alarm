# Sistema Digital en FPGA para la Alerta Temprana y Notificación Remota ante Acumulación de Gas (`early_gas_alarm`)

**Proyecto Final — Electrónica Digital II (2026-2)**  
**Plataforma:** Digilent Zybo Z7-10 (SoC Xilinx Zynq-7000 `xc7z010clg400-1`) · Vivado 2025.2 · Vitis · ESP32

**Integrantes:**

* Cristian Norbey Hernández Gualteros
* Milton Nicolas Rincón Caicedo
* Julian David Gomez Gonzalez

---

## Tabla de Contenidos

1. [Descripción del Proyecto](#1-descripción-del-proyecto)
2. [Objetivos](#2-objetivos)
3. [Video de Funcionamiento](#3-video-de-funcionamiento)
4. [Arquitectura del Sistema](#4-arquitectura-del-sistema)
5. [Implementación](#5-implementación)
   * [5.1 Lógica Programable — FPGA (Vivado / Verilog)](#51-lógica-programable--fpga-vivado--verilog)
   * [5.2 Firmware en Vitis — Procesador ARM (PS)](#52-firmware-en-vitis--procesador-arm-ps)
   * [5.3 Módulo de Notificación Remota — ESP32](#53-módulo-de-notificación-remota--esp32)
   * [5.4 Guía para Reproducir el Diseño](#54-guía-para-reproducir-el-diseño)
6. [Resultados y Verificación](#6-resultados-y-verificación)
7. [Conclusiones y Trabajo Futuro](#7-conclusiones-y-trabajo-futuro)
8. [Estructura del Repositorio](#8-estructura-del-repositorio)

---

## 1. Descripción del Proyecto

En Colombia, el **87,6 % de los hogares** cocina con gas combustible (67 % con gas natural y 20,6 % con GLP en cilindros). Las fugas suelen detectarse únicamente por el olfato; cuando la vivienda está vacía o los ocupantes duermen, el gas puede acumularse hasta alcanzar su **Límite Inferior de Explosividad (LIE)** (en el caso del butano/GLP, $1{,}6\,\%\text{ vol} = 16\,000\text{ ppm}$), donde cualquier chispa provoca una explosión.

Los detectores domésticos convencionales únicamente emiten una alarma sonora local que resulta ineficaz si nadie se encuentra cerca. Para resolverlo, este proyecto diseña e implementa un **sistema híbrido SoC (FPGA + ARM) con notificación remota IoT** sobre la tarjeta **Digilent Zybo Z7-10**, caracterizado por:

1. **Medición compensada por temperatura y humedad:** adquiere el voltaje analógico del sensor de gas **MQ-6** mediante el **XADC** interno y lo compensa en tiempo real usando las lecturas de temperatura y humedad relativa del sensor digital **DHT22**.
2. **Alarma escalonada en hardware (100 MHz):** una máquina de estados finitos (`alarm_fsm.v`) filtra picos breves (`5 s`), activa alarma local al **10 % del LIE**, exige confirmación segura en **dos pasos (`1234#` + `BTN0`)** para un silencio temporal de `30 s`, y escala automáticamente a emergencia si pasan `60 s` sin atención o si la concentración alcanza el **20 % del LIE**.
3. **Delegación remota a terceros por Wi-Fi:** en el estado `ESCALADO`, el procesador ARM envía una alerta por **UART** hacia un módulo **ESP32**, el cual publica una notificación *push* urgente en el celular mediante **ntfy.sh** (y notifica nuevamente cuando el sistema se restablece).
4. **Rearme controlado con histéresis:** cuando el gas cae por debajo del **8 % del LIE** (histéresis del 2 %), la alarma pasa al estado `ESPERA` y no regresa a `NORMAL` hasta que un usuario ingrese la clave **`1234#`** en el teclado matricial.

---

## 2. Objetivos

### Objetivo General

Diseñar, simular e implementar un sistema digital embebido sobre el SoC Zynq-7000 (Digilent Zybo Z7-10) capaz de detectar acumulaciones tempranas de gas combustible con compensación ambiental, gestionar una alarma escalonada local con restablecimiento seguro por clave y emitir notificaciones remotas vía Wi-Fi mediante un módulo ESP32.

### Objetivos Específicos

* **Implementar en lógica programable (PL / Verilog a 100 MHz)** los controladores en tiempo real para el sensor DHT22 (protocolo 1-Wire), display TM1637 (protocolo serie de 2 hilos), teclado matricial, antirrebote del pulsador `BTN0`, verificador de clave (`1234#`) y máquina de estados de 6 estados de la alarma.
* **Diseñar la arquitectura SoC en Vivado** interconectando el procesador ARM Cortex-A9 (PS) con la PL mediante bloques `AXI GPIO`, `XADC Wizard` y `AXI UART Lite`, resolviendo el cruce de eventos rápidos (`10 ns`) hacia el sondeo del procesador (`100 ms`) mediante registros *toggle*.
* **Desarrollar el firmware en Vitis (C)** para la adquisición promediada del sensor MQ-6, interpolación bilineal de compensación climática $f(T, HR)$, cálculo de `ppm` y `% del LIE`, y protocolo *handshake* con el ESP32.
* **Implementar el puente IoT en ESP32** para transmitir notificaciones de alerta urgente y restablecimiento hacia dispositivos móviles por HTTPS (`ntfy.sh`).
* **Validar funcionalmente el diseño** mediante bancos de pruebas en simulación RTL (Icarus Verilog) y pruebas experimentales sobre el montaje físico calibrado.

---

## 3. Video de Funcionamiento

 **Enlace al video:** `[Pegar aquí URL del video de funcionamiento]`

---

## 4. Arquitectura del Sistema

### 4.1 Arquitectura General (PS + PL + Periféricos + ESP32)

El diseño aprovecha la arquitectura heterogénea del **Zynq-7000** dividiendo las responsabilidades según las fortalezas de cada dominio:

* **PS (ARM Cortex-A9 · `main_final.c`):** aritmética en punto flotante (`powf`, interpolación bilineal $f(T, HR)$), adquisición analógica por XADC, consola de diagnóstico y comunicación textual por UART con el ESP32.
* **PL (FPGA a 100 MHz · `gas_alarm_pl.v`):** ejecución paralela y determinista de los 6 submódulos de E/S y de la máquina de estados de seguridad, sin depender de retardos o bloqueos de software.

![Arquitectura General del Sistema](docs/svg/00_arquitectura_general_sistema.svg)

### 4.2 Bloques del SoC (`gas_alarm_blocks.bd`)

El *Block Design* conecta el PS y la PL a través de `AXI SmartConnect`:

| Bloque IP en Vivado | Dirección Base | Función en el Sistema |
| :--- | :---: | :--- |
| **`processing_system7_0`** | — | Procesador ARM Cortex-A9 y reloj `FCLK_CLK0` de `100 MHz`. |
| **`xadc_wiz_0`** | `0x43C0_0000` | Lectura analógica unipolar (`0–1 V`, 12 bits) en canal diferencial `Vaux14` (MQ-6). |
| **`axi_gpio_0`** | `0x4120_0000` | Entrada PL → PS de 2 canales de 32 bits (`to_ps_0` en `+0x00` y `to_ps_1` en `+0x08`). |
| **`axi_gpio_1`** | `0x4121_0000` | Salida PS → PL de 32 bits (`from_ps` en `+0x00`). |
| **`axi_uartlite_0`** | `0x42C0_0000` | Interfaz UART a `115200 baudios` hacia el módulo Wi-Fi ESP32. |
| **`gas_alarm_pl_0`** | — | Módulo RTL superior instanciado desde `fuentes/vivado/rtl/gas_alarm_pl.v`. |

### 4.3 Mapa de Registros AXI GPIO, *Toggles* e `IOBUF`

![Mapa de Registros AXI GPIO, Toggles e IOBUF](docs/svg/05_registros_axi_iobuf.svg)

* **Registros *toggle* (`key_toggle`, `err_toggle`, `dht_toggle`):** los pulsos internos de la FPGA duran 1 ciclo de reloj (`10 ns`), mientras que el ARM sondea cada `100 ms`. Invertir un bit (`toggle <= ~toggle`) garantiza que el procesador nunca pierda eventos.
* **Primitivas `IOBUF` explícitas:** instanciadas para `dht_data` y `tm_dio` (colector abierto con `I = 1'b0`, `T = ~oe`), evitando fallos de síntesis tri-estado al integrar el módulo RTL dentro del *Block Design* de Vivado.

### 4.4 Asignación de Pines en la Zybo Z7-10 (`gas_alarm_zybo_z7_10.xdc`)

| Periférico | Puerto Verilog | Conector Zybo Z7-10 | Pines FPGA | Configuración |
| :--- | :--- | :--- | :--- | :--- |
| **Sensor MQ-6 (+)** | `Vaux14_v_p` | Pmod JA1 | `N15` | Entrada analógica XADC (máx. `1.0 V` tras divisor $34.3\text{ k}\Omega / 10\text{ k}\Omega$) |
| **Sensor MQ-6 (–)** | `Vaux14_v_n` | Pmod JA7 | `N16` | Referencia analógica (`GND`) |
| **Teclado Filas 0–3** | `kp_row[0:3]` | Pmod JC1–JC4 | `V15, W15, T11, T10` | `LVCMOS33` (salidas activas en bajo) |
| **Teclado Columnas 0–3** | `kp_col[0:3]` | Pmod JC7–JC10 | `W14, Y14, T12, U12` | `LVCMOS33` + `PULLUP true` (`JC10` libre en teclado 4×3) |
| **Sensor DHT22** | `dht_data` | Pmod JD1 | `T14` | `LVCMOS33` + `PULLUP true` (`IOBUF`) |
| **Buzzer** | `buzzer` | Pmod JD2 | `T15` | `LVCMOS33` (vía transistor NPN) |
| **LEDs (Verde, Ámbar, Rojo)** | `led_green/amber/red` | Pmod JD3, JD4, JD7 | `P14, R14, U14` | `LVCMOS33` |
| **Display TM1637** | `tm_clk`, `tm_dio` | Pmod JD8, JD9 | `U15, V17` | `LVCMOS33` (`PULLUP true` + `IOBUF` en `tm_dio`) |
| **Módulo Wi-Fi ESP32** | `UART_0_txd`, `UART_0_rxd` | Pmod JE1, JE2 | `V12, W16` | `LVCMOS33` (`JE1 → GPIO16`, `JE2 ← GPIO17`, `GND` común) |
| **Botón Atendido** | `btn_atendido` | Integrado `BTN0` | `K18` | `LVCMOS33` |

---

## 5. Implementación

### 5.1 Lógica Programable — FPGA (Vivado / Verilog)

Los **7 módulos Verilog** en [`fuentes/vivado/rtl/`](fuentes/vivado/rtl/) operan de forma síncrona sobre `clk = 100 MHz` y `rst_n` activo en bajo:

#### Diagrama de Bloques RTL (`gas_alarm_pl.v`)

![Arquitectura de Bloques RTL](docs/svg/01_arquitectura_bloques_rtl.svg)

#### Máquina de Estados de la Alarma (`alarm_fsm.v`)

![Máquina de Estados de la Alarma](docs/svg/02_fsm_alarma.svg)

| Código | Estado | Condición / Comportamiento | LED Verde | LED Ámbar | LED Rojo | Buzzer | `remote_req` |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `0` | **`NORMAL`** | Nivel seguro de gas. | Fijo | `0` | `0` | `0` | `0` |
| `1` | **`PRE`** | Gas $\ge 10\,\%$ LIE; filtra picos breves durante `5 s`. | `0` | Parpadeo `2 Hz` | `0` | `0` | `0` |
| `2` | **`LOCAL`** | Alarma local; ventana de `60 s` para atención (`1234#` + `BTN0`). | `0` | Fijo | `0` | Intermitente `2 Hz` | `0` |
| `3` | **`ATENDIDO`** | Silencio temporal (`30 s`); si el gas sigue alto regresa a `LOCAL`. | `0` | Fijo | `0` | `0` | `0` |
| `4` | **`ESCALADO`** | Vencen `60 s` o gas $\ge 20\,\%$ LIE; solicita aviso al ESP32 (`30 s` silencio o $+5\,\%$ LIE). | `0` | `0` | Fijo | Continuo (`~silenced`) | `~acked` |
| `5` | **`ESPERA`** | Gas $< 8\,\%$ LIE (histéresis `2 %`); exige `1234#` para volver a `NORMAL`. | `0` | Parpadeo `2 Hz` | `0` | `0` | `0` |

#### Protocolos Serie en Hardware (`dht22_reader.v` y `tm1637_display.v`)

![Protocolos Serie en Hardware](docs/svg/03_protocolos_dht22_tm1637.svg)

#### Módulos de Entrada y Validación (`button_pulse.v`, `keypad_scanner.v` y `code_checker.v`)

![Módulos de Entrada y Validación](docs/svg/04_teclado_codigo_boton.svg)

#### Resumen de Módulos y Parámetros Configurables

| Archivo RTL | Módulo | Función y Parámetros Clave |
| :--- | :--- | :--- |
| [`gas_alarm_pl.v`](fuentes/vivado/rtl/gas_alarm_pl.v) | `gas_alarm_pl` | Top PL (`CLK_HZ=100_000_000`, `RESET_CODE=16'h1234`, `TH_LOCAL=10`, `TH_REMOTE=20`, `T_PRE_MS=5000`, `T_ACK_MS=60000`, `DHT_PERIOD_MS=2000`). |
| [`alarm_fsm.v`](fuentes/vivado/rtl/alarm_fsm.v) | `alarm_fsm` | FSM de 6 estados (`HYST=2`, `T_SIL_MS=30000`, `SIL_RISE=5`), base de `1 ms` y parpadeo `2 Hz`. |
| [`dht22_reader.v`](fuentes/vivado/rtl/dht22_reader.v) | `dht22_reader` | Lector 1-Wire (`PERIOD_MS=2000`, `START_US=2000`, `BIT1_US=48`, `TIMEOUT_US=200`) con verificación de checksum de 8 bits. |
| [`tm1637_display.v`](fuentes/vivado/rtl/tm1637_display.v) | `tm1637_display` | Conversor binario a BCD (*Double Dabble*), 7 segmentos sin ceros a la izquierda y bus serie de 2 hilos (`BIT_HZ=100_000`, `REFRESH_MS=50`, `BRILLO=7`). |
| [`keypad_scanner.v`](fuentes/vivado/rtl/keypad_scanner.v) | `keypad_scanner` | Barrido matricial (`ROW_HZ=1000`, `1 ms/fila`) con sincronizador 2-FF y antirrebote de `STABLE_SCAN=4` barridos (`~16 ms`). |
| [`code_checker.v`](fuentes/vivado/rtl/code_checker.v) | `code_checker` | Registro de desplazamiento de 4 nibbles BCD (`*` borra, `#` valida `count==4 && digits==16'h1234`). |
| [`button_pulse.v`](fuentes/vivado/rtl/button_pulse.v) | `button_pulse` | Sincronizador 2-FF + antirrebote de `DEBOUNCE_MS=20` ms + pulso de 1 ciclo en flanco de subida. |

---

### 5.2 Firmware en Vitis — Procesador ARM (PS)

El software embebido en [`fuentes/vitis/main_final.c`](fuentes/vitis/main_final.c) corre en el ARM Cortex-A9 y realiza cada segundo la cadena física completa de medición del sensor **MQ-6**:

1. **Acondicionamiento XADC:** asegura modo unipolar (`0–1 V`) y promedia **16 lecturas** de `Vaux14` espaciadas `500 µs`.
2. **Reconstrucción del voltaje en $R_L$** (deshaciendo el divisor de tensión $34{,}3\text{ k}\Omega / 10\text{ k}\Omega$):
   $$V_{R_L} = V_{\text{pin}} \cdot \frac{R_{\text{top}} + R_{\text{bot}}}{R_{\text{bot}}}$$
3. **Resistencia del sensor $R_s$** (con $V_C = 4{,}87\text{ V}$ y $R_L = 1000\,\Omega$):
   $$R_s = \left(\frac{V_C}{V_{R_L}} - 1\right) \cdot R_L$$
4. **Compensación por temperatura y humedad $f(T, HR)$:** se corrige la deriva climática usando $T$ y $HR$ leídos desde el DHT22 (`to_ps_0`):
   $$\text{ratio} = \frac{R_s / R_0}{f(T, HR)}, \qquad R_0 = 3606\,\Omega$$
5. **Conversión a `ppm` y `% del LIE` (butano, $\text{LIE} = 16\,000\text{ ppm}$):**
   $$\text{ppm} = 51{,}3 \cdot \text{ratio}^{-1{,}313}, \qquad \%\,\text{LIE} = \frac{\text{ppm}}{16\,000} \times 100$$

#### ¿Cómo se equilibra la lectura del MQ-6 con la temperatura y la humedad?

Los sensores de gas de óxido metálico ($\text{SnO}_2$) como el **MQ-6** modifican su resistencia interna $R_s$ no solo ante el gas, sino también frente a cambios ambientales: a mayor temperatura y humedad relativa, $R_s$ disminuye aun en aire limpio. Según la **Fig. 4 del datasheet del MQ-6**, el factor de variación pasa de **$1{,}71$** (en ambiente frío y seco: $-10\,^\circ\text{C}$, $30\,\%$ HR) hasta **$0{,}64$** (en ambiente cálido y húmedo: $50\,^\circ\text{C}$, $85\,\%$ HR). Sin compensación, el clima puede provocar falsas alarmas o subestimar una fuga real.

Para compensarlo en tiempo real, `main_final.c` aplica un proceso en tres pasos:
* **Tablas de referencia del fabricante (`F30`, `F60`, `F85`):** se cargan las tres curvas experimentales de $R_s / R_{s0}$ frente a temperatura (13 puntos entre $-10\,^\circ\text{C}$ y $50\,^\circ\text{C}$ cada $5\,^\circ\text{C}$) para humedades del $30\,\%$, $60\,\%$ y $85\,\%$ HR.
* **Interpolación bilineal (`interp_t` y `factor_th`):** con la temperatura $T$ medida por el DHT22 se interpola linealmente cada una de las tres curvas (`a30`, `a60`, `a85`), y luego se interpola linealmente entre esas curvas según la humedad relativa $HR$ medida, obteniendo el factor de corrección $f(T, HR)$.
* **Normalización tanto en calibración como en operación:** durante la calibración en aire limpio se calcula $R_0 = R_s / f(T, HR)$ para referenciar el sensor a las condiciones estándar ($20\,^\circ\text{C}$ y $55\,\%$ HR, donde $f \approx 1$). Luego, en operación normal, dividir $R_s / R_0$ entre $f(T, HR)$ cancela el efecto del clima antes de evaluar la curva de concentración de butano (Fig. 3).

![Flujo del Firmware en Vitis y Puente Wi-Fi ESP32](docs/svg/06_flujo_ps_esp32.svg)

Adicionalmente, la carpeta [`fuentes/vitis/pruebas/`](fuentes/vitis/pruebas/) conserva los programas de apoyo usados durante la integración:

* [`mq6_r0.c`](fuentes/vitis/pruebas/mq6_r0.c): medición y verificación de estabilidad de $R_0$ en aire limpio.
* [`main_con_simulacion.c`](fuentes/vitis/pruebas/main_con_simulacion.c): guion de concentración simulada para probar toda la cadena FSM → buzzer → ESP32 sin gas real.
* [`uart_esp32_test.c`](fuentes/vitis/pruebas/uart_esp32_test.c): prueba aislada del enlace UART Zybo ↔ ESP32.

---

### 5.3 Módulo de Notificación Remota — ESP32

El sketch [`fuentes/esp32/esp32_gas_alarm/esp32_gas_alarm.ino`](fuentes/esp32/esp32_gas_alarm/esp32_gas_alarm.ino) utiliza `UART2` (`GPIO16 = RX2`, `GPIO17 = TX2`, `115200 baudios`) con un protocolo de líneas de texto terminadas en `\n`:

| Dirección | Mensaje | Acción |
| :--- | :--- | :--- |
| **Zybo → ESP32** | `ALERTA,<pct>\n` | Publica notificación push urgente (`Priority: urgent`) en `https://ntfy.sh/<NTFY_TOPIC>`. |
| **Zybo → ESP32** | `RESTABLECIDO\n` | Publica confirmación de retorno a estado `NORMAL`. |
| **ESP32 → Zybo** | `OK\n` / `ERR\n` | Confirma HTTP 200 (activa `remote_sent = 1`) o notifica fallo para reintentar tras `15 s`. |

> **Configuración antes de compilar:** por seguridad, las credenciales en `esp32_gas_alarm.ino` se entregaron con marcadores (`TU_SSID_WIFI`, `TU_PASSWORD_WIFI`, `tu_tema_ntfy_privado`).

---

### 5.4 Guía para Reproducir el Diseño

1. **Clonar en una ruta corta en Windows** (evita el límite de 260 caracteres al sintetizar IPs de Vivado):

   ```powershell
   git clone https://github.com/julgomezgon/early_gas_alarm.git C:\early_gas_alarm
   ```

2. **Vivado 2025.2 (Hardware PL + SoC):**
   * **Opción A (Proyecto listo):** abrir `C:\early_gas_alarm\early_gas_alarm\early_gas_alarm.xpr`, actualizar los fuentes RTL desde `fuentes/vivado/rtl/` si se desea la última revisión de `alarm_fsm.v`/`gas_alarm_pl.v`, generar el *HDL Wrapper* (`gas_alarm_blocks.bd` → *Create HDL Wrapper*), ejecutar **Generate Bitstream** y luego **File → Export → Export Hardware (Include bitstream)** para obtener el archivo `.xsa`.
   * **Opción B (Desde script TCL):** crear un proyecto para `xc7z010clg400-1` (Zybo Z7-10), añadir `fuentes/vivado/rtl/*.v` y `fuentes/vivado/constraints/gas_alarm_zybo_z7_10.xdc`, y ejecutar `source fuentes/vivado/bd/gas_alarm_blocks.tcl` en la consola TCL de Vivado.
3. **Vitis (Firmware PS):**
   * Crear una plataforma a partir del `.xsa` exportado y una aplicación *standalone* con [`fuentes/vitis/main_final.c`](fuentes/vitis/main_final.c).
   * Enlazar la librería matemática **`m`** (`-lm`, requerida por `powf()`), compilar y ejecutar en la Zybo conectada por USB-JTAG (consola a `115200 baudios`).
4. **ESP32 (Arduino IDE):**
   * Abrir [`fuentes/esp32/esp32_gas_alarm/esp32_gas_alarm.ino`](fuentes/esp32/esp32_gas_alarm/esp32_gas_alarm.ino), configurar `WIFI_SSID`, `WIFI_PASSWORD` y `NTFY_TOPIC`, y cargar al ESP32 DevKit.
5. **Simulación RTL sin hardware (Icarus Verilog):**

   ```powershell
   iverilog -g2005 -o sim_top.vvp fuentes/vivado/sim/tb_gas_alarm_pl.v fuentes/vivado/sim/IOBUF_sim.v fuentes/vivado/rtl/*.v
   vvp sim_top.vvp
   ```

---

## 6. Resultados y Verificación

### 6.1 Verificación Funcional en Simulación RTL (Icarus Verilog)

Se ejecutaron los bancos de pruebas unitarios e integrales ubicados en [`fuentes/vivado/sim/`](fuentes/vivado/sim/), obteniendo **0 errores en todos los casos**:

| Banco de Pruebas | Módulos Verificados | Casos Validados | Resultado |
| :--- | :--- | :---: | :---: |
| [`tb_gas_alarm_pl.v`](fuentes/vivado/sim/tb_gas_alarm_pl.v) | Integración completa (`gas_alarm_pl` + 6 submódulos) | **28 / 28** | `== TODO OK ==` |
| [`tb_dht22_reader.v`](fuentes/vivado/sim/tb_dht22_reader.v) | `dht22_reader.v` (normal, temp. negativa, tolerancias, errores y recuperación) | **7 / 7** | `== TODO OK ==` |
| [`tb_tm1637.v`](fuentes/vivado/sim/tb_tm1637.v) | `tm1637_display.v` (`1234`, `7`, `9999`, `0`, `1050`, saturación `12000→9999`) | **6 / 6** | `== TODO OK ==` |

<details>
<summary><strong>Ver salida completa de la simulación integral (<code>tb_gas_alarm_pl.v</code> — 28/28 OK)</strong></summary>

```text
== Simulacion gas_alarm_pl ==
  OK    DHT22: lectura valida (dht_ok)
  OK    DHT22: humedad = 65,2 %
  OK    DHT22: temperatura = 24,5 C
  OK    Teclado: tecla 5
  OK    Teclado: tecla # (F)
  OK    FSM: NORMAL con gas 0 %
  OK    FSM: PRE con gas 15 %
  OK    FSM: LOCAL tras 5 ms, buzzer intermitente
  OK    LOCAL: BTN0 solo NO atiende
  OK    LOCAL: el codigo solo NO atiende
  OK    LOCAL: codigo + BTN0 -> ATENDIDO
  OK    FSM: ESCALADO con gas 25 %, remote_req
  OK    ESCALADO: BTN0 solo NO calla el buzzer
  OK    ESCALADO: el codigo solo NO calla el buzzer
  OK    ESCALADO: codigo + BTN0 calla el buzzer
  OK    ESCALADO: pasado el silencio vuelve a sonar
  OK    ESCALADO: callar otra vez pide el codigo
  OK    ESCALADO: codigo + BTN0 calla de nuevo
  OK    ESCALADO: si el gas sube 5 puntos, suena ya
  OK    FSM: remote_req baja tras remote_sent
  OK    FSM: ESPERA cuando el gas baja
  OK    Codigo 1111# rechazado
  OK    Codigo 1234# -> NORMAL
  OK    FSM: LOCAL otra vez
  OK    FSM: ESCALADO por tiempo sin atender
  OK    Tecla A sola NO atiende
  OK    Codigo + tecla A = Atendido
  OK    ATENDIDO dura el silencio: vuelve a LOCAL
== TODO OK ==
```

</details>

<details>
<summary><strong>Ver salida de pruebas unitarias (<code>tb_dht22_reader.v</code> y <code>tb_tm1637.v</code>)</strong></summary>

```text
== Prueba unitaria dht22_reader ==
  OK    1. lectura normal: HR 65,2 %, T 24,5 C
  OK    2. temperatura negativa: -10,1 C (bit 15 = 1)
  OK    3. tolerancia de tiempos: 22 us y 75 us
  OK    4. checksum malo: error en S_CHECK, datos sin cambiar
  OK    5. sensor sin respuesta: error en S_REL
  OK    6. trama cortada: error a mitad de los bits
  OK    7. se recupera: HR 58,0 %, T 23,1 C
   lecturas buenas: 4   errores: 3
== TODO OK ==

== Simulacion tm1637_display ==
  OK    1234 -> 06 5b 4f 66
  OK    7 -> 00 00 00 07
  OK    9999 -> 6f 6f 6f 6f
  OK    0 -> 00 00 00 3f
  OK    1050 -> 06 3f 6d 3f
  OK    12000 -> 6f 6f 6f 6f
== TODO OK ==
```

</details>

### 6.2 Calibración Experimental y Validación en Hardware

* **Calibración del sensor MQ-6 en aire limpio:** con fuente real medida $V_C = 4{,}87\text{ V}$, resistencia de carga $R_L = 1000\,\Omega$ y divisor de entrada al XADC $R_{\text{top}} = 34{,}3\text{ k}\Omega$ / $R_{\text{bot}} = 10\text{ k}\Omega$ (garantizando $V_{\text{pin}} \le 1{,}0\text{ V}$ en `JA1`), se obtuvo una resistencia de referencia compensada a $20\,^\circ\text{C}$ y $55\,\%$ HR de **$R_0 = 3606\,\Omega$** (promediando 60 muestras tras `60 s` de precalentamiento).
* **Validación de protocolos físicos:** se comprobó la lectura periódica del DHT22 con *checksum*, el refresco estable sin parpadeos del display TM1637, el antirrebote en teclado y `BTN0`, y la entrega de alertas `ALERTA,<pct>` / `RESTABLECIDO` en el celular vía ESP32 y `ntfy.sh`.

---

## 7. Conclusiones y Trabajo Futuro

### Conclusiones

1. **Partición HW/SW efectiva en Zynq-7000:** delegar los cálculos de punto flotante y el enlace UART/ESP32 al procesador ARM (PS), mientras la FPGA (PL) opera los 6 submódulos de periféricos y la FSM en paralelo a `100 MHz`, permitió lograr temporización precisa al microsegundo y respuesta determinista sin bloqueos.
2. **Robustez frente a fallos y falsas alarmas:** el filtro temporal de `5 s` en `PRE`, la histéresis del `2 %` (`10 %` vs. `< 8 %`), los sincronizadores de doble flip-flop en entradas asíncronas, los *timeouts* de `200 µs` con *checksum* en el DHT22 y la confirmación en dos pasos (`1234#` + `BTN0`) con silencio temporal de `30 s` aseguran confiabilidad operativa.
3. **Cruce limpio entre dominios de velocidad:** empaquetar las señales en 3 registros AXI GPIO de 32 bits con bits *toggle* eliminó la pérdida de pulsos de `10 ns` frente al ciclo de sondeo de `100 ms` en Vitis, y la instanciación explícita de `IOBUF` aseguró el correcto funcionamiento bidireccional en colector abierto dentro del *Block Design*.

### Trabajo Futuro

* Permitir la **actualización dinámica de la contraseña** desde el PS o el teclado sin requerir resíntesis del parámetro `RESET_CODE`.
* Incorporar una **salida de actuación automática (relé)** en `alarm_fsm.v` para cerrar una electroválvula de gas o encender un extractor de aire en estados `LOCAL` y `ESCALADO`.
* Sustituir el sondeo de `100 ms` por **interrupciones (`IRQ`)** hacia el ARM y almacenar la calibración $R_0$ en memoria no volátil.
* Habilitar verificación de **certificados TLS** y autenticación privada en el puente Wi-Fi del ESP32.

---

## 8. Estructura del Repositorio

```text
early_gas_alarm/
├── README.md                                  # Informe principal del proyecto
├── .gitignore                                 # Exclusión de temporales Vivado/Vitis/LaTeX
├── informe_avance_digital2.tex                # Informe técnico de avance en LaTeX
├── docs/                                      # Diagramas del sistema y RTL
│   └── svg/                                   # 7 diagramas vectoriales (sistema, RTL, FSM, PS)
│       ├── 00_arquitectura_general_sistema.svg
│       ├── 01_arquitectura_bloques_rtl.svg
│       ├── 02_fsm_alarma.svg
│       ├── 03_protocolos_dht22_tm1637.svg
│       ├── 04_teclado_codigo_boton.svg
│       ├── 05_registros_axi_iobuf.svg
│       └── 06_flujo_ps_esp32.svg
├── early_gas_alarm/                           # Proyecto completo de Vivado 2025.2 (.xpr + .bd + IPs)
│   ├── early_gas_alarm.xpr
│   └── early_gas_alarm.srcs/
└── fuentes/                                   # Código fuente final organizado por plataforma
    ├── vivado/
    │   ├── rtl/                               # 7 módulos Verilog finales (gas_alarm_pl, alarm_fsm, etc.)
    │   ├── constraints/                       # gas_alarm_zybo_z7_10.xdc
    │   ├── bd/                                # Scripts TCL de reconstrucción del Block Design
    │   └── sim/                               # Bancos de prueba Icarus Verilog y vistas GTKWave
    ├── vitis/
    │   ├── main_final.c                       # Firmware final del procesador ARM (PS)
    │   └── pruebas/                           # Calibración R0, modo simulación y prueba UART
    ├── esp32/
    │   └── esp32_gas_alarm/
    │       └── esp32_gas_alarm.ino            # Firmware Wi-Fi / ntfy.sh para ESP32
    └── prueba_dht22_sola/                     # Prueba aislada de validación del sensor DHT22
```
