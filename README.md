# Smart Fan Hemat Energi Berbasis ESP32 dan Finite State Machine

Kipas pintar berbasis **ESP32** yang mengatur kecepatan putaran secara otomatis dari **suhu ruangan (DHT22)** dan **kehadiran pengguna (PIR AM312)**. Alur kerjanya dikendalikan dengan **Finite State Machine (FSM)**. Untuk menghemat energi, sistem memakai **Deep Sleep** pada ESP32 dan **power switching** pada sensor DHT22 dan potensiometer. Seluruh sistem berjalan mandiri (*standalone*) tanpa internet.

**Developer:** Syarief Choirul Anwar

![Prototype Smart Fan](assets/assets/prototype-depan.jpg)

---

## Fitur

- **Deteksi kehadiran** dengan sensor PIR AM312, sekaligus sebagai pemicu bangun dari Deep Sleep.
- **Mode otomatis:** kecepatan kipas (PWM) mengikuti suhu dari DHT22.
- **Mode manual:** kecepatan kipas diatur lewat potensiometer. Memutar potensiometer di atas ambang batas akan memindahkan sistem ke mode manual.
- **Validasi gerakan 3 detik** (rising edge detection) agar sistem tidak aktif karena pemicu palsu.
- **Deep Sleep otomatis** bila tidak ada gerakan selama 60 detik.
- **Power switching:** suplai DHT22 dan potensiometer diputus lewat GPIO saat sleep.
- **LCD 16×2** (I2C) menampilkan suhu, status PIR, nilai PWM, dan nilai ADC secara real-time.

## Komponen

| Komponen | Fungsi |
|---|---|
| ESP32 DOIT DevKit V1 | Pengendali utama (ADC 12-bit, PWM, I2C, Deep Sleep) |
| Sensor PIR AM312 | Deteksi kehadiran, sumber wake-up (EXT1) |
| Sensor DHT22 | Pengukur suhu ruangan |
| Potensiometer 10 kΩ | Pengatur kecepatan manual dan pemilih mode |
| Driver motor L298N | Penggerak motor DC dan sumber 5V |
| Motor DC kipas 120 mm (12 V) | Aktuator |
| LCD 16×2 + modul PCF8574 | Tampilan informasi (I2C, alamat `0x27`) |
| Adaptor 12 V 2 A | Sumber daya utama |

## Arsitektur Sistem

Tiga masukan (PIR, DHT22, potensiometer) diproses ESP32, lalu menghasilkan dua keluaran: motor DC lewat L298N dengan sinyal PWM, dan tampilan LCD lewat I2C.

![Diagram blok sistem](assets/assets/diagram-blok.png)

### Pin yang Digunakan

| Fungsi | Pin ESP32 |
|---|---|
| Output PIR AM312 | GPIO 14 |
| Data DHT22 | GPIO 4 |
| Potensiometer (ADC) | GPIO 34 |
| Motor IN1 / IN2 (arah) | GPIO 25 / GPIO 26 |
| Motor ENA (PWM kecepatan) | GPIO 27 |
| LCD I2C SDA / SCL | GPIO 21 / GPIO 22 |
| Power switch DHT22 | GPIO 19 |
| Power switch potensiometer | GPIO 18 |

Catatan kelistrikan: adaptor 12 V masuk ke L298N, lalu keluaran 5 V L298N menyuplai ESP32 (pin VIN) dan PCF8574. PIR mendapat 3,3 V langsung dari ESP32 agar tetap aktif saat Deep Sleep. Resistor pull-up 10 kΩ dipasang antara GPIO 19 dan pin data DHT22.

![Skematik sistem](assets/assets/skematik.png)

## Finite State Machine

Sistem memiliki empat state:

| State | Deskripsi |
|---|---|
| `StateSleep` | Kipas dan LCD mati, suplai DHT22 dan potensiometer diputus, ESP32 masuk Deep Sleep. Hanya PIR yang aktif. |
| `StateValidasi` | Setelah bangun, PIR dipantau 3 detik. Bila ada transisi LOW→HIGH (`valCount ≥ 1`) validasi berhasil, bila tidak kembali tidur. |
| `ActiveAutoState` | Kecepatan kipas mengikuti suhu DHT22 (diperbarui tiap 300 ms). |
| `ActivemanualState` | Kecepatan kipas mengikuti nilai potensiometer (`map(0–4095 → 0–255)`). |

Transisi utama:

