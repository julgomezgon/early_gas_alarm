# Sistema Digital en FPGA para la Alerta Temprana y Notificación Remota ante Acumulación de Gas

**Proyecto Final — Electrónica Digital II (2026-2)**

**Integrantes:**
* Cristian Norbey Hernández Gualteros
* Milton Nicolas Rincón Caicedo
* Julian David Gomez Gonzalez

---

## Descripción del Proyecto

Este repositorio contiene el diseño e implementación sobre la placa **Digilent Zybo Z7-10** (SoC **Xilinx Zynq-7000** `xc7z010clg400-1`) de un sistema de alerta temprana ante fugas de gas combustible en viviendas.

A diferencia de los detectores domésticos convencionales —que únicamente emiten una alarma sonora local y resultan ineficaces cuando la vivienda se encuentra vacía o los ocupantes no pueden reaccionar—, el sistema implementa una **alarma escalonada con delegación de aviso remoto por Wi-Fi (ESP32)** y **restablecimiento condicionado por código en teclado matricial**:

1. **Detección y visualización en vivo:** Adquiere la señal analógica del sensor de gas **MQ-6** mediante el convertidor interno **XADC** (`Vaux14`) y lee cada `2 s` la temperatura y humedad relativa con un sensor **DHT22** para compensar la medición. El nivel calculado se muestra en tiempo real en un display de 4 dígitos **TM1637**.
2. **Alarma local con filtro temporal:** Si la concentración alcanza el **10 % del LIE** (`TH_LOCAL = 10`), entra en pre-alarma (`PRE`, LED ámbar parpadeando) durante `5 s` para descartar picos pasajeros. Si el gas persiste, activa la alarma `LOCAL` (buzzer + LED ámbar fijo) e inicia una ventana de `60 s` para que un ocupante presione el botón **Atendido** (`BTN0` o tecla `A`).
3. **Escalamiento remoto a un tercero:** Si transcurren los `60 s` sin atención local, o si la concentración alcanza el **20 % del LIE** (`TH_REMOTE = 20`), el sistema pasa a `ESCALADO` (LED rojo + buzzer) y solicita al procesador ARM enviar una alerta por **UART** hacia el módulo **ESP32** para notificar por Wi-Fi a portería, un familiar o un vecino.
4. **Restablecimiento por código:** Cuando el nivel de gas desciende por debajo del umbral con histéresis (`< 8 % del LIE`), el sistema pasa al estado `ESPERA` y exige digitar el código `1234#` en el teclado matricial para regresar a `NORMAL` (LED verde).

---

## Estructura del Repositorio

```text
early_gas_alarm/
├── README.md                            # Documentación general del repositorio
├── informe_avance_digital2.tex          # Informe técnico de avance en LaTeX
└── early_gas_alarm/                     # Proyecto de hardware en Vivado 2025.2
    ├── early_gas_alarm.xpr              # Archivo principal del proyecto Vivado
    ├── archive_project_summary.txt      # Resumen de configuración del proyecto
    └── early_gas_alarm.srcs/
        ├── sources_1/
        │   ├── bd/gas_alarm_blocks/     # Block Design Zynq-7000 (PS + AXI + PL)
        │   └── imports/Codigo Total Proyecto/
        │       ├── gas_alarm_pl.v       # Módulo Top de la lógica programable (PL)
        │       ├── alarm_fsm.v          # Máquina de estados de la alarma escalonada
        │       ├── dht22_reader.v       # Lector en hardware del sensor DHT22 (1-Wire)
        │       ├── keypad_scanner.v     # Barrido y antirrebote de teclado matricial
        │       ├── code_checker.v       # Verificador de código de restablecimiento (1234#)
        │       ├── button_pulse.v       # Sincronizador y antirrebote del pulsador BTN0
        │       └── tm1637_display.v     # Controlador serial del display 7 segmentos TM1637
        └── constrs_1/
            └── imports/Codigo Total Proyecto/
                └── gas_alarm_zybo_z7_10.xdc  # Asignación física de pines en la Zybo Z7-10
```

