# Documentación Técnica y Guía de Exposición — Código RTL (`fuentes/vivado/rtl`)

> **Proyecto:** Alarma Temprana de Gas (Butano / GLP · sensor MQ-6 + DHT22 + ESP32) en **Digilent Zybo Z7-10 (Zynq-7000)**.  
> **Alcance:** Los 7 módulos Verilog sintetizables de la lógica programable (**PL**) ubicados en `fuentes/vivado/rtl/`.  
> **Archivos visuales acompañantes:**
> - Visor interactivo (con descarga en PNG HD y SVG sin internet): [`diagramas_rtl.html`](diagramas_rtl.html)
> - Diagramas vectoriales individuales para PowerPoint / Word / LaTeX:
>   - [`svg/01_arquitectura_bloques_rtl.svg`](svg/01_arquitectura_bloques_rtl.svg) (`gas_alarm_pl.v`)
>   - [`svg/02_fsm_alarma.svg`](svg/02_fsm_alarma.svg) (`alarm_fsm.v`)
>   - [`svg/03_protocolos_dht22_tm1637.svg`](svg/03_protocolos_dht22_tm1637.svg) (`dht22_reader.v` y `tm1637_display.v`)
>   - [`svg/04_teclado_codigo_boton.svg`](svg/04_teclado_codigo_boton.svg) (`button_pulse.v`, `keypad_scanner.v` y `code_checker.v`)
> - Archivo editable nativo de draw.io (4 pestañas): [`diagramas_rtl.drawio`](diagramas_rtl.drawio)

---

## 1. Visión General: Frontera PS ↔ PL y Por Qué Esta Diagramación

En la arquitectura híbrida del Zynq-7000, el sistema se divide limpiamente según lo que mejor hace cada dominio:

| Dominio | Qué ejecuta | Por qué se asigna ahí |
| :--- | :--- | :--- |
| **PS — Procesador ARM (`main_final.c`)** | Lee el sensor analógico **MQ-6** por XADC (`JA1`), compensa $R_s/R_0$ con $T$ y $HR$ (interpolación bilineal + `powf()`), calcula `ppm` y `% LIE`, y envía alertas por UART (`JE1–JE2`) al **ESP32**. | Aritmética en punto flotante, tablas de calibración y manejo de texto/comunicación serie de alto nivel. |
| **PL — FPGA (`fuentes/vivado/rtl/`)** | Atiende los periféricos en **tiempo real determinista** (teclado, botón, DHT22, display TM1637, LEDs y buzzer) y ejecuta la **máquina de estados de seguridad** de la alarma a **100 MHz**. | Operación paralela continua, temporización precisa en microsegundos/milisegundos y respuesta garantizada sin bloqueos de software. |

> **Nota metodológica (útil para informe y defensa):** No se utilizan flujogramas secuenciales tradicionales para describir el código RTL porque en hardware **los 6 submódulos operan en paralelo en cada flanco de reloj de 100 MHz**. En su lugar, el diseño completo (1 279 líneas en 7 archivos) se explica con **3 diagramas complementarios y de baja densidad**:
> 1. **Diagrama de Bloques RTL** (`gas_alarm_pl.v`) — vista estructural de todos los módulos, pines y buses AXI GPIO.
> 2. **Diagrama de Estados FSM** (`alarm_fsm.v`) — vista funcional del corazón de la alarma (6 estados).
> 3. **Diagrama de Fases y Tramas** (`dht22_reader.v` + `tm1637_display.v`) — vista compacta de los dos protocolos serie sin saturar con sus 8 y 12 sub-estados internos de reloj.

---

## 2. Diagrama 1 — Arquitectura de Bloques RTL (`gas_alarm_pl.v`)

El módulo superior `gas_alarm_pl.v` (292 líneas) no implementa un algoritmo secuencial, sino que **interconecta los 6 submódulos**, expone los pines físicos declarados en `gas_alarm_zybo_z7_10.xdc` y crea el puente de registros hacia el ARM mediante **3 buses AXI GPIO de 32 bits**.

![Arquitectura de Bloques RTL](svg/01_arquitectura_bloques_rtl.svg)