- `StateSleep` → `StateValidasi`: PIR mendeteksi gerakan (EXT1 wake-up).
- `StateValidasi` → `ActiveAutoState` atau `ActivemanualState`: validasi berhasil, ADC ≤ 50 ke auto, ADC > 50 ke manual.
- `ActiveAutoState` ⇄ `ActivemanualState`: ADC potensiometer melewati ambang 50.
- Mode aktif → `StateSleep`: tidak ada gerakan 60 detik.

![State diagram FSM](assets/assets/statechart-fsm.png)

<details>
<summary>Flowchart, use case, dan sequence diagram</summary>

![Flowchart sistem](assets/assets/flowchart.png)

![Use case diagram](assets/assets/use-case.png)

![Sequence diagram](assets/assets/sequence-diagram.png)

</details>

### Pemetaan Suhu ke PWM (Mode Otomatis)

| Suhu (°C) | PWM | Kecepatan |
|---|---:|---:|
| ≤ 22 | 90 | 35% |
| > 22 – 23 | 110 | 43% |
| > 23 – 24 | 120 | 47% |
| > 24 – 25 | 155 | 61% |
| > 25 – 26 | 185 | 73% |
| > 26 – 27 | 205 | 80% |
| > 27 – 28 | 215 | 84% |
| > 28 – 29 | 235 | 92% |
| > 29 | 255 | 100% |

PWM minimum 90 menjaga kipas tetap berputar pelan saat suhu sejuk. Jika pembacaan DHT22 gagal (`NaN`), sistem memakai nilai cadangan 25 °C.

## Manajemen Daya

1. **Deep Sleep ESP32** menurunkan arus dari sekitar 20–31 mA menjadi sekitar 10 µA. Bangun lewat EXT1 wake-up dari PIR (GPIO 14).
2. **Power switching** lewat GPIO 19 (DHT22) dan GPIO 18 (potensiometer): HIGH saat aktif, LOW saat sleep, sehingga konsumsi keduanya (1–1,5 mA dan 0,33 mA) hilang saat sleep tanpa perlu MOSFET atau relai tambahan.
3. **Timeout 60 detik:** bila tidak ada gerakan, sistem kembali ke `StateSleep` sendiri.

Estimasi konsumsi daya (berdasarkan datasheet komponen, **bukan hasil pengukuran langsung**):

| Kondisi | Arus total | Daya total |
|---|---:|---:|
| Aktif, PWM minimum (tanpa motor) | 54–102 mA | 371–796 mW |
| Aktif, PWM maksimum (dengan motor) | 554–602 mA | 6.371–6.796 mW |
| Deep Sleep | 14–51 mA | 161–598 mW |

Sebagian besar sisa konsumsi saat sleep berasal dari *quiescent current* driver L298N, jadi menambah saklar daya untuk L298N adalah peluang penghematan berikutnya.

## Hasil Pengujian

Semua skenario uji berjalan sesuai rancangan.

| Pengujian | Hasil |
|---|---|
| Sensor PIR (jarak 50–200 cm) | HIGH konsisten saat ada gerakan, LOW saat tidak ada gerakan dan terhadap benda non-manusia |
| Sensor DHT22 vs termometer referensi | Selisih 0,2–0,5 °C, masih dalam toleransi datasheet (±0,5 °C) |
| Mode otomatis (9 titik suhu) | PWM aktual sama dengan PWM yang diharapkan di semua titik |
| Mode manual (ADC 0–4095) | Pemetaan linear sesuai `map()`, contoh ADC 2055 → PWM 127 |
| Perpindahan state FSM | 8 dari 8 transisi berhasil |
| Deep Sleep dan wake-up | Masuk sleep setelah 60 detik, bangun oleh PIR, power switch bekerja |
| Siklus penuh (sleep → wake → auto → manual → auto → sleep) | 8 dari 8 tahap berhasil |

### Dokumentasi Pengujian

**Sensor PIR AM312**

| | |
|:---:|:---:|
| ![Uji PIR 1](assets/assets/uji-pir-1.jpg) | ![Uji PIR 2](assets/assets/uji-pir-2.jpg) |

**Sensor DHT22 dan tampilan LCD**

| | |
|:---:|:---:|
| ![Uji DHT22 1](assets/assets/uji-dht22-lcd-1.jpg) | ![Uji DHT22 2](assets/assets/uji-dht22-lcd-2.jpg) |

**Tampilan LCD di tiap state**