---

## Módulos Desarrollados en Verilog (PL)

Todos los controladores de periféricos digitales y la lógica de decisión temporal operan de forma síncrona con el reloj `FCLK_CLK0 = 100 MHz` suministrado por el bloque Zynq PS7:

| Archivo | Módulo | Función Principal |
| :--- | :--- | :--- |
| [`gas_alarm_pl.v`](early_gas_alarm/early_gas_alarm.srcs/sources_1/imports/Codigo%20Total%20Proyecto/gas_alarm_pl.v) | `gas_alarm_pl` | Módulo Top de la lógica programable. Interconecta todos los periféricos, instancia las primitivas tri-estado `IOBUF` para las líneas bidireccionales (`dht_data` y `tm_dio`) y expone los registros `to_ps_0`, `to_ps_1` y `from_ps` hacia los bloques AXI GPIO. |
| [`alarm_fsm.v`](early_gas_alarm/early_gas_alarm.srcs/sources_1/imports/Codigo%20Total%20Proyecto/alarm_fsm.v) | `alarm_fsm` | Máquina de estados finitos de 6 estados (`NORMAL`, `PRE`, `LOCAL`, `ATENDIDO`, `ESCALADO`, `ESPERA`) con base de tiempo de `1 ms`, parpadeo de `2 Hz`, umbrales configurables e histéresis del `2 %`. |
| [`dht22_reader.v`](early_gas_alarm/early_gas_alarm.srcs/sources_1/imports/Codigo%20Total%20Proyecto/dht22_reader.v) | `dht22_reader` | Controlador de 8 estados para el protocolo de un hilo del sensor DHT22/AM2302. Realiza una lectura cada `2 s`, mide el ancho en microsegundos de los 40 bits de datos y valida el byte de *checksum*. |
| [`keypad_scanner.v`](early_gas_alarm/early_gas_alarm.srcs/sources_1/imports/Codigo%20Total%20Proyecto/keypad_scanner.v) | `keypad_scanner` | Escáner de teclado matricial (`1 ms` por fila) con sincronizador de doble flip-flop y filtro antirrebote de 4 barridos consecutivos estables (`~16 ms`). |
| [`code_checker.v`](early_gas_alarm/early_gas_alarm.srcs/sources_1/imports/Codigo%20Total%20Proyecto/code_checker.v) | `code_checker` | Registro de desplazamiento de 4 dígitos BCD que valida la clave de seguridad (`1234#`) para desbloquear el estado `ESPERA` y permite borrar con `*`. |
| [`button_pulse.v`](early_gas_alarm/early_gas_alarm.srcs/sources_1/imports/Codigo%20Total%20Proyecto/button_pulse.v) | `button_pulse` | Sincronizador y filtro antirrebote (`20 ms`) para el pulsador `BTN0` de la placa, generando un pulso limpio de 1 ciclo de reloj. |
| [`tm1637_display.v`](early_gas_alarm/early_gas_alarm.srcs/sources_1/imports/Codigo%20Total%20Proyecto/tm1637_display.v) | `tm1637_display` | Conversor binario a BCD mediante algoritmo *Double Dabble* (`0–9999`), supresión de ceros a la izquierda y transmisor serial de 2 hilos a `100 kHz` con refresco cada `50 ms`. |

---

## Arquitectura SoC (Block Design `gas_alarm_blocks.bd`)

El diseño de bloques conecta el sistema de procesamiento ARM (**PS**) con la lógica programable (**PL**) a través de una matriz `AXI SmartConnect`:

