# Humanoid Project

Wheeled humanoid/companion robot project (ESP32 + Raspberry Pi 4B).

## System Overview

- **Brain (high-level):** Raspberry Pi 4B
- **Real-time controller:** ESP32 Dev Board
- **Display/UI:** Elecrow CrowPanel 7" (connected to Pi via USB)
- **LiDAR:** RPLIDAR A1M8 (connected to Pi via USB adapter)
- **mmWave:** Seeed MR24HPC1 (connected to ESP32 UART)
- **IMU:** MPU6050 (connected to ESP32 I2C)
- **Motors:** 2x DC motors with encoders, driven by 2x BTS7960 motor drivers
- **Servos:** 5x servos (direct PWM from ESP32)
- **Buzzer:** 1x buzzer

## Architecture

```text
RPLIDAR A1M8 ----USB----> Raspberry Pi 4B <----USB---- CrowPanel 7" (UI)
                                |
                          (optional UART)
                                |
                           ESP32 Dev Board
                                |
        +-----------+-----------+-----------+-----------+
        |           |           |           |           |
     MR24HPC1    MPU6050    2x BTS7960   5 Servos    Buzzer
     (UART)      (I2C)      (PWM/DIR)    (PWM)       (GPIO)
                               |
                        2x DC Motors + Encoders
```

## Master GPIO Connection Table (ESP32)

| ESP32 Pin | Connected To | Component Pin | Type |
|---|---|---|---|
| GPIO4  | Servo 5 | Signal | PWM out |
| GPIO13 | Servo 4 | Signal | PWM out |
| GPIO16 | MR24HPC1 mmWave | TX | UART RX2 (in) |
| GPIO17 | MR24HPC1 mmWave | RX | UART TX2 (out) |
| GPIO18 | Servo 1 | Signal | PWM out |
| GPIO19 | Servo 2 | Signal | PWM out |
| GPIO21 | MPU6050 | SDA | I2C data |
| GPIO22 | MPU6050 | SCL | I2C clock |
| GPIO23 | Servo 3 | Signal | PWM out |
| GPIO25 | BTS7960 #1 (Motor A) | RPWM | PWM out |
| GPIO26 | BTS7960 #1 (Motor A) | LPWM | PWM out |
| GPIO27 | BTS7960 #2 (Motor B) | RPWM | PWM out |
| GPIO32 | Buzzer | Signal (+) | Digital out |
| GPIO33 | BTS7960 #2 (Motor B) | LPWM | PWM out |
| GPIO34 | Encoder 1 | Channel A | Input only |
| GPIO35 | Encoder 1 | Channel B | Input only |
| GPIO36 | Encoder 2 | Channel A | Input only |
| GPIO39 | Encoder 2 | Channel B | Input only |
| 3.3V | MPU6050, MR24HPC1*, BTS7960 #1 R_EN/L_EN, BTS7960 #2 R_EN/L_EN | VCC / EN | Power/enable |
| GND | All modules | GND | Common ground |

\*Use 5V for MR24HPC1 VCC only if your module requires it (UART logic is 3.3V).

## Raspberry Pi 4B Connections

| Pi 4B Pin/Port | Connected To | Note |
|---|---|---|
| USB port | RPLIDAR A1M8 (USB adapter) | LiDAR |
| USB port | CrowPanel 7" | Display/UI (power + data) |
| GPIO14 TXD (pin 8) | ESP32 RX (optional) | Only if Pi <-> ESP UART link used |
| GPIO15 RXD (pin 10) | ESP32 TX (optional) | Only if Pi <-> ESP UART link used |
| GND (pin 6) | ESP32 GND | Only if Pi <-> ESP UART link used |
| USB-C | 5V 3A power supply | Pi power |

## Component Connections

### 1) MR24HPC1 mmWave -> ESP32
| MR24HPC1 | ESP32 | Note |
|---|---|---|
| VCC | 3.3V (or 5V per module spec) | Check module label |
| GND | GND | Common ground |
| TX | GPIO16 (RX2) | Sensor TX -> ESP32 RX |
| RX | GPIO17 (TX2) | ESP32 TX -> Sensor RX |

### 2) MPU6050 -> ESP32
| MPU6050 | ESP32 |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

### 3) BTS7960 #1 (Motor A) -> ESP32 / Power / Motor
| BTS7960 #1 | Connect To |
|---|---|
| RPWM | ESP32 GPIO25 |
| LPWM | ESP32 GPIO26 |
| R_EN | ESP32 3.3V |
| L_EN | ESP32 3.3V |
| VCC | 5V (per module) |
| GND | Common GND |
| B+ | Battery/motor supply + |
| B- | Battery/motor supply - |
| M+ | Motor A + |
| M- | Motor A - |

### 4) BTS7960 #2 (Motor B) -> ESP32 / Power / Motor
| BTS7960 #2 | Connect To |
|---|---|
| RPWM | ESP32 GPIO27 |
| LPWM | ESP32 GPIO33 |
| R_EN | ESP32 3.3V |
| L_EN | ESP32 3.3V |
| VCC | 5V (per module) |
| GND | Common GND |
| B+ | Battery/motor supply + |
| B- | Battery/motor supply - |
| M+ | Motor B + |
| M- | Motor B - |

