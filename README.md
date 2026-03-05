## 1. Pendahuluan
[cite_start]Internet of Things (IoT) merupakan konsep di mana perangkat elektronik saling terhubung melalui jaringan internet untuk mengirim dan menerima data[cite: 4]. [cite_start]Proyek ini mendemonstrasikan sistem pemantauan kondisi lingkungan secara realtime menggunakan mikrokontroler ESP32[cite: 5, 6].



## 2. Tujuan Proyek
* [cite_start]Membuat simulasi IoT menggunakan ESP32 pada platform Wokwi[cite: 8].
* [cite_start]Mengirim data sensor ke MQTT Broker[cite: 9].
* [cite_start]Menampilkan data secara realtime pada dashboard interaktif Node-RED[cite: 10].

## 3. Arsitektur Sistem
[cite_start]Sistem ini terdiri dari beberapa lapisan utama[cite: 11]:
1. [cite_start]**Sensor DHT22**: Membaca data suhu dan kelembaban[cite: 12].
2. [cite_start]**ESP32 (Wokwi)**: Mengolah data dari sensor dan mengirimkannya ke Broker melalui protokol MQTT[cite: 12].
3. [cite_start]**MQTT Broker (HiveMQ/Mosquitto)**: Bertindak sebagai jembatan pesan antara perangkat keras dan aplikasi[cite: 12, 21].
4. [cite_start]**Node-RED Dashboard**: Mengambil data dari MQTT dan menampilkannya pada grafik serta gauge interaktif[cite: 13, 35].

## 4. Komponen yang Digunakan
* [cite_start]**Hardware (Simulasi)**: ESP32 [cite: 19] [cite_start]dan Sensor DHT22[cite: 20].
* [cite_start]**Broker**: MQTT Broker (HiveMQ/Mosquitto)[cite: 21].
* [cite_start]**Software**: Node-RED Dashboard [cite: 22] [cite_start]dan Platform simulasi Wokwi[cite: 23].

## 5. Wiring Diagram
[cite_start]Koneksi fisik (simulasi) antara sensor DHT22 dan ESP32 adalah sebagai berikut[cite: 25, 32]:
* **VCC Sensor** -> **5V/3V ESP32**
* **DATA Sensor** -> **GPIO12 ESP32**
* **GND Sensor** -> **GND ESP32**
