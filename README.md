# breLock · Desktop prototype

**1st place · PUTCyberDays 2026 · Poznań**

<p align="center"><img width="34%" src="docs/calibration.jpeg" alt="Distance calibration"> <img width="34%" src="docs/monitor.jpeg" alt="Live signal strength and lock delay"></p>

Walking away from an unlocked workstation leaves a window of access before the idle timer expires. The prototype watches a Bluetooth Low Energy device and requests a system lock when the signal stays weak beyond a configurable delay.

**Team** · Igor Komar, Kacper Noweta, Bartosz Preus and Wiktor Sinkiewicz. The [event website](https://github.com/0xKomar/brelock-website) shows the original setup. The [later version](https://github.com/0xKomar/brelock-esp32) adds motion data.

## Try it locally

Use a computer with Bluetooth, Python 3 and Tk. Run from source in a fresh virtual environment.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install bleak customtkinter pillow pystray
python main.py
```

Select your BLE device, calibrate at the desk and set the delay. Save your work before enabling monitoring because the application can lock your session. Walls, movement and radio interference affect signal strength.

## Code

- [Scanner](ble_scanner.py) reads signal strength.
- [Interface](gui.py) handles pairing selection, calibration and live readings.
- [System integration](system_controller.py) requests the screen lock.

