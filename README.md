# ESP32 Weather Station (BME280 → PHP/MySQL → Web Dashboard)

> An ESP32 reads temperature, humidity and pressure from a BME280 every 30 seconds and posts them over Wi-Fi to a PHP endpoint that stores them in MySQL; a PHP dashboard shows temperature and humidity gauges, min/max/average statistics and a history table.

This project follows the Random Nerd Tutorials ESP32/ESP8266 weather station guide (PHP + MySQL). The sketch, PHP files and default API key come from that guide. The file name mentions irrigation, but the code contains no irrigation control yet.

## Features

- **Sensing** – BME280 over I2C (address `0x76`): temperature (°C), humidity (%), pressure (hPa).
- **Upload** – HTTP POST (`application/x-www-form-urlencoded`) every 30 s with `api_key`, `sensor`, `location`, `value1` (temperature), `value2` (humidity), `value3` (pressure). Works on ESP32 or ESP8266 (`#ifdef ESP32`).
- **Ingest** – `esp-post-data.php` checks the API key, sanitizes the fields and inserts a row.
- **Storage** – MySQL table `SensorData` with an automatic `reading_time` timestamp.
- **Dashboard** – `esp-weather-station.html` (PHP inside):
  - semicircle gauges for the latest temperature and humidity (jQuery + CSS)
  - min, max and average temperature and humidity over the last *N* readings
  - a table of the last *N* readings (default 20, set with `?readingsCount=N`)

## Architecture

```mermaid
flowchart LR
    BME["BME280<br/>I2C 0x76"] -- "SDA GPIO21 / SCL GPIO22" --> ESP["ESP32<br/>Arduino sketch"]
    ESP -- "HTTP POST every 30 s<br/>api_key, value1..3" --> POST["esp-post-data.php"]
    subgraph SRV["Web server (PHP + MySQL)"]
        POST -- "insertReading()" --> DB[("MySQL<br/>SensorData")]
        DASH["esp-weather-station<br/>(PHP page)"] -- "getLastReadings()<br/>min/max/avgReading()<br/>getAllReadings(N)" --> DB
    end
    BROWSER["Browser"] -- "GET ?readingsCount=N" --> DASH
    DASH -- "HTML + gauges" --> BROWSER
```

### Upload sequence

```mermaid
sequenceDiagram
    participant E as ESP32
    participant P as esp-post-data.php
    participant D as MySQL
    loop every 30 s
        E->>E: read temperature, humidity, pressure
        E->>P: POST api_key=…&sensor=BME280&location=Office&value1&value2&value3
        alt API key matches
            P->>D: INSERT INTO SensorData
            P-->>E: "New record created successfully"
        else wrong key
            P-->>E: "Wrong API Key provided."
        end
    end
```

## Tech stack

- **Hardware** – ESP32 (or ESP8266), BME280 breakout
- **Firmware** – Arduino C++, `WiFi`/`HTTPClient`, Adafruit BME280 and Adafruit Unified Sensor libraries
- **Server** – PHP with mysqli, MySQL/MariaDB
- **Front end** – HTML, CSS, jQuery 3.4

## Build and run

### 1. Wiring (I2C)

| BME280 | ESP32 |
|--------|-------|
| VIN | 3.3V |
| GND | GND |
| SCL | GPIO 22 |
| SDA | GPIO 21 |

### 2. Database
Create a database and run `SensorData_Table.sql`.

### 3. Server
1. Copy the PHP, HTML and CSS files to a PHP-enabled web server (for example XAMPP).
2. In `esp-database.php`, set the database name, user and password.
3. In `esp-post-data.php`, change `$api_key_value` to your own secret.

### 4. Firmware
1. Open `smart-irrigationweather.ino` in the Arduino IDE with the ESP32 board package.
2. Set `ssid`, `password`, `serverName` (URL of `esp-post-data.php`) and `apiKeyValue` (same as the PHP file).
3. Upload, then watch the Serial Monitor at 115200 baud for the HTTP response codes.

### 5. Dashboard
`esp-weather-station.html` contains PHP, so rename it to `esp-weather-station.php` (or let the server run PHP in `.html` files) and open it in a browser.

## Limitations

- `readingsCount` from the URL is concatenated into the SQL `LIMIT` clause without a cast, so the dashboard should not be exposed publicly as is.
- Values are stored as `VARCHAR(10)`; the min/max/average queries rely on MySQL's implicit number conversion.
- Pressure is stored and listed in the table but has no gauge or statistics.

## Project structure

```
├── smart-irrigationweather.ino   # ESP32/ESP8266 sketch: BME280 read + HTTP POST
├── esp-post-data.php             # POST endpoint with API-key check
├── esp-database.php              # mysqli helpers: insert, latest, last N, min/max/avg
├── esp-weather-station.html      # Dashboard (PHP + jQuery gauges)
├── esp-style.css                 # Dashboard styles
└── SensorData_Table.sql          # Table definition
```

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)