### 5) Encoders -> ESP32
| Encoder 1 | ESP32 | Note |
|---|---|---|
| VCC | 3.3V/5V (match encoder) |  |
| GND | GND |  |
| A | GPIO34 | Input-only |
| B | GPIO35 | Input-only |

| Encoder 2 | ESP32 | Note |
|---|---|---|
| VCC | 3.3V/5V (match encoder) |  |
| GND | GND |  |
| A | GPIO36 | Input-only |
| B | GPIO39 | Input-only |

> If encoder output is 5V, use a level shifter/divider before ESP32 GPIO.

### 6) Servos (5x) -> ESP32 / Servo Power
| Servo | Signal -> ESP32 | V+ | GND |
|---|---|---|---|
| Servo 1 | GPIO18 | 5-6V servo supply | Common GND |
| Servo 2 | GPIO19 | 5-6V servo supply | Common GND |
| Servo 3 | GPIO23 | 5-6V servo supply | Common GND |
| Servo 4 | GPIO13 | 5-6V servo supply | Common GND |
| Servo 5 | GPIO4  | 5-6V servo supply | Common GND |

### 7) Buzzer -> ESP32
| Buzzer | ESP32 / Power |
|---|---|
| Signal (+) | GPIO32 |
| (-) | GND |

## Power Rules

- **Servos:** separate 5-6V supply (do not power from ESP32 5V/3.3V pin).
- **DC motors:** motor battery -> BTS7960 B+/B-.
- **ESP32 dev board:** USB or regulated 5V on VIN/5V pin.
- **Raspberry Pi 4B:** dedicated 5V 3A USB-C supply.
- **CrowPanel 7":** power per Elecrow spec (USB/power input).
- **Common GND:** connect GND across ESP32, Pi, BTS7960s, sensors, encoders, servo supply, buzzer, and power supplies.

## Notes

- Do **not** drive RPWM and LPWM HIGH at the same time on a BTS7960.
- ESP32 GPIO 34/35/36/39 are input-only (used here for encoders).
- Avoid ESP32 boot/flash-sensitive pins in final wiring decisions; confirm against your exact dev board pinout.
- RPLIDAR A1M8 and CrowPanel 7" connect to the Pi via USB (no ESP32 GPIO used).

## Component Pinout Images

### ESP32 DevKit V1 (30-pin)
![ESP32 DevKit V1 Pinout](images/esp32-devkit-v1-pinout.png)
Source: [Random Nerd Tutorials](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/)

### Raspberry Pi 4B GPIO
![Raspberry Pi 4B GPIO Pinout](images/raspberry-pi-4b-gpio-pinout.png)
Source: [pinout.xyz](https://pinout.xyz)

### MPU6050
![MPU6050 Pinout](images/mpu6050-pinout.png)
Source: [Last Minute Engineers](https://lastminuteengineers.com/mpu6050-accel-gyro-arduino-tutorial/)

### BTS7960 Motor Driver (43A)
![BTS7960 Pinout](https://www.handsontec.com/dataspecs/module/BTS7960-Motor-Driver.jpg)
Source: [Handsontec](https://www.handsontec.com/dataspecs/module/BTS7960%20Motor%20Driver.pdf) (see also local `images/bts7960.pdf`)

### MR24HPC1 mmWave (Seeed)
![MR24HPC1 Pinout](https://files.seeedstudio.com/wiki/mmWave-radar/MR24HPC1_overview.png)
Pin reference: VCC, GND, TX, RX (UART).  
Source: [Seeed Studio Wiki](https://wiki.seeedstudio.com/Radar_MR24HPC1/)

### RPLIDAR A1M8
![RPLIDAR A1M8](images/rplidar-a1m8.png)
Source: [Slamtec](https://www.slamtec.ai/product/slamtec-rplidar-a1/)

### CrowPanel 7" (Elecrow ESP32 Display)
![CrowPanel 7 Pinout](images/crowpanel7-pinout.png)
Source: [Elecrow Wiki](https://www.elecrow.com/wiki/esp32-display-702727-intelligent-touch-screen-wi-fi26ble-800480-hmi-display.html)

### Servo Motor (PWM)
![Servo Pinout](images/servo-pinout.png)
Source: [Last Minute Engineers](https://lastminuteengineers.com/servo-motor-arduino-tutorial/)

### DC Motor Encoder
![Encoder Pinout](https://lastminuteengineers.com/wp-content/uploads/arduino/Rotary-Encoder-Module-Pinout.png)
Typical pins: VCC, GND, Channel A, Channel B (confirm your encoder module).  
Source: [Last Minute Engineers](https://lastminuteengineers.com/rotary-encoder-arduino-tutorial/)

### Buzzer Module
![Buzzer Pinout](https://components101.com/sites/default/files/component_pin/Buzzer-Module-Pinout.jpg)
Typical pins: VCC, GND, Signal.  
Source: [Components101](https://components101.com/misc/buzzer-pinout-working-datasheet)

## Sources / Attribution
Pinout images belong to their respective owners/sources listed above and are included here for reference.
