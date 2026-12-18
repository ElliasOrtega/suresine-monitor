# SureSine Monitor

Reads live data from a **Morningstar SureSine 2** inverter over Modbus, shows it
on a web dashboard, and lets you send it commands (turn it on or off, clear
faults, change battery settings).

It comes with a **simulator**, so you can try everything without a real inverter.

## Features

- Live dashboard: AC power, battery voltage and current, temperatures, energy, faults and alarms
- History charts, saved in a local SQLite database
- MQTT publishing and remote commands
- Optional ThingSpeak cloud upload
- Works over RS-485 (USB adapter) or Modbus TCP

## Install

```bash
pip install -r requirements.txt
```

## Run (with the simulator)

Linux / Raspberry Pi / macOS:

```bash
./run.sh
```

Windows: double-click `start.bat`.

Then open **http://localhost:8080** in your browser.

## Use the real inverter

In `config.json`, change `"mode": "tcp"` to `"mode": "serial"` and set the serial
port (`/dev/ttyUSB0` on a Raspberry Pi, `COM3` or similar on Windows).
Then start the poller:

```bash
python3 poller/poller.py
```

## Folders

| Folder | What it does |
|---|---|
| `poller/` | Reads the inverter, saves data, serves the dashboard |
| `simulator/` | A fake inverter for testing |
| `tools/` | Scripts to send commands and watch MQTT data |
