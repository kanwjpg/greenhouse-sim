# Greenhouse Sim

A greenhouse IoT simulator that runs in the browser. Change the weather outside and watch four sensors react, while auto-control logic switches the fan, water pump and grow light to keep the plant in its safe range. No hardware needed.

**Live demo:** https://kanwjpg.github.io/greenhouse-sim/

## What it does

- **4 sensors:** air temperature, air humidity, soil moisture, light (lux), each with a target range per plant: tomato, chili, hydroponic lettuce, orchid
- **3 actuators** with automatic mode (threshold + hysteresis) or manual mode
- **24-hour chart** drawn on canvas, with a 1×, 10× and 60× time speed-up
- **MQTT payload preview**: shows what a real ESP32 node would publish to `greenhouse/01/telemetry`
- **Actuator log** that records why each actuator switched

## Why

I build IoT dashboards on Firebase for robotics projects. Before wiring a real relay, it is faster to test control logic here: does the pump flicker on and off? Does the fan fight the humidity? The physics model is deliberately simple so the control logic stays easy to read.

## Stack

Vanilla HTML, CSS and JavaScript in one file. No build step, no dependencies.

## Run locally

Open `index.html` in a browser.

---
Made by [@kanwjpg](https://github.com/kanwjpg) · [kanawa.id](https://kanawa.id)