```mermaid
flowchart LR
    subgraph EXT_IN["Pines fisicos de entrada (Zybo Z7-10)"]
        KP_PINS["Teclado 4x3 / 4x4 (Pmod JC1-4, JC7-10)"]
        BTN_PIN["Boton Atendido (BTN0 - K18)"]
        DHT_PIN["Sensor DHT22 (Pmod JD1 - inout)"]
    end

    subgraph PL["gas_alarm_pl.v (100 MHz, rst_n activo en bajo)"]
        U_KP["keypad_scanner.v (barrido 4 ms + antirrebote)"]
        U_CODE["code_checker.v (secuencia 1234# / *)"]
        U_BTN["button_pulse.v (2-FF + antirrebote 20 ms)"]
        U_DHT["dht22_reader.v (1-wire cada 2 s + checksum)"]
        U_FSM["alarm_fsm.v (FSM 6 estados + timers)"]
        U_DISP["tm1637_display.v (BCD + 3 tramas cada 50 ms)"]
        TOG["Registros toggle y empaquetado PS"]
    end

    subgraph PS["Procesador ARM (PS via AXI GPIO)"]
        BUS_TO0["to_ps_0 (32b): humidity, temperature"]
        BUS_TO1["to_ps_1 (32b): state, remote_req, dht_ok, toggles"]
        BUS_FROM["from_ps (32b): pct_lie, remote_sent, disp_value"]
    end

    subgraph EXT_OUT["Pines fisicos de salida"]
        ACT["Buzzer JD2 + LEDs JD3, JD4, JD7"]
        TM_PINS["Display TM1637 (JD8 CLK, JD9 DIO)"]
    end

    KP_PINS <--> U_KP
    U_KP -->|"key_code, key_valid"| U_CODE
    U_KP -->|"key_code, key_valid"| TOG
    BTN_PIN --> U_BTN
    U_CODE -->|"code_ok"| U_FSM
    U_CODE -->|"code_err"| TOG
    U_BTN -->|"attended"| U_FSM

    DHT_PIN <-->|"via IOBUF"| U_DHT
    U_DHT -->|"humidity, temperature"| BUS_TO0
    U_DHT -->|"dht_ok, dht_new"| TOG

    BUS_FROM -->|"pct_lie, remote_sent"| U_FSM
    BUS_FROM -->|"disp_value"| U_DISP

    U_FSM -->|"state, remote_req"| TOG
    TOG --> BUS_TO1
    U_FSM --> ACT
    U_DISP -->|"via IOBUF"| TM_PINS
```

### 2.1 Mapa de Registros AXI GPIO (`PL ↔ PS`)

| Bus (32 bits) | Dirección / Canal Vivado | Campo (bits) | Señal | Descripción |
| :--- | :--- | :---: | :--- | :--- |
| **`to_ps_0`** | PL → PS (`AXI GPIO 0`, ch. 1) | `[31:16]` | `humidity` | Humedad relativa cruda `HR × 10` (ej. `652` = 65,2 %). |
| | | `[15:0]` | `temperature` | Temperatura cruda `T × 10`; bit 15 = signo (`1` negativo). |
| **`to_ps_1`** | PL → PS (`AXI GPIO 0`, ch. 2) | `[2:0]` | `state` | Estado FSM: `0` NORMAL, `1` PRE, `2` LOCAL, `3` ATENDIDO, `4` ESCALADO, `5` ESPERA. |
| | | `[3]` | `remote_req` | `1` solicita al ARM enviar alerta remota al ESP32. |
| | | `[4]` | `dht_ok` | `1` si la última lectura del DHT22 pasó el checksum. |
| | | `[5]` | `dht_toggle` | Invierte su valor cada vez que llega una lectura DHT22 válida. |
| | | `[11:8]` | `last_key` | Última tecla pulsada (`0–9`, `A–D`, `E='*'`, `F='#'`). |
| | | `[12]` | `key_toggle` | Invierte su valor en cada pulsación nueva del teclado. |
| | | `[13]` | `err_toggle` | Invierte su valor al ingresar un código incorrecto. |
| **`from_ps`** | PS → PL (`AXI GPIO 1`, sal.) | `[7:0]` | `pct_lie` | Porcentaje del LIE compensado (`0–255`). |
| | | `[8]` | `remote_sent` | Confirmación del ARM tras notificar al ESP32 (luego regresa a `0`). |
| | | `[29:16]` | `disp_value` | Valor numérico (`0–9999`) a mostrar en el display TM1637. |

