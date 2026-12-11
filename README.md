# WasteFlow: The Future's Eco Show
An AI and IoT-powered smart bin that sorts waste into **organic**, **inorganic**, and **hazardous (B3)** categories, monitors the bin in real time, and turns the data into insight for street cleaners, the public, and policymakers.
Built by **Team RGF BAKSO** during a six-month competition.

<!-- Add a hero image of the prototype: ![WasteFlow prototype](docs/prototype.jpg) -->

## What this repository contains
WasteFlow is a larger system (smart camera sorting, sensor monitoring, dashboard, chatbot). **This repository holds the IoT sensor-data pipeline**:

| File | What it does |
|------|--------------|
| `esp32_main.py` (currently named `thonny`) | MicroPython program for the ESP32. Reads the ultrasonic, DHT11 and PIR sensors every 5 seconds and sends the readings to Ubidots and to the Flask API. |
| `app.py` | Flask API that receives sensor readings, validates them, and stores them in MongoDB Atlas. |

<!-- If the AI model / camera / dashboard / chatbot live in other repositories, link them here. -->

## Problem and Goal

Indonesia is the second largest producer of plastic waste in the world, with about 3.2 million tons of plastic dumped into the ocean each year. According to SIPSN (Ministry of Environment and Forestry), **40.13%** of total waste generation in Indonesia in 2024 was improperly managed.

Waste is mixed at the moment it is thrown away, which makes recycling harder and hazardous waste (B3) more dangerous to handle, and collectors rarely know when a bin is full.

**Goal:** sort waste automatically at the point of disposal, tell collectors when a bin needs emptying, and give the public and policymakers data and education to build a cleaner habit.

## Who Is It For

| User | What they get |
|------|---------------|
| Street cleaners (petugas kebersihan) | Notifications when a bin is full |
| Society (masyarakat) | Automatic sorting and an educational chatbot |
| Policymakers | Waste data and analysis to support policy |

## How the Data Pipeline Works

```
Sensors (Ultrasonic, DHT11, PIR)
        |
     ESP32  (MicroPython)
     |            |
     v            v
  Ubidots     Flask API  -->  MongoDB Atlas
 (live dashboard)  (/sensor/data)   (stored history)
```

1. The ESP32 connects to Wi-Fi and reads the sensors every 5 seconds.
2. Distance (bin fill level) is measured 5 times and the **median** is used to filter out noisy readings.
3. Readings are posted to **Ubidots** for the live dashboard.
4. The same readings are posted to the **Flask API** (`POST /sensor/data`), which checks that each sensor type and its required fields are present, adds a timestamp, and saves it to **MongoDB**.
5. An LED on the board shows whether the last send succeeded.

### API

`POST /sensor/data`

```json
{
  "sensors": [
    {"sensor_type": "Ultrasonic", "distance": 12.5},
    {"sensor_type": "DHT11", "temperature": 29, "humidity": 70},
    {"sensor_type": "PIR", "motion": 1}
  ]
}
```

Returns `201` with the saved records, or `400` if a sensor type or required field is missing.

## Tech Stack

- **Hardware:** ESP32, ultrasonic sensor, DHT11 temperature/humidity sensor, PIR motion sensor, LED, servo motor, ESP32-CAM
- **Firmware:** MicroPython (Thonny IDE)
- **Backend:** Python, Flask
- **Database:** MongoDB Atlas (PyMongo)
- **Live dashboard:** Ubidots
- **AI:** [model used for waste classification, e.g. YOLO / TensorFlow. Confirm with the team]

## Getting Started

### Prerequisites

- Python 3.9+
- A MongoDB Atlas cluster (free tier is enough)
- A Ubidots account and device
- An ESP32 flashed with MicroPython, and Thonny IDE

### 1. Clone

```bash
git clone https://github.com/Jenggot2008/SIC6_HSC046.git
cd SIC6_HSC046
```

### 2. Run the API

```bash
pip install flask pymongo
export MONGO_URI="your-mongodb-connection-string"
python app.py
```

The API starts on port `5000`.

> `app.py` currently reads the connection string from a variable inside the file. Move it to an environment variable (as above) before publishing, and never commit real credentials.

### 3. Set up the ESP32

1. Open the firmware file in Thonny.
2. Fill in `SSID`, `PASSWORD`, your Ubidots `TOKEN`, and set `FLASK_URL` to the IP address of the computer running the API.
3. Wiring used in the code: ultrasonic TRIG = GPIO 22, ECHO = GPIO 23; DHT11 = GPIO 15; PIR = GPIO 18; LED = GPIO 5.
4. Save as `main.py` on the ESP32 and run.

## Screenshots

<!-- Prototype photo, Ubidots dashboard, MongoDB data, detection result -->

## Team and Roles

**Team RGF BAKSO** (4 members): Razan, Raivand, Riri, Nana.

| Member | Role |
|--------|------|
| Fikria Jawna | Visual designer. Led user and problem research; created all visual design and the pitch deck. |
| [Name] | [Role, e.g. firmware and hardware] |
| [Name] | [Role, e.g. backend and database] |
| [Name] | [Role, e.g. AI model] |

> Confirm which name matches which person and role.

## Challenges and Lessons

- [Hardest technical problem and how it was solved, e.g. noisy ultrasonic readings fixed with a median filter]
- [Hardest non-technical problem, e.g. turning a technical prototype into a clear story]

## Future Improvements

- [e.g. move secrets to environment variables, add authentication to the API]
- [e.g. more waste categories, mobile app for street cleaners]

---

*"Kebersihan adalah sebagian dari iman."*
