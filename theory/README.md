# AEGIS-Drive Theory Notes

This folder holds study notes on the concepts behind **AEGIS-Drive** before full firmware and system integration begin.

## Recommended Study Order
1. **Hardware, Power & Buses:** Start with system/power basics, CAN bus/diagnostics, and SPI/serial interfaces so bus rules and signal safety are clear first.
2. **Peripherals & Control:** Move to timers/PWM/encoders and closed-loop PI/steering control to connect math with actuator behavior.
3. **RTOS, States & Faults:** Study FreeRTOS tasks/state machines and watchdogs/fault handling to see how timing and safety stay deterministic.
4. **Perception & ADAS Logic:** Finish with vision/TTC/AEB so perception and decision policies build on solid hardware and control foundations.

## Table of Contents
- [01 — System Architecture & Power](./01-system-architecture-power.md)
- [02 — CAN Bus & Diagnostics](./02-can-bus-and-diagnostics.md)
- [03 — SPI & Serial Interfaces](./03-spi-and-serial-interfaces.md)
- [04 — Timers, PWM & Encoders](./04-timers-pwm-and-encoders.md)
- [05 — Closed-Loop PI & Steering](./05-closed-loop-pi-and-steering.md)
- [06 — FreeRTOS & State Machines](./06-freertos-and-state-machines.md)
- [07 — Watchdogs & Fault Handling](./07-watchdogs-and-fault-handling.md)
- [08 — Vision, TTC & ADAS Logic](./08-vision-ttc-and-adas.md)

## Notes for Group Members
- Keep notes focused on concepts, formulas, edge cases, and interview takeaways.
- Update the Table of Contents if you add, rename, or split a topic file.

