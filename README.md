# Fridge monitor wiring

Interactive breadboard wiring for an ESP32 fridge monitor, in Arabic.

**Open it:** https://sarimurad.github.io/fridge-monitor-wiring/

Tap any wire to remove it and see what stops working. You can also add or move wires, open the fridge door, raise the temperature or cut the power.

| Tab | What it shows |
|---|---|
| باور بانك بدون UPS | The ESP32 runs from a power bank, and a battery stands in for the fridge's power |
| مع UPS | The ESP32 runs from a UPS module |
| على الثلاجة | The sensors in place on the fridge, with the power bank wiring |

Parts: ESP32 (38-pin), HC-SR04, DS18B20, active buzzer, 2N2222, 1N4148 and resistors.

The voltages are estimates, not measurements. Have the circuit checked before you power it.

Everything is in `index.html`, which also works offline.