### 2.2 Dos Decisiones Clave de Ingeniería en `gas_alarm_pl.v`

1. **Conversión de pulsos a *toggles* (`key_toggle`, `err_toggle`, `dht_toggle`):** Los eventos internos en la FPGA duran **1 ciclo de reloj (10 ns)**, mientras que el programa del ARM consulta el AXI GPIO cada **~100 ms**. Si se enviara el pulso crudo, el procesador casi siempre lo perdería; al invertir un bit de estado (*toggle*), el ARM detecta cualquier evento nuevo comparando el bit actual contra el de la lectura anterior.
2. **Primitivas `IOBUF` explícitas de Xilinx (`u_dht_iobuf`, `u_tm_dio_iobuf`):** Tanto el DHT22 como el pin `DIO` del TM1637 operan en **colector abierto** (la FPGA solo baja la línea a `0` o la suelta en alta impedancia para que suba por resistencia *pull-up*). Dentro de un módulo agregado al *Block Design* de Vivado, asignar `1'bz` mediante `assign` no infería correctamente el buffer tri-estado; instanciar `IOBUF` con `I = 1'b0` y `T = ~oe` garantiza el comportamiento físico correcto.

---

## 3. Diagrama 2 — Máquina de Estados de la Alarma (`alarm_fsm.v`)

El módulo `alarm_fsm.v` (234 líneas) concentra toda la lógica de seguridad y escalamiento de alertas. Utiliza un divisor de reloj interno (`ms_div`) para generar un pulso de `1 ms`, un oscilador `blink` de **2 Hz** (250 ms encendido / 250 ms apagado) y tres comparadores de gas con **histéresis**.

![Máquina de Estados FSM](svg/02_fsm_alarma.svg)

```mermaid
stateDiagram-v2
    [*] --> NORMAL: !rst_n
    NORMAL: 0 NORMAL - LED verde fijo
    PRE: 1 PRE - LED ambar parpadeo 2 Hz
    LOCAL: 2 LOCAL - Ambar fijo + buzzer 2 Hz
    ATENDIDO: 3 ATENDIDO - Ambar fijo, silencio 30 s
    ESCALADO: 4 ESCALADO - Rojo fijo + buzzer + remote_req
    ESPERA: 5 ESPERA - Ambar parpadeo, exige 1234#

    NORMAL --> PRE: gas >= 10% LIE
    PRE --> NORMAL: gas < 10% antes de 5 s
    PRE --> LOCAL: t >= 5 s (gas >= 10%)

    LOCAL --> ATENDIDO: 1234# y luego BTN0 o tecla A
    LOCAL --> ESCALADO: gas >= 20% o t >= 60 s
    LOCAL --> ESPERA: gas < 8% LIE

    ATENDIDO --> LOCAL: t >= 30 s (gas sigue >= 8%)
    ATENDIDO --> ESCALADO: gas >= 20% LIE
    ATENDIDO --> ESPERA: gas < 8% LIE

    ESCALADO --> ESCALADO: remote_sent -> acked=1 / 1234#+BTN0 -> silencio 30 s o +5%
    ESCALADO --> ESPERA: gas < 8% LIE

    ESPERA --> NORMAL: code_ok (1234#)
    ESPERA --> PRE: gas >= 10% LIE
```

### 3.1 Tabla de Estados y Salidas Combinacionales

