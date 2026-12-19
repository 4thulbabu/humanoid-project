# Humanoid Project

Wheeled humanoid/companion robot project (ESP32-S3 + Raspberry Pi 4B).

## System Overview

- **Brain (high-level):** Raspberry Pi 4B
- **Real-time controller:** ESP32-S3 Dev Board
- **Display/UI:** Elecrow CrowPanel 7" (connected to Pi via USB)
- **LiDAR:** RPLIDAR A1M8 (connected to Pi via USB adapter)
- **mmWave:** Seeed MR24HPC1 (connected to ESP32-S3 UART)
- **IMU:** MPU6050 (connected to ESP32-S3 I2C)
- **Motors:** 2x DC motors with encoders, driven by 2x BTS7960 motor drivers
- **Servos:** 9x servos (direct PWM from ESP32-S3)
- **Buzzer:** 1x buzzer

## Architecture

```text
RPLIDAR A1M8 ----USB----> Raspberry Pi 4B <----USB---- CrowPanel 7" (UI)
                                |
                          (optional UART)
                                |
                         ESP32-S3 Dev Board
                                |
        +-----------+-----------+-----------+-----------+
        |           |           |           |           |
     MR24HPC1    MPU6050    2x BTS7960   9 Servos    Buzzer
     (UART)      (I2C)      (PWM/DIR)    (PWM)       (GPIO)
                               |
                        2x DC Motors + Encoders
```

## Master GPIO Connection Table (ESP32-S3)

| ESP32-S3 Pin | Connected To | Component Pin | Type |
|---|---|---|---|
| GPIO1  | MPU6050 | SDA | I2C data |
| GPIO2  | MPU6050 | SCL | I2C clock |
| GPIO4  | Servo 1 (Head) | Signal | PWM out |
| GPIO5  | Servo 2 (L Elbow) | Signal | PWM out |
| GPIO6  | Servo 3 (L Wrist) | Signal | PWM out |
| GPIO7  | Servo 4 (L Finger 1) | Signal | PWM out |
| GPIO8  | Servo 5 (L Finger 2) | Signal | PWM out |
| GPIO9  | Servo 6 (R Elbow) | Signal | PWM out |
| GPIO10 | BTS7960 #1 (Motor A) | RPWM | PWM out |
| GPIO11 | BTS7960 #1 (Motor A) | LPWM | PWM out |
| GPIO12 | BTS7960 #2 (Motor B) | RPWM | PWM out |
| GPIO13 | BTS7960 #2 (Motor B) | LPWM | PWM out |
| GPIO14 | Buzzer | Signal (+) | Digital out |
| GPIO15 | Servo 7 (R Wrist) | Signal | PWM out |
| GPIO16 | Servo 8 (R Finger 1) | Signal | PWM out |
| GPIO17 | Servo 9 (R Finger 2) | Signal | PWM out |
| GPIO18 | Servo (reserved/spare) | Signal | PWM out (optional) |
| GPIO21 | Servo (reserved/spare) | Signal | PWM out (optional) |
| GPIO38 | MR24HPC1 mmWave | TX | UART RX (in) |
| GPIO39 | MR24HPC1 mmWave | RX | UART TX (out) |
| GPIO40 | Encoder 1 | Channel A | Input |
| GPIO41 | Encoder 1 | Channel B | Input |
| GPIO42 | Encoder 2 | Channel A | Input |
| GPIO47 | Encoder 2 | Channel B | Input |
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
| GND (pin 6) | ESP32-S3 GND | Only if Pi <-> ESP UART link used |
| USB-C | 5V 3A power supply | Pi power |

## Component Connections

### 1) MR24HPC1 mmWave -> ESP32-S3
| MR24HPC1 | ESP32-S3 | Note |
|---|---|---|
| VCC | 3.3V (or 5V per module spec) | Check module label |
| GND | GND | Common ground |
| TX | GPIO38 (RX) | Sensor TX -> ESP32-S3 RX |
| RX | GPIO39 (TX) | ESP32-S3 TX -> Sensor RX |

### 2) MPU6050 -> ESP32-S3
| MPU6050 | ESP32-S3 |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO1 |
| SCL | GPIO2 |

### 3) BTS7960 #1 (Motor A) -> ESP32-S3 / Power / Motor
| BTS7960 #1 | Connect To |
|---|---|
| RPWM | ESP32-S3 GPIO10 |
| LPWM | ESP32-S3 GPIO11 |
| R_EN | ESP32-S3 3.3V |
| L_EN | ESP32-S3 3.3V |
| VCC | 5V (per module) |
| GND | Common GND |
| B+ | Battery/motor supply + |
| B- | Battery/motor supply - |
| M+ | Motor A + |
| M- | Motor A - |

