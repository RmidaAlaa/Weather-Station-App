# Smart Irrigation & Weather Station

An IoT weather station. An ESP32 reads temperature, humidity and pressure from a BME280 sensor and sends them to a PHP/MySQL server, where a web page shows live gauges and history.

## How it works
1. `smart-irrigationweather.ino` – ESP32 reads the sensor and sends an HTTP POST.
2. `esp-post-data.php` – receives the data and saves it to MySQL.
3. `esp-weather-station.html` – shows the latest readings and a history table.

## Setup
1. Create the table with `SensorData_Table.sql`.
2. Put your database credentials in `esp-database.php` and host the PHP files.
3. Set your Wi-Fi and server URL in the `.ino` file and flash the ESP32.

## Tech
ESP32 (Arduino), BME280, PHP, MySQL, HTML/CSS.
