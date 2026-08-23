# ⏰ Verilog-Based Alarm Clock

## RTL Design and Simulation using Verilog HDL

A digital alarm clock designed using **Verilog HDL** and verified using **Xilinx Vivado**.

The project implements a 24-hour digital clock with programmable alarm, buzzer control, alarm stop, snooze, debounce logic, and FSM-based control.

---

## 📌 Features

- ⏱️ 24-hour digital clock
- 🔔 Programmable alarm
- 🚨 Alarm detection
- 🔊 Buzzer control
- 🛑 Alarm stop
- 😴 Snooze function
- 🔘 Push-button debounce
- 🔄 FSM-based control
- 🧪 Verilog testbench
- 📊 Vivado RTL simulation

---

## 🧩 System Architecture

```text
                  ┌─────────────────┐
                  │   Clock Input   │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │  Digital Clock  │
                  │  Hours/Minutes/ │
                  │    Seconds      │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Alarm Comparator │
                  └────────┬────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  Alarm FSM  │
                    └──────┬──────┘
                           │
                    ┌──────┴──────┐
                    │             │
                    ▼             ▼
              ┌──────────┐  ┌─────────────┐
              │  Buzzer  │  │Stop / Snooze│
              └──────────┘  └─────────────┘
```

---

## ⚙️ Working

The digital clock continuously counts **hours, minutes, and seconds**. The current time is compared with the programmed alarm time.

When the current time matches the alarm time:

**Alarm → Buzzer ON**

The user can:

- Stop the alarm using the **Alarm Stop** input.
- Temporarily disable the alarm using **Snooze**.
- Use debounced push-button inputs for reliable operation.

The alarm operation is controlled using a **Finite State Machine (FSM)**.

---

## 🛠️ Technologies Used

- **Verilog HDL**
- **Xilinx Vivado**
- **RTL Design**
- **Finite State Machine (FSM)**
- **Digital Logic Simulation**

---

## 📐 RTL Schematic

The following is the RTL schematic generated using **Xilinx Vivado**.

<p align="center">
  <img src="alarm schematic.png" alt="RTL Schematic" width="100%">
</p>

---

## 📊 Simulation Result

The Vivado simulation verifies the operation of:

- `clk`
- `rst`
- `alarm_stop`
- `snooze`
- `alarm_hr`
- `alarm_min`
- `hours`
- `mins`
- `secs`
- `buzzer`

<p align="center">
  <img src="simulation of alarm.png" alt="Vivado Simulation Waveform" width="100%">
</p>

---

## 👥 Team

### Team Vibhishana – VLSI Virtuoso

| S.No | Team Member |
|------|-------------|
| 1 | **P. Navadeep** |
| 2 | **K. Sirisha** |
| 3 | **M. Malleswari** |
| 4 | **Ch. Veera Lakshmi** |

---

## 🚀 Future Scope

- FPGA hardware implementation
- Seven-segment display
- Multiple alarm settings
- Physical push-button interface
- Adjustable snooze duration

---

## 🎯 Project Status

**RTL Design and Simulation Completed**

---

### ⭐ Team Vibhishana | VLSI Virtuoso