| Mode otomatis | Mode manual |
|:---:|:---:|
| ![LCD auto](assets/assets/lcd-auto.jpg) | ![LCD manual](assets/assets/lcd-manual.jpg) |

| StateValidasi (countdown 3 detik) | ActiveAutoState |
|:---:|:---:|
| ![LCD validasi](assets/assets/lcd-validasi.jpg) | ![LCD auto 2](assets/assets/lcd-auto-2.jpg) |

| ActivemanualState | StateSleep / masuk Deep Sleep (LCD mati, kipas berhenti) |
|:---:|:---:|
| ![LCD manual 2](assets/assets/lcd-manual-2.jpg) | ![LCD sleep](assets/assets/lcd-sleep.jpg) |

**Wake-up dari Deep Sleep**

![Wake up](assets/assets/lcd-wake-up.jpg)

## Desain dan Prototype

Desain 3D dibuat lebih dulu sebagai acuan tata letak, lalu direalisasikan sebagai prototype dari kardus berlapis dengan stripboard dua tingkat.

### Desain 3D

| | |
|:---:|:---:|
| ![Desain depan 1](assets/assets/desain3d-depan-1.png) | ![Desain depan 2](assets/assets/desain3d-depan-2.png) |
| ![Desain belakang 1](assets/assets/desain3d-belakang-1.png) | ![Desain belakang 2](assets/assets/desain3d-belakang-2.png) |
| ![Desain samping](assets/assets/desain3d-samping.png) | ![Desain dalam](assets/assets/desain3d-dalam.png) |

### Prototype

| Tampak depan | Tampak belakang |
|:---:|:---:|
| ![Prototype depan](assets/assets/prototype-depan.jpg) | ![Prototype belakang](assets/assets/prototype-belakang.jpg) |

| Tampak samping | Tampak dalam |
|:---:|:---:|
| ![Prototype samping](assets/assets/prototype-samping.jpg) | ![Prototype dalam](assets/assets/prototype-dalam.jpg) |

### Rangkaian dan Software

| Rangkaian hardware | Program di Arduino IDE |
|:---:|:---:|
| ![Hardware](assets/assets/hardware-breadboard.jpg) | ![Arduino IDE](assets/assets/software-arduino-ide.jpg) |

## Struktur Repositori

```
.
├── firmware/
│   └── smart_fan/
│       └── smart_fan.ino      # program utama ESP32 (FSM, PWM, Deep Sleep)
├── assets/
│   └── assets/                # diagram, skematik, desain 3D, foto prototype dan pengujian
└── README.md
```

## Cara Menjalankan

1. Rakit rangkaian sesuai tabel pin dan skematik di atas.
2. Buka `firmware/smart_fan/smart_fan.ino` di **Arduino IDE** dengan board support ESP32 terpasang.
3. Pasang library: **LiquidCrystal_I2C** dan **DHT sensor library** (Adafruit). `Wire.h` dan `esp_sleep.h` sudah termasuk di core ESP32.
4. Pilih board **DOIT ESP32 DEVKIT V1**, lalu upload dan buka Serial Monitor di 115200 baud bila diperlukan.
5. Jika LCD tidak menampilkan apa pun, cek alamat I2C-nya (default kode ini `0x27`).

> Kode memakai API PWM lama (`ledcSetup` / `ledcAttachPin`), jadi gunakan ESP32 Arduino core 2.x. Pada core 3.x gantilah dengan `ledcAttach(pin, freq, resolusi)` dan `ledcWrite(pin, duty)`.

## Batasan dan Pengembangan Lanjutan

- Sensor PIR hanya mendeteksi gerakan, jadi orang yang diam lama bisa dianggap tidak ada.
- Mode otomatis hanya memakai suhu (belum mempertimbangkan kelembapan).
- Prototype masih skala laboratorium (struktur kardus), belum untuk penggunaan komersial.
- Konsumsi daya baru diestimasi dari datasheet. Pengukuran langsung dengan power meter akan memberi angka yang lebih akurat.
- Pengembangan ke depan: monitoring lewat IoT, penyimpanan data sensor, algoritma kontrol yang lebih adaptif, dan saklar daya untuk driver L298N.

## Teknologi

ESP32 · Arduino C++ · FSM · PWM · ADC · I2C · Deep Sleep (EXT1 wake-up) · DHT22 · PIR AM312 · L298N

## Developer

**Syarief Choirul Anwar**