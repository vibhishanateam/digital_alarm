# digital_alarm
alarm is used to give indication at specified time defined by user .
# ⏰ Verilog-Based Alarm Clock

## RTL Design and Simulation using Verilog HDL

A digital alarm clock designed using **Verilog HDL** and verified using **Xilinx Vivado**.

The project implements a 24-hour digital clock with programmable alarm time, buzzer control, alarm stop, snooze, debounce logic, and FSM-based control.

---

## 📌 Features

- 24-hour digital clock
- Programmable alarm
- Alarm detection
- Buzzer control
- Alarm stop
- Snooze function
- Push-button debounce
- FSM-based control
- Verilog testbench
- Vivado RTL simulation

---

## 🧩 Block Diagram

```text
                  ┌─────────────────┐
                  │   Clock Input   │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │  Digital Clock  │
                  │  Hour/Min/Sec   │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Alarm Comparator│
                  └────────┬────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  Alarm FSM  │
                    └──────┬──────┘
                           │
                  ┌────────┴────────┐
                  │                 │
                  ▼                 ▼
            ┌──────────┐      ┌─────────────┐
            │  Buzzer  │      │Stop / Snooze│
            └──────────┘      └─────────────┘
