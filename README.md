PC-BASED DATA ACQUISITION SYSTEM WITH FAULT ALERTS
📌 Overview

This project implements a PC-connected data-acquisition system using the LPC2148 microcontroller. It continuously monitors 🌡️ temperature (LM35), timestamps readings using the ⏰ RTC, and sends formatted logs over 🖥️ UART to a PC terminal.

If temperature exceeds a configured threshold (default 45°C), the system raises an ⚠️ over-temperature fault (🔴 LED / 🔔 buzzer) and includes an alert tag in the serial log.

✨ Core features:
🌡️ Continuous temperature monitoring (LM35 + ADC)
⏰ Real-Time Clock (RTC) timestamping
🖥️ UART communication to PC (serial logging)
📟 16×2 LCD display
🔢 Keypad-based time editing + external interrupt button
⚠️ Fault alert when temperature > threshold
🛠️ Project Creation Pathway

This project was developed step by step:
📋 Requirement Study

Monitor temperature, display locally, log to PC, trigger alerts.
🔧 Component Selection
MCU: LPC2148
Sensor: LM35
Display: 16×2 LCD
Input: Keypad + Push Button
Communication: UART (MAX232/USB-UART)
📐 Circuit Design
LM35 → ADC
LCD → GPIO (4-bit mode)
Keypad → GPIO
Push Button → EINT pin
UART → PC
LED/Buzzer → GPIO
💻 Firmware Development
Drivers for UART, RTC, ADC, LCD, Keypad
Integration of modules
Fault detection & alert logic

🧪 Testing
Serial logs verification
RTC accuracy checks
Alert trigger tests

🚀 Final Integration
Combined hardware + firmware
Verified end-to-end functionality

⚙️ Technical Details
MCU: LPC2148 (ARM7TDMI-S, 32-bit)

Peripherals Used:
🖥️ UART0 → PC communication
⏰ RTC → Timestamps
🌡️ ADC → LM35 temperature sensor
📟 GPIO → LCD, keypad, LED, buzzer
🔘 EINT → External button for time edit mode

LM35 Sensor:
Output: 10 mV/°C
ADC Resolution: ~0.32°C/step (10-bit, 3.3V ref)
LCD (16×2): Operated in 4-bit mode
Alert System:
Threshold: 45°C
Action: 🔴 LED / 🔔 buzzer + [ALERT] log

UART Communication:
Baud rate: 9600
Format: 8N1
📄 Example Terminal Output:
[INFO]  Temp: 32.5°C @ 13:45:20 13/05/2025
[ALERT] Temp: 47.3°C @ 14:10:55 13/05/2025 - OVER TEMP!

🔌 Hardware Requirements
🔲 LPC2148 Development Board
🌡️ LM35 Sensor
📟 16×2 LCD
🔢 Keypad
🔘 Push Button (Interrupt)
🔴 LED and/or 🔔 Buzzer
🔄 MAX232 or USB-UART Adapter
⚡ Power Supply (5V regulated)
💽 Software Requirements
💻 Keil µVision (build & debug)
🔥 Flash Magic (programming LPC2148)
🖥️ Serial Terminal (PuTTY / Tera Term / minicom)
🧑‍💻 Embedded C
🔄 Project Flow
🔧 Initialize UART, RTC, ADC, GPIO, LCD, Keypad, EINT
🔍 Measure temperature via ADC (LM35)
⏰ Read RTC for timestamp
📟 Display values on LCD
🖥️ Send [INFO] message to PC
⚠️ If > 45°C → Trigger [ALERT] + LED/Buzzer
🔘 If button pressed → Enter edit mode (Keypad)
🖼️ LCD Display Layout
Normal Mode:
12:34:56   MON
13/05/25   T: 32°C

Edit Mode:
1.H 2.M 3.S 4.D
5.M 6.Y 7.Day 8.E

🔧 How to Build & Flash
Open project in Keil µVision.
🏗️ Build project → generate .hex.
Open Flash Magic → select device = LPC2148.
Choose COM port, baud rate, and .hex file.

⚡ Program MCU → Reset board.
▶️ Usage
🔌 Power the system.
Open 🖥️ Serial Terminal @ 9600 baud.
Watch [INFO] logs.
When > 45°C → 🔴 LED + [ALERT] log.
Press 🔘 button → Edit time using 🔢 keypad.

🛠️ Troubleshooting
❌ No Serial Output: Check TX/RX, COM port, baud rate.
❌ Wrong Temp Readings: Verify LM35 wiring + ADC setup.
❌ LCD Blank: Adjust contrast / check wiring.

❌ RTC Resetting: Ensure backup battery (if external).
