# Smart Irrigation & Weather Station

An IoT weather station built with an ESP32 and a BME280 sensor. The board measures temperature, humidity and pressure and sends the readings to a PHP/MySQL server. A web dashboard shows the latest values with gauges and the reading history in a table.

## Features

- Temperature, humidity and pressure monitoring with the BME280
- Data sent over Wi-Fi with HTTP POST, protected by an API key
- Readings stored in a MySQL database with timestamps
- Web dashboard with gauges for the latest values
- History table with a selectable number of readings
- Responsive layout for desktop and mobile

## Architecture

```
ESP32 + BME280  ──HTTP POST──▶  esp-post-data.php  ──▶  MySQL
                                                         │
Browser  ◀──────────  esp-weather-station.html  ◀───────┘
```

## Tech Stack

- **Hardware:** ESP32 (ESP8266 also supported), BME280 sensor over I2C (address 0x76)
- **Firmware:** Arduino (C++), Adafruit BME280 library
- **Server:** PHP, MySQL
- **Frontend:** HTML, CSS

## Project Files

| File | Description |
|------|-------------|
| `smart-irrigationweather.ino` | ESP32 firmware: reads the sensor and posts the data |
| `esp-post-data.php` | Receives POST requests and stores the readings |
| `esp-database.php` | Database connection and query functions |
| `esp-weather-station.html` | Dashboard with gauges and history table |
| `esp-style.css` | Dashboard styles |
| `SensorData_Table.sql` | Creates the `SensorData` table |

## Getting Started

### Requirements
- ESP32 board and BME280 sensor
- Arduino IDE with the ESP32 board package
- Arduino libraries: **Adafruit BME280** and **Adafruit Unified Sensor**
- A web server with PHP and MySQL (for example XAMPP or a hosting service)

### 1. Wiring (I2C)

| BME280 | ESP32 |
|--------|-------|
| VIN | 3.3V |
| GND | GND |
| SCL | GPIO 22 |
| SDA | GPIO 21 |

### 2. Database
Create a database and run `SensorData_Table.sql` to create the table.

### 3. Server
1. Copy the PHP, HTML and CSS files to your web server.
2. In `esp-database.php`, set your database name, username and password.
3. In `esp-post-data.php`, set your own API key.

### 4. Firmware
1. Open `smart-irrigationweather.ino` in the Arduino IDE.
2. Set your Wi-Fi `ssid` and `password`.
3. Set `serverName` to the URL of `esp-post-data.php`.
4. Set `apiKeyValue` to the same key as in the PHP file.
5. Upload to the ESP32.

### 5. View the data
`esp-weather-station.html` contains PHP code, so rename it to `esp-weather-station.php` (or let your server run PHP in `.html` files). Then open it in a browser. Add `?readingsCount=50` to the URL to change how many readings the history table shows.

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)
