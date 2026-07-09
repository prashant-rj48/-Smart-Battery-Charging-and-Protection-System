# -Smart-Battery-Charging-and-Protection-System
### STM32 F439ZI Nucleo + VEGA Aries V3

A dual-board Battery Management System featuring smart charging control, real-time State of Charge (SOC) estimation, thermal protection, and an LCD display interface.

---

## 📌 Project Overview

This BMS is designed for a **2S Li-ion battery pack** and splits responsibilities between two microcontrollers:

- **STM32 F439ZI Nucleo** — Sensor acquisition, SOC calculation, charging control logic, relay switching
- **VEGA Aries V3** — Receives data over UART, drives the LCD display, controls the cooling fan and buzzer

The system supports both **charging** and **discharging** modes with intelligent thermal management and battery health protection.

---

## ✨ Features

### Charging
- **Two charging modes:**
  - **Normal Charging** — CC: 1A, CV: 8.5V
  - **Slow Charging** — CC: 0.5A, CV: 8.5V
- **Two control modes:**
  - **Automatic Mode** — Normal charging up to 80% SOC, then automatically switches to slow charging to preserve battery health
  - **Manual Mode** — User manually selects Normal or Slow charging via push buttons
- Relay-controlled mode switching with Schottky diode protection to prevent reverse current flow
- Buck converters in CC-CV configuration for stable charging
- 12V 1A adapter as input power supply

### Discharging
- Motor used as a load
- Switch-controlled motor activation
- Real-time current and voltage sensing during discharge

### SOC Estimation
- **Hybrid algorithm** combining:
  - **Coulomb Counting** (current integration) for dynamic accuracy
  - **OCV-based voltage correction** (2S Li-ion lookup table) for long-term recalibration
  - EMA (Exponential Moving Average) filter on ADC readings for noise rejection
- SOC range: 0–100% with hard clamp limits

### Thermal Protection
- LM35 (or equivalent) temperature sensor on battery
- **Fan activates** when temperature ≥ 29°C
- **Buzzer activates** (along with fan) when temperature ≥ 30°C
- Status indicators shown on LCD (`*` for fan active, `!` for buzzer active)

### Display & Communication
- 16×2 I2C LCD (address `0x27`) on VEGA board shows:
  - Charging / Discharging state
  - Battery SOC (%)
  - Temperature (°C)
  - Charging mode (AUTO / MAN)
  - Charge speed (NORM / SLOW)
- UART communication between STM32 (USART6) and VEGA (Serial2) at **115200 baud**
- Data packet format: `voltage,current,temperature,soc,mode,charge_mode\n`

---

## 🛠️ Hardware Components

| Component | Details |
|---|---|
| Microcontroller 1 | STM32 F439ZI Nucleo-144 |
| Microcontroller 2 | VEGA Aries V3 |
| Battery | 2S Li-ion (nominal ~7.4V) |
| BMS Module | 2S 20A BMS protection board |
| Buck Converters | CC-CV configured (×2, one per charging mode) |
| Relays | To switch between Normal / Slow charging |
| Schottky Diode | Reverse current protection between buck converter and relay |
| Current Sensor | ACS712 or equivalent (×2, charge + discharge) |
| Voltage Sensor | Resistor divider on ADC input |
| Temperature Sensor | LM35 (connected to ADC) |
| Motor | DC motor (discharge load) |
| Motor Switch | Manual on/off switch |
| Display | 16×2 I2C LCD (address 0x27) |
| Fan | Cooling fan (GPIO controlled) |
| Buzzer | Active buzzer (GPIO controlled) |
| Power Adapter | 12V 1A |

---

## 📁 Repository Structure

```
project_final/
├── Core/
│   ├── Inc/
│   │   ├── main.h
│   │   ├── stm32f4xx_hal_conf.h
│   │   └── stm32f4xx_it.h
│   └── Src/
│       ├── main.c              ← STM32 main application
│       ├── stm32f4xx_hal_msp.c
│       ├── stm32f4xx_it.c
│       └── system_stm32f4xx.c
├── Drivers/
│   ├── CMSIS/
│   └── STM32F4xx_HAL_Driver/
├── STM32F439ZITX_FLASH.ld
├── STM32F439ZITX_RAM.ld
└── project_final.ioc           ← STM32CubeMX config

Vega_UART/
└── Vega_UART.ino               ← VEGA Aries V3 Arduino sketch
```

---

## ⚙️ System Architecture

```
                    ┌─────────────────────┐
  12V Adapter ──►  │   Buck Converter 1   │ CC:1A  CV:8.5V (Normal)
                   └────────┬─────────────┘
                            │ Schottky Diode
                            ▼
                       [Relay 1] ──────────────────────┐
                                                        ▼
  12V Adapter ──►  ┌─────────────────────┐          2S Battery ◄─── 2S 20A BMS
                   │   Buck Converter 2   │ CC:0.5A CV:8.5V (Slow)    │
                   └────────┬─────────────┘                           │
                            │ Schottky Diode                          │
                            ▼                                         │
                       [Relay 2]─────────────────────────────────────┘

  Battery ──► [Motor Switch] ──► [Motor / Load]

  Battery ──► [Voltage Divider] ──► STM32 ADC
  Battery ──► [Current Sensor]  ──► STM32 ADC
  Battery ──► [Temp Sensor]     ──► STM32 ADC

  STM32 (USART6) ──── UART 115200 baud ────► VEGA Aries V3
                                                  │
                                     ┌────────────┼────────────┐
                                     ▼            ▼            ▼
                                   [LCD]        [Fan]       [Buzzer]
```

---

## 🔌 Pin Configuration

### STM32 F439ZI

| Peripheral | Pin | Function |
|---|---|---|
| ADC3 CH0 | — | Voltage sensor |
| ADC3 CH1 | — | Charge current sensor |
| ADC3 CH2 | — | Discharge current sensor |
| ADC3 CH3 | — | Temperature sensor |
| GPIOE PIN_9 | PE9 | Relay 1 (Normal charging, active LOW) |
| GPIOE PIN_11 | PE11 | Relay 2 (Slow charging, active LOW) |
| EXTI PIN_13 | PC13 | Button 1 — Toggle AUTO/MANUAL mode |
| EXTI PIN_14 | PC14 | Button 2 — Toggle NORMAL/SLOW (manual only) |
| USART3 | — | Debug output to PC |
| USART6 | — | UART TX to VEGA Aries V3 |

### VEGA Aries V3

| Peripheral | Pin | Function |
|---|---|---|
| HardwareSerial(2) | — | UART RX from STM32 |
| GPIO | 15 | Fan control |
| GPIO | 13 | Buzzer control |
| I2C (Wire1) | — | LCD Display (0x27) |

---

## 🚀 Getting Started

### STM32 Firmware

**Requirements:**
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- STM32 HAL Drivers (included in project)

**Steps:**
1. Clone this repository
2. Open STM32CubeIDE → `File > Open Projects from File System`
3. Select the `project_final/` folder
4. Build the project (`Ctrl+B`)
5. Flash to the STM32 F439ZI Nucleo board via ST-Link

### VEGA Aries V3 Firmware

**Requirements:**
- [Arduino IDE](https://www.arduino.cc/en/software) with VEGA Aries V3 board support
- Libraries: `LiquidCrystal_I2C`, `Wire`, `HardwareSerial`

**Steps:**
1. Open `Vega_UART.ino` in Arduino IDE
2. Select the VEGA Aries V3 board from Board Manager
3. Compile and upload to the VEGA board

---

## 📡 UART Data Protocol

The STM32 sends a CSV-formatted string over UART to VEGA every cycle:

```
<voltage>,<current>,<temperature>,<soc>,<mode>,<charge_mode>\n
```

| Field | Type | Description |
|---|---|---|
| `voltage` | float | Battery voltage in Volts |
| `current` | float | Battery current in Amperes (positive = charging) |
| `temperature` | float | Temperature in °C |
| `soc` | float | State of Charge (0.0–100.0%) |
| `mode` | int | 0 = AUTO, 1 = MANUAL |
| `charge_mode` | int | 0 = Normal, 1 = Slow |

**Example:** `8.21,0.98,27.5,65.3,0,0`

---

## 🔬 SOC Algorithm

The firmware uses a **hybrid Coulomb Counting + OCV correction** approach:

1. **Coulomb Counting:** Integrates current over time — `SOC += (I × dt) / (Capacity × 3600) × 100`
2. **OCV Lookup Table:** Maps open-circuit voltage to SOC for a 2S Li-ion pack
3. **Recalibration:** When current is near zero (battery at rest), the SOC slowly drifts toward the voltage-based estimate (`α = 0.001`) to prevent long-term drift
4. **Noise Gate:** ADC readings below ±0.35A are treated as zero to avoid false counting from sensor noise

---

## 🔒 Safety Features

- **2S 20A BMS module** for over-charge, over-discharge, and short-circuit protection
- **Schottky diodes** prevent backward current flow from battery into the buck converters
- **Thermal fan + buzzer** alert for overheating
- **Hysteresis band (78%–82%)** on the AUTO charging mode transition to prevent relay chatter
- **100% SOC cutoff** — both relays open, charging stops completely
- **Debounced buttons** (200ms) to prevent false mode switching

---

## 📜 License

This project is developed for academic/research purposes.
STM32 HAL Drivers are © STMicroelectronics, licensed under their respective terms (see `Drivers/` folder `LICENSE.txt` files).

---

## 🙌 Acknowledgements

- STMicroelectronics — STM32 HAL Library
- VEGA Processor Series — CDAC India
- Arduino Community — `LiquidCrystal_I2C` library