| Código | Estado | Condición / Propósito | `led_green` | `led_amber` | `led_red` | `buzzer` | `remote_req` |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `0` | **`NORMAL`** | Nivel seguro de gas. | Fijo (`1`) | `0` | `0` | `0` | `0` |
| `1` | **`PRE`** | Gas ≥ 10 % LIE; espera `5 s` para descartar picos breves. | `0` | Parpadeo 2 Hz | `0` | `0` | `0` |
| `2` | **`LOCAL`** | Alarma confirmada; espera atención (`60 s`) o escalamiento (≥ 20 %). | `0` | Fijo (`1`) | `0` | Intermitente 2 Hz | `0` |
| `3` | **`ATENDIDO`** | Silencio temporal (`30 s`) tras `1234#` + `BTN0`/`A`. | `0` | Fijo (`1`) | `0` | `0` | `0` |
| `4` | **`ESCALADO`** | Emergencia / sin atención; notifica al celular vía ARM/ESP32. | `0` | `0` | Fijo (`1`) | Continuo (`~silenced`) | `~acked` |
| `5` | **`ESPERA`** | Gas descendió (< 8 %); exige código `1234#` para rearme manual. | `0` | Parpadeo 2 Hz | `0` | `0` | `0` |

### 3.2 Mecanismos de Seguridad Implementados

- **Histéresis de 2 % (`TH_LOCAL = 10`, `HYST = 2`):** La alarma se activa a partir de `10 % LIE` (`gas_hi`), pero solo considera que el gas bajó por debajo de `8 % LIE` (`gas_lo`). Entre `8 %` y `9 %` existe una zona muerta que evita oscilaciones repetitivas por ruido del sensor.
- **Protección en dos pasos contra silenciamiento accidental:** Tanto en `LOCAL` como en `ESCALADO`, presionar `BTN0` (o tecla `'A'`) por sí solo **no tiene efecto**. Primero debe validarse el código `1234#` (`code_valid <= 1`) y después oprimir `BTN0`/`A`.
- **Silencio estrictamente temporal (`T_SIL_MS = 30 s`, `SIL_RISE = 5`):** Silenciar nunca desactiva permanentemente la protección:
  - En `ATENDIDO`, tras `30 s` con gas alto regresa a `LOCAL` y exige el código de nuevo.
  - En `ESCALADO`, el buzzer vuelve a sonar a los `30 s` **o antes si el gas sube `5` puntos porcentuales** respecto al nivel registrado al silenciar (`pct_sil`), manteniendo siempre encendido el LED rojo.
- **Rearme obligatorio en `ESPERA`:** Aunque la fuga cese, el sistema no retorna automáticamente a `NORMAL`; queda en `ESPERA` parpadeando hasta que un operador confirme con `1234#`, dejando evidencia visual de que ocurrió un evento.

---

## 4. Diagrama 3 — Protocolos Serie en Hardware (`dht22_reader.v` y `tm1637_display.v`)

En lugar de exponer dos máquinas de estados de bajo nivel (8 estados en el DHT22 y 12 estados en el TM1637), resulta mucho más claro describir ambos drivers mediante sus **fases de protocolo y estructura de tramas**:

![Protocolos Serie DHT22 y TM1637](svg/03_protocolos_dht22_tm1637.svg)

```mermaid
flowchart LR
    subgraph DHT["dht22_reader.v (1-Wire cada 2 s · timeout 200 us)"]
        D1["1. Inicio FPGA: baja 2 ms y suelta"] --> D2["2. Respuesta DHT22: 80 us bajo + 80 us alto"]
        D2 --> D3["3. 40 bits: 50 us bajo + alto (<=48 us: 0 / >48 us: 1)"]
        D3 --> D4["4. Checksum 8b -> publica HR y Temp"]
    end

    subgraph TM["tm1637_display.v (2-Hilos 100 kHz · cada 50 ms)"]
        T1["value (0-9999) -> BCD (Double Dabble) -> 7-seg sin ceros izq."] --> T2["Trama 0: START + 0x40 + ACK + STOP"]
        T2 --> T3["Trama 1: START + 0xC0 + seg3..seg0 + STOP"]
        T3 --> T4["Trama 2: START + (0x88|brillo) + ACK + STOP"]
    end
```

---

## 5. Diagrama 4 — Módulos de Entrada y Validación (`button_pulse.v`, `keypad_scanner.v` y `code_checker.v`)

Con este cuarto diagrama quedan representados visualmente **los 7 archivos `.v`** de la carpeta `fuentes/vivado/rtl/`:

![Módulos de Entrada: Botón, Teclado y Código](svg/04_teclado_codigo_boton.svg)

