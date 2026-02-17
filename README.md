```md
# Arduino Heart Rate Monitor (Pulse Sensor + 16x2 LCD)

A heart-rate (BPM) monitoring project built with an **Arduino UNO**, a **pulse sensor**, and a **16x2 character LCD**. The system samples the analog pulse signal, detects beats using a threshold method, computes BPM from the interval between beats, and displays the averaged BPM on the LCD and in the Serial Monitor.

---

## Project Overview

**Goal:** Measure heart rate in beats per minute (BPM) using a pulse sensor and display the result in real time.

**Outputs:**
- 16x2 LCD: current averaged BPM
- Serial Monitor (9600 baud): raw/diagnostic logs and BPM values

---

## Hardware (Bill of Materials)

- Arduino UNO
- Pulse sensor (analog output)
- LCD 16x2 (HD44780 compatible)
- Potentiometer 250 kΩ (LCD contrast)
- Breadboard
- Jumper wires
- USB cable / 5V supply

---

## Wiring

### Pulse Sensor → Arduino
| Pulse Sensor Pin | Arduino |
|---|---|
| VCC | 5V |
| GND | GND |
| Signal | A0 |

### LCD 16x2 → Arduino (4-bit mode)

The sketch uses:
`LiquidCrystal lcd(12, 11, 5, 4, 3, 2);`

| LCD Pin | Function | Arduino |
|---|---|---|
| VSS | GND | GND |
| VDD | +5V | 5V |
| VO  | Contrast | Potentiometer wiper (middle pin) |
| RS  | Register Select | D12 |
| RW  | Read/Write | GND |
| E   | Enable | D11 |
| D4  | Data 4 | D5 |
| D5  | Data 5 | D4 |
| D6  | Data 6 | D3 |
| D7  | Data 7 | D2 |
| LED+ | Backlight + | 5V |
| LED- | Backlight - | GND |

### Potentiometer (LCD Contrast)
| Potentiometer Pin | Connection |
|---|---|
| Outer pin | 5V |
| Outer pin | GND |
| Middle pin (wiper) | LCD VO |

---

## Software

### Requirements
- Arduino IDE
- `LiquidCrystal` library (included in Arduino IDE)

### Serial Settings
- Baud rate: **9600**

### Key Parameters (from the sketch)
- `pulsePin = A0`
- `threshold = 150`
- `numBeatsForAvg = 5`

---

## Algorithm

1. Continuously read the analog signal from the pulse sensor.
2. Detect a beat when `signal > threshold` and a beat has not already been latched.
3. Measure the interval between consecutive beats (`beatInterval` in ms).
4. Compute BPM: `BPM = 60000 / beatInterval`.
5. Accept BPM only if within a realistic range (e.g., 30–200 BPM).
6. Store valid BPM values in a small buffer and compute an average.
7. Update LCD and Serial output periodically.

---

## How to Run

1. Assemble the circuit according to the wiring section.
2. Connect the Arduino UNO to the computer via USB.
3. Open the Arduino IDE and upload the project sketch.
4. Open **Serial Monitor** and set the baud rate to **9600**.
5. Place the pulse sensor on a fingertip/earlobe and remain still.
6. After several detected beats, the LCD displays the averaged BPM.

---

## Troubleshooting

- **LCD is blank or shows blocks**
  - Adjust the potentiometer until characters become visible.
  - Confirm VSS/VDD, RW to GND, and RS/E wiring.
  - Verify LCD data pins match the `LiquidCrystal(...)` constructor mapping.

- **No BPM detected**
  - Ensure the pulse sensor signal is connected to A0 and the sensor is powered.
  - Adjust `threshold` if the signal never crosses it.

- **BPM unstable or jumping**
  - Increase `threshold` slightly and reduce movement.
  - Improve sensor contact and check for loose wires.
  - Ensure all components share a common ground.

---

## Repository Contents

- Project documentation (PDF)
- Circuit photos/diagrams
- Demo video (`Video_proiect.mp4`)

---

## Disclaimer

This project is for educational purposes only and is not a medical device.
```