### 4) BTS7960 #2 (Motor B) -> ESP32-S3 / Power / Motor
| BTS7960 #2 | Connect To |
|---|---|
| RPWM | ESP32-S3 GPIO12 |
| LPWM | ESP32-S3 GPIO13 |
| R_EN | ESP32-S3 3.3V |
| L_EN | ESP32-S3 3.3V |
| VCC | 5V (per module) |
| GND | Common GND |
| B+ | Battery/motor supply + |
| B- | Battery/motor supply - |
| M+ | Motor B + |
| M- | Motor B - |

### 5) Encoders -> ESP32-S3
| Encoder 1 | ESP32-S3 | Note |
|---|---|---|
| VCC | 3.3V/5V (match encoder) |  |
| GND | GND |  |
| A | GPIO40 | Input |
| B | GPIO41 | Input |

| Encoder 2 | ESP32-S3 | Note |
|---|---|---|
| VCC | 3.3V/5V (match encoder) |  |
| GND | GND |  |
| A | GPIO42 | Input |
| B | GPIO47 | Input |

> If encoder output is 5V, use a level shifter/divider before ESP32 GPIO.

### 6) Servos (9x) -> ESP32-S3 / Servo Power
| Servo | Role | Signal -> ESP32-S3 | V+ | GND |
|---|---|---|---|---|
| Servo 1 | Head | GPIO4  | 5-6V servo supply | Common GND |
| Servo 2 | Left Elbow | GPIO5  | 5-6V servo supply | Common GND |
| Servo 3 | Left Wrist | GPIO6  | 5-6V servo supply | Common GND |
| Servo 4 | Left Finger 1 | GPIO7  | 5-6V servo supply | Common GND |
| Servo 5 | Left Finger 2 | GPIO8  | 5-6V servo supply | Common GND |
| Servo 6 | Right Elbow | GPIO9  | 5-6V servo supply | Common GND |
| Servo 7 | Right Wrist | GPIO15 | 5-6V servo supply | Common GND |
| Servo 8 | Right Finger 1 | GPIO16 | 5-6V servo supply | Common GND |
| Servo 9 | Right Finger 2 | GPIO17 | 5-6V servo supply | Common GND |

### 7) Buzzer -> ESP32-S3
| Buzzer | ESP32 / Power |
|---|---|
| Signal (+) | GPIO14 |
| (-) | GND |

## Power Rules

- **Servos:** separate 5-6V supply (do not power from ESP32 5V/3.3V pin).
- **DC motors:** motor battery -> BTS7960 B+/B-.
- **ESP32-S3 dev board:** USB or regulated 5V on 5V pin (per your board).
- **Raspberry Pi 4B:** dedicated 5V 3A USB-C supply.
- **CrowPanel 7":** power per Elecrow spec (USB/power input).
- **Common GND:** connect GND across ESP32-S3, Pi, BTS7960s, sensors, encoders, servo supply, buzzer, and power supplies.

## Notes

- Do **not** drive RPWM and LPWM HIGH at the same time on a BTS7960.
- ESP32-S3 GPIOs used here are selected to avoid USB/strapping/flash-PSRAM pins (check your exact ESP32-S3 board pinout).
- Avoid ESP32-S3 strapping/USB/flash pins (GPIO0,3,45,46,19,20,26-32,35-37 depending on module).
- RPLIDAR A1M8 and CrowPanel 7" connect to the Pi via USB (no ESP32-S3 GPIO used).




## Component Pinout Images

## ESP32-S3 Dev Board
![ESP32 DevKit V1 Pinout](images/esp32-devkit-v1-pinout.png)

> TODO: replace with ESP32-S3 pinout image for your exact board.

## Raspberry Pi 4B
![Raspberry Pi 4B GPIO Pinout](images/raspberry-pi-4b-gpio-pinout.png)

## MPU6050
![MPU6050 Pinout](images/mpu6050-pinout.png)

## Servo Motor
![Servo Pinout](images/servo-pinout.png)

## Image Sources
- ESP32/ESP32-S3 / MPU6050 / Servo: Random Nerd Tutorials / Last Minute Engineers
- Raspberry Pi 4B GPIO: pinout.xyz

Pinout images belong to their respective owners.