| Módulo (`fuentes/vivado/rtl/`) | Líneas | Rol funcional | Técnica de diseño hardware clave | Entradas → Salidas principales |
| :--- | :---: | :--- | :--- | :--- |
| [`button_pulse.v`](../fuentes/vivado/rtl/button_pulse.v) | 61 | Acondiciona el pulsador físico `BTN0` de la Zybo. | Sincronizador de **2 flip-flops** (evita metaestabilidad) + filtro antirrebote de **20 ms** + detector de flanco de subida. | `btn` → `pulse` (1 ciclo) |
| [`keypad_scanner.v`](../fuentes/vivado/rtl/keypad_scanner.v) | 147 | Escanea el teclado matricial y entrega una tecla limpia por pulsación. | Activa 1 fila en bajo cada **1 ms** (barrido completo `4 ms`), sincroniza `col[3:0]` (2-FF), exige **4 barridos idénticos** (~16–20 ms) y dispara solo en transición desde reposo (`stable == 0`). | `kp_col[3:0]` ↔ `kp_row[3:0]` → `key_code[3:0]`, `key_valid` |
| [`code_checker.v`](../fuentes/vivado/rtl/code_checker.v) | 79 | Verifica la clave de seguridad (`1234#`). | Registro de desplazamiento de 4 nibbles (`digits[15:0]`) + contador saturado en 5 (rechaza códigos de más de 4 dígitos). `*` borra, `#` valida, `A–D` se ignoran. | `key_code`, `key_valid` → `code_ok`, `code_err` |
| [`dht22_reader.v`](../fuentes/vivado/rtl/dht22_reader.v) | 205 | Lee humedad y temperatura cada `2 s` por protocolo 1-wire. | Tick de `1 µs`, sincronizador 2-FF con detector `rise`/`fall`, FSM de 8 estados, discriminación de bit por ancho de pulso (`> 48 µs`), timeout de `200 µs` y validación por **checksum** de 8 bits. | `data_i` ↔ `data_oe` → `humidity[15:0]`, `temperature[15:0]`, `data_ok`, `new_data` |
| [`tm1637_display.v`](../fuentes/vivado/rtl/tm1637_display.v) | 261 | Muestra un entero `0–9999` en el display de 4 dígitos cada `50 ms`. | Conversor binario→BCD (**Double Dabble**), tabla 7 segmentos con supresión de ceros a la izquierda y FSM de 12 pasos a `100 kHz` que cambia `DIO` solo cuando `CLK=0` (evita falsos `START`/`STOP`). | `value[13:0]` → `tm_clk`, `dio_low` |

*(Nota física del `.xdc`: el montaje usa un teclado 4×3 en Pmod JC dejando `kp_col[3]` en `JC10` con pull-up interno en `1`, aunque `keypad_scanner.v` soporta la matriz 4×4 completa).*

---

## 6. Parámetros Configurables Principales

| Parámetro | Módulo | Valor por defecto | Significado |
| :--- | :--- | :---: | :--- |
| `CLK_HZ` | Todos (vía `gas_alarm_pl`) | `100_000_000` | Frecuencia del reloj `FCLK_CLK0` (100 MHz). |
| `RESET_CODE` | `gas_alarm_pl` / `code_checker` | `16'h1234` | Clave de 4 dígitos BCD (`1 2 3 4 #`). |
| `TH_LOCAL` / `HYST` | `gas_alarm_pl` / `alarm_fsm` | `10` / `2` | Umbral alarma local (10 % LIE) e histéresis (salida < 8 %). |
| `TH_REMOTE` | `gas_alarm_pl` / `alarm_fsm` | `20` | Umbral de escalamiento inmediato (20 % LIE). |
| `T_PRE_MS` / `T_ACK_MS` | `gas_alarm_pl` / `alarm_fsm` | `5_000` / `60_000` | Retardo anti-picos (5 s) y ventana de atención local (60 s). |
| `T_SIL_MS` / `SIL_RISE` | `alarm_fsm` | `30_000` / `5` | Duración máxima del silencio (30 s) y reactivación por subida (+5 % LIE). |
| `DEBOUNCE_MS` / `STABLE_SCAN` | `button_pulse` / `keypad_scanner` | `20` / `4` | Antirrebote del botón (20 ms) y del teclado (4 barridos ≈ 16–20 ms). |
| `DHT_PERIOD_MS` / `BIT1_US` / `TIMEOUT_US` | `dht22_reader` | `2000` / `48` / `200` | Periodo de lectura (2 s), umbral de bit `1` (48 µs) y aborto por timeout (200 µs). |
| `BIT_HZ` / `REFRESH_MS` / `BRILLO` | `tm1637_display` | `100_000` / `50` / `7` | Reloj serie (100 kHz), refresco (50 ms) y brillo máximo (7/7). |

