#  IoT Forest Fire Detection System

An IoT-based early warning system for forest/land fire detection. A microcontroller reads temperature, flame, and smoke sensors and streams the readings over serial to a gateway script, which publishes the data to an MQTT broker (HiveMQ Cloud) and logs it to a Supabase database. A Flask + Socket.IO web dashboard subscribes to the same MQTT topics to show live sensor status and lets you remotely trigger a buzzer alarm.

##  Features

- **Multi-sensor monitoring** — temperature (*suhu*), flame (*api*), and smoke (*asap*) readings from the field unit, sent over serial as JSON or CSV.
- **Serial → MQTT gateway** (`sensor.py` / `serial_gateway.py`) — reads sensor data from the microcontroller and republishes it to three separate MQTT topics on HiveMQ Cloud (TLS).
- **Cloud logging** — sensor readings and system status are written to a Supabase table (`sensor_logs`), with automatic fallback across a few schema variants for compatibility.
- **Danger-aware logging** — normal readings are logged periodically (every ~10s), while flame, smoke, or high temperature (≥40°C) trigger an immediate write.
- **Live web dashboard** (`Dashboard/app.py`) — a Flask + Flask-SocketIO app that bridges MQTT to the browser in real time via WebSockets.
- **Remote buzzer control** — the dashboard exposes a REST endpoint that publishes buzzer ON/OFF commands over MQTT, which the gateway forwards to the microcontroller over serial.
- **Resilient design** — automatic MQTT reconnect, serial port recovery, and tolerant parsing of both JSON and CSV sensor payloads.

##  System Architecture

```
[ Sensors: Temp / Flame / Smoke ]
              │  (wired)
        [ Microcontroller ]
              │  (serial, JSON or CSV)
     [ Gateway: sensor.py / serial_gateway.py ]
              │  (MQTT over TLS)
       [ HiveMQ Cloud Broker ]
              │
   [ Dashboard: Flask + Socket.IO (app.py) ]
              │
   [ Browser UI ]        [ Supabase DB ]
      (live view)         (history log)
```

**Data flow:**
1. The microcontroller reads the sensors and sends a line of data over serial, either as JSON (e.g. `{"suhu": 30.2, "api": false, "asap": false, "status": "AMAN"}`) or comma-separated values (`30.2,0,0,AMAN`).
2. The gateway script parses the line, normalizes the fields, and:
   - Publishes each value to its own MQTT topic.
   - Writes a log entry to Supabase (immediately on danger, otherwise throttled to once every 10s).
   - (In `sensor.py`) Listens for buzzer commands and forwards `BUZZER:1` / `BUZZER:0` back to the microcontroller over serial.
3. The dashboard (`Dashboard/app.py`) subscribes to the sensor topics and pushes updates to the browser over Socket.IO, and exposes a REST endpoint to publish buzzer commands.

##  MQTT Topics

| Topic | Direction (Gateway) | Payload |
|---|---|---|
| `Kel6/FireDetector/sensor/suhu` | Publish | Temperature value (°C) |
| `Kel6/FireDetector/sensor/asap` | Publish | Smoke status (`1`/`0`) |
| `Kel6/FireDetector/sensor/api` | Publish | Flame status (`1`/`0`) |
| `Kel6/FireDetector/actuator/buzzer` | Subscribe (gateway) / Publish (dashboard) | `{"state": "ON"}` / `{"state": "OFF"}` |

##  Repository Structure

```
IoTForestFireDetectionSystem/
├── Dashboard/
│   ├── app.py              # Flask + Flask-SocketIO dashboard / MQTT bridge
│   ├── requirements.txt    # Dashboard Python dependencies
│   ├── .env                # Dashboard environment config (not committed with real secrets)
│   ├── static/
│   │   ├── app.js          # Front-end Socket.IO client + UI logic
│   │   └── style.css       # Dashboard styling
│   └── templates/
│       └── index.html      # Dashboard page (also served at /login, /register, /dashboard)
├── sensor.py                # Serial → MQTT → Supabase gateway (with buzzer command handling)
├── serial_gateway.py        # Earlier/lighter serial → MQTT → Supabase gateway (no buzzer subscribe)
└── README.md
```

##  Requirements

**Gateway (`sensor.py` / `serial_gateway.py`)**
- Python 3.8+
- A microcontroller (e.g. ESP32) streaming sensor readings over serial
- An MQTT broker — this project targets [HiveMQ Cloud](https://www.hivemq.com/mqtt-cloud-broker/) over TLS
- A [Supabase](https://supabase.com/) project with a `sensor_logs` table
- Python packages:
  ```bash
  pip install pyserial paho-mqtt python-dotenv supabase
  ```

**Dashboard (`Dashboard/`)**
- Python 3.10+ recommended
- Install pinned dependencies:
  ```bash
  cd Dashboard
  pip install -r requirements.txt
  ```
  Key packages: `Flask`, `Flask-SocketIO`, `python-socketio`, `paho-mqtt`, `python-dotenv`, `gunicorn`/`eventlet` (for production serving).

##  Configuration

Both the gateway and the dashboard read config from a `.env` file (gateway at the repo root, dashboard inside `Dashboard/`).

**Gateway `.env`:**
```env
SERIAL_PORT=/dev/ttyUSB0
SERIAL_BAUDRATE=9600

MQTT_BROKER=your-cluster.hivemq.cloud
MQTT_PORT=8883
MQTT_USER=your-mqtt-username
MQTT_PASSWORD=your-mqtt-password

SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-supabase-service-or-anon-key
```

**Dashboard `Dashboard/.env`:**
```env
FLASK_SECRET_KEY=change-me

MQTT_BROKER=your-cluster.hivemq.cloud
MQTT_PORT=8883
MQTT_USER=your-mqtt-username
MQTT_PASSWORD=your-mqtt-password
```

>  Never commit real credentials. Treat the `.env` files in this repo as templates only.

##  Usage

1. Connect the microcontroller to the gateway host (e.g. a Raspberry Pi) via USB/serial.
2. Set up the root `.env` file, then run the gateway:
   ```bash
   pip install pyserial paho-mqtt python-dotenv supabase
   python sensor.py
   ```
3. In a separate environment, set up `Dashboard/.env`, install dependencies, and run the dashboard:
   ```bash
   cd Dashboard
   pip install -r requirements.txt
   python app.py
   ```
4. Open `http://<dashboard-host>:5000/` (or `/dashboard`) in a browser to view live temperature/flame/smoke data and toggle the buzzer via the **`POST /api/control/buzzer`** endpoint (`{"state": "ON" | "OFF"}`).
5. Check connection health any time via **`GET /api/status`**.

##  Status / Danger Logic

A reading is treated as **danger** (`BAHAYA`) if any of the following are true:
- Flame is detected (`api`)
- Smoke is detected (`asap`)
- Temperature ≥ 40°C
- The status field explicitly contains `"BAHAYA"`

Danger readings are logged to Supabase immediately; otherwise, logs are throttled to once every 10 seconds to avoid excessive API calls.

##  Contributing

Issues and pull requests are welcome. If you're extending this for a specific course/competition project, feel free to fork and adapt the MQTT topic namespace and dashboard to your needs.

##  License

No license specified yet — contact the repository owner ([@Kuroihi](https://github.com/Kuroihi)) before reuse.
