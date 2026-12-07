<div align="center">
  <h1>Doorbell</h1>
  <p><strong>A Raspberry Pi doorbell that recognizes who's ringing.</strong></p>

  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
</div>

---

Known faces get in automatically. For anyone else, the homeowner gets a photo on Telegram and decides whether to open the door.

<div align="center">
  <img src="Dokumentation/images/Stand%20nach%20Sprint%204.jpg" alt="Raspberry Pi wired to a relay, camera, button, buzzer and two LEDs" width="400">
</div>

## Features

- 🙂 **Face recognition** opens the door for registered people
- 💬 **Telegram notifications** with a photo and *Open Door* / *Ignore* buttons
- 🔔 **Physical button** with a two-tone chime
- 🔓 **Relay** to control the door lock
- 🚦 **LEDs** show whether the door opens or stays closed

## How it works

```mermaid
graph TD
    A[Someone rings] --> B[Camera takes a photo]
    B --> C{Face known?}
    C -->|Yes| D[Door opens, green LED]
    C -->|No| E[Photo sent to Telegram]
    E --> F{Homeowner decides}
    F -->|Open Door| D
    F -->|Ignore| G[Door stays closed, red LED]
```

## Hardware

| Part | GPIO pin (BCM) |
| --- | --- |
| Button | 17 |
| Green LED | 18 |
| Buzzer | 19 |
| Red LED | 23 |
| Relay | 26 |
| Pi camera | Camera port |

<details>
<summary><strong>Wiring diagram</strong></summary>

![Wiring diagram](Dokumentation/Fritzing%20Sketch_bb.png)

</details>

Models for a 3D-printed case are in [`Dokumentation/3dmodels`](Dokumentation/3dmodels).

## Getting started

**1. Install the dependencies on the Raspberry Pi**

```sh
pip install face_recognition pyTelegramBotAPI gpiozero RPi.GPIO picamera memory_profiler
```

**2. Register faces**

Put a photo of each person in `doorbell/persons`, list them in `train_model.py`, then run:

```sh
cd doorbell
python train_model.py
```

**3. Start the doorbell**

Set `bot_token` and `chat_id` in `doorbell.py` to your own Telegram bot and chat, then run:

```sh
mkdir -p pi
python doorbell.py
```

## Documentation

The [project documentation](Dokumentation) (in German) covers each sprint, with diagrams and demo videos.

---

<div align="center">
  Built by a team of three.
</div>