---

## 7. Guion Corto de Exposición Oral (3 a 4 minutos)

Ideal para repartir en **3 diapositivas** usando los 3 archivos SVG:

### Diapositiva 1 — *Arquitectura RTL* (`01_arquitectura_bloques_rtl.svg` · ~1 min)
> *"En la FPGA (PL) implementamos 7 archivos Verilog organizados alrededor del módulo superior `gas_alarm_pl.v`, operando en paralelo a 100 MHz. Dividimos el sistema según la fortaleza de cada lado del Zynq: el procesador ARM realiza el cálculo en punto flotante del sensor MQ-6 y la comunicación con el ESP32, mientras que la FPGA gestiona en tiempo real los periféricos y la seguridad de la alarma.*  
> *A la izquierda entran el teclado matricial, el botón `BTN0` y el sensor `DHT22`, cada uno con sincronización de 2 flip-flops y antirrebote. En el centro está la máquina de estados `alarm_fsm`, y a la derecha los actuadores y el display `TM1637`. Destacan dos soluciones de hardware: instanciamos `IOBUF` explícitos para el bus de colector abierto del DHT22 y el TM1637, y convertimos los pulsos de 10 ns en bits toggle dentro de `to_ps_1` para que el ARM no pierda eventos al muestrear cada 100 ms."*

### Diapositiva 2 — *Lógica de Seguridad* (`02_fsm_alarma.svg` · ~1 min 30 s)
> *"El núcleo de decisión es `alarm_fsm.v`, una máquina de 6 estados. En `NORMAL` solo enciende el LED verde. Si el gas alcanza el 10 % del LIE pasa a `PRE` durante 5 segundos para descartar falsos picos; si persiste, entra en `LOCAL` activando el buzzer intermitente y un temporizador de 60 segundos.*  
> *Para evitar que alguien —por ejemplo un niño— silencie la alarma por error, implementamos confirmación en dos pasos: primero se digita `1234#` en `code_checker` y luego se oprime `BTN0` para pasar a `ATENDIDO`. Este silencio dura máximo 30 segundos: si el gas sigue alto vuelve a sonar, y si supera el 20 % LIE o vencen los 60 segundos, escala a `ESCALADO`, encendiendo el LED rojo y levantando `remote_req` para que el ARM avise al celular por el ESP32.*  
> *Gracias a una histéresis de 2 %, solo cuando el gas cae por debajo del 8 % pasa a `ESPERA`, donde exige obligatoriamente el código `1234#` para volver a `NORMAL`."*

### Diapositiva 3 — *Drivers de Protocolos y Soporte* (`03_protocolos_dht22_tm1637.svg` · ~1 min)
> *"Finalmente, para no depender de librerías bloqueantes en el procesador, implementamos en hardware los dos protocolos serie.*  
> *En `dht22_reader.v`, cada 2 segundos la FPGA baja la línea 2 ms, recibe la respuesta de 80/80 µs del sensor, mide el ancho del pulso alto de 40 bits usando 48 µs como umbral entre 0 y 1, y valida el checksum de 8 bits con protección por timeout de 200 µs antes de enviar temperatura y humedad por `to_ps_0`.*  
> *Por su parte, `tm1637_display.v` toma el valor desde `from_ps`, lo convierte de binario a BCD con Double Dabble, suprime ceros a la izquierda y envía cada 50 ms las 3 tramas serie (`0x40`, `0xC0 + 4 dígitos` y brillo) cambiando `DIO` únicamente con `CLK` en bajo para garantizar una comunicación libre de fallos."*
