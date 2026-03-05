## 1. Pendahuluan
Internet of Things (IoT) merupakan konsep di mana perangkat elektronik saling terhubung melalui jaringan internet untuk mengirim dan menerima data. Proyek ini mendemonstrasikan sistem pemantauan kondisi lingkungan secara realtime menggunakan mikrokontroler ESP32 yang disimulasikan.

## 2. Tujuan Proyek
* Membuat simulasi IoT menggunakan ESP32 pada platform Wokwi.
* Mengirim data sensor ke MQTT Broker.
* Menampilkan data secara realtime pada dashboard interaktif Node-RED.

## 3. Arsitektur Sistem
Sistem ini terdiri dari beberapa komponen utama yang saling terhubung:
1. **Sensor DHT22**: Membaca data suhu dan kelembaban dari lingkungan.
2. **ESP32 (Wokwi)**: Mengambil data dari sensor dan mengirimkannya ke MQTT Broker.
3. **MQTT Broker**: Bertindak sebagai jembatan untuk mendistribusikan data sensor.
4. **Node-RED Dashboard**: Mengambil data dari broker untuk ditampilkan secara visual.

## 4. Komponen yang Digunakan
* **ESP32**: Mikrokontroler dengan modul WiFi terintegrasi.
* **Sensor DHT22**: Sensor untuk mendeteksi suhu dan kelembaban.
* **MQTT Broker**: Menggunakan HiveMQ atau Mosquitto.
* **Node-RED**: Platform flow-based programming untuk membuat dashboard.
* **Wokwi**: Platform simulasi hardware online.

## 5. Wiring Diagram
Koneksi antara sensor DHT22 dan ESP32 diatur sebagai berikut:
* **Pin VCC** sensor ke **5V/3V** pada ESP32.
* **Pin DATA** sensor ke **GPIO12** pada ESP32.
* **Pin GND** sensor ke **GND** pada ESP32.