* **`processing_system7_0`**: Procesador ARM Cortex-A9 de la Zybo Z7-10.
* **`xadc_wiz_0` (`0x43C0_0000`)**: Convertidor analógico-digital interno configurado para leer el canal diferencial auxiliar `Vaux14` (conectado a la salida analógica del sensor MQ-6 acondicionada a máx. `1.0 V`).
* **`axi_gpio_0` (`0x4120_0000`)**: Dos canales de entrada de 32 bits (`to_ps_0` y `to_ps_1`) para leer desde la PL la humedad, temperatura, estado de la FSM, petición `remote_req`, última tecla y *toggles* de eventos.
* **`axi_gpio_1` (`0x4121_0000`)**: Canal de salida de 32 bits (`from_ps`) para escribir hacia la PL el porcentaje del LIE compensado (`pct_lie[7:0]`), la confirmación `remote_sent` (`bit 8`) y el valor del display (`disp_value[29:16]`).
* **`axi_uartlite_0` (`0x42C0_0000`)**: Interfaz UART en hardware conectada al Pmod JE para transmitir alertas al módulo Wi-Fi **ESP32**.

---

## Asignación de Pines en la Zybo Z7-10 (`gas_alarm_zybo_z7_10.xdc`)

| Periférico | Puerto Verilog | Conector Zybo Z7-10 | Pines FPGA | Configuración |
| :--- | :--- | :--- | :--- | :--- |
| **Sensor MQ-6 (+)** | `Vaux14_v_p` | Pmod JA1 | `N15` | Entrada analógica XADC (máx. `1.0 V`) |
| **Sensor MQ-6 (–)** | `Vaux14_v_n` | Pmod JA7 | `N16` | Referencia analógica (GND) |
| **Teclado Filas 0–3** | `kp_row[0:3]` | Pmod JC1–JC4 | `V15, W15, T11, T10` | `LVCMOS33` (Salidas activas en bajo) |
| **Teclado Columnas 0–3** | `kp_col[0:3]` | Pmod JC7–JC10 | `W14, Y14, T12, U12` | `LVCMOS33` + `PULLUP true` |
| **Sensor DHT22** | `dht_data` | Pmod JD1 | `T14` | `LVCMOS33` + `PULLUP true` (`IOBUF`) |
| **Buzzer** | `buzzer` | Pmod JD2 | `T15` | `LVCMOS33` (hacia base de transistor NPN) |
| **LEDs (Verde, Ámbar, Rojo)** | `led_green/amber/red` | Pmod JD3, JD4, JD7 | `P14, R14, U14` | `LVCMOS33` |
| **Display TM1637** | `tm_clk`, `tm_dio` | Pmod JD8, JD9 | `U15, V17` | `LVCMOS33` (`PULLUP true` en `tm_dio`) |
| **Módulo Wi-Fi ESP32** | `UART_0_txd`, `UART_0_rxd` | Pmod JE1, JE2 | `V12, W16` | `LVCMOS33` (Cruzar TX/RX con ESP32) |
| **Botón Atendido** | `btn_atendido` | Integrado `BTN0` | `K18` | `LVCMOS33` |

---

## Instrucciones para Abrir y Sintetizar el Proyecto en Vivado

1. **Clonar en una ruta corta en Windows:**  
   Para evitar el límite de 260 caracteres de ruta en Windows al sintetizar los bloques IP de Xilinx (`xadc_wiz_0`), clona el repositorio cerca de la raíz del disco:
   ```powershell
   git clone https://github.com/julgomezgon/early_gas_alarm.git C:\early_gas_alarm
   ```
2. **Abrir el proyecto en Vivado 2025.2:**  
   Abre `C:\early_gas_alarm\early_gas_alarm\early_gas_alarm.xpr`.
3. **Regenerar el Wrapper del Block Design y generar el Bitstream:**  
   * En el panel *Sources*, despliega `gas_alarm_blocks.bd`, haz clic derecho y selecciona **Create HDL Wrapper...** (*Let Vivado manage wrapper and auto-update*).
   * Haz clic en **Generate Bitstream** y luego exporta el hardware con **File → Export → Export Hardware (Include bitstream)** para obtener el archivo `.xsa`.
