# Estándar mecánico e interfaz de placas Astra I

**Estado:** borrador documental basado en el plano y esquemáticos disponibles
**Ámbito:** OBC y placas hijas del sistema modular Astra I

## 1. Propósito

Este documento registra la envolvente mecánica común y la interfaz eléctrica de expansión indicada para las placas Astra I. La intención del estándar es que la OBC y las placas hijas puedan montarse en la misma estructura y conectarse mediante los conectores perimetrales del bus.

## 2. Estándar mecánico

- Dimensiones nominales de la placa: **90 × 90 mm**.
- Sujeción: **4 orificios de diámetro 3,2 mm**.
- El plano muestra los centros de los orificios simétricos, a **17 mm de los bordes adyacentes**. Tomando como referencia la esquina inferior izquierda de una placa de 90 × 90 mm, las posiciones resultantes son (17, 17), (73, 17), (17, 73) y (73, 73) mm.
- OBC y placas hijas comparten esta envolvente mecánica.
- El plano representa conectores de dos hileras distribuidos alrededor del perímetro; sus cuatro tramos son simétricos. Consultar el archivo CAD fuente para dimensiones y ubicación exactas de cada huella.

El plano suministrado está disponible en [planoEstandarPlacas.dwg](planoEstandarPlacas.dwg); se conserva también su respaldo [planoEstandarPlacas.bak](planoEstandarPlacas.bak). Las posiciones indicadas arriba se transcriben de las cotas del plano y deben confirmarse contra el DWG antes de liberar una nueva PCB.

## 3. Bus de expansión

La interfaz representada usa un conector de **2 × 25 contactos**, identificado como `JX` en la imagen del esquemático. El símbolo se presenta en sentido antihorario. La asignación de señales incluye alimentación, tierra, buses SPI, I²C, UART y líneas GPIO.

### Alimentación y señales comunes

- **5 V**, **3V3** y **GND** están distribuidos en varios contactos.
- **I²C:** `SCL` y `SDA`, conectadas en el esquema de referencia a `PB6` y `PB7`, respectivamente. El diagrama muestra resistencias pull-up de **2,2 kΩ** a 3V3.
- **USART1:** `USART1_TX` → `PA9`; `USART1_RX` → `PA10`.
- **USART2:** `USART2_TX` → `PA2`; `USART2_RX` → `PA3`.
- También se exponen `PB11`, `PB12`, `PB13`, `PB1`, `PA1`, `PC13` y `NRST`.

### Buses SPI

| Bus | Reloj | MOSI | MISO | Selecciones de dispositivo |
| --- | --- | --- | --- | --- |
| SPI1 | `SPI1_SCK` → `PA5` | `SPI1_MOSI` → `PA7` | `SPI1_MISO` → `PA6` | `SPI1_CS1` → `PB2`; `SPI1_CS2` → `PB8`; `SPI1_CS3` → `PB3` |
| SPI2 | `SPI2_SCK` → `PB10` | `SPI2_MOSI` → `PB15` | `SPI2_MISO` → `PB14` | `SPI2_CS1` → `PB9`; `SPI2_CS2` → `PB4`; `SPI2_CS3` → `PA15` |

Las líneas de selección (`CS`) permiten conectar varios periféricos SPI al bus compartido. La configuración concreta de cada placa hija debe documentar qué señales utiliza y qué contactos deja libres.

## 4. Referencias disponibles

- [Esquemático de referencia STM32F411CEU6 (PDF)](STM32F411CEU6_schematicV3.0.pdf)
- [Proyecto fuente de la OBC en KiCad](../PCBs/OBC/Astra1.kicad_sch)
- [PCB fuente de la OBC en KiCad](../PCBs/OBC/Astra1.kicad_pcb)
- Plano mecánico: [DWG](planoEstandarPlacas.dwg)
- Imágenes existentes de la OBC: [Anexos/ImagenesOBC](../Anexos/ImagenesOBC/)

## 5. Información que debe acompañar futuras revisiones

Al actualizar el estándar, registrar número de revisión y fecha, origen de coordenadas, tolerancias mecánicas, modelo y fabricante de los conectores, orientación/pin 1, altura de apilamiento, límites eléctricos de cada señal y cualquier cambio de asignación. La numeración completa pin a pin debe verificarse en el esquemático fuente antes de fabricar o conectar módulos.
