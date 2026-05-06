# Jam Digital Arduino dengan Buzzer 🕐

Sebuah proyek pembelajaran sistem tertanam (embedded systems) yang membuat **Jam Digital berbasis Arduino UNO** dengan fitur RTC (Real Time Clock) dan Buzzer. Proyek ini menggunakan **WOKWI Online Simulator** untuk simulasi virtual tanpa hardware fisik.

## ✨ Fitur Utama

- ⏰ **Jam Digital Real-Time** - Menampilkan waktu akurat menggunakan modul DS3231 RTC
- 📅 **Tanggal dan Hari** - Menampilkan hari, tanggal, bulan, dan tahun dalam bahasa Indonesia
- 🔊 **Buzzer/Speaker** - Menghasilkan nada beep pada setiap detik
- 📺 **LCD Display 20x4** - Antarmuka pengguna yang jelas dan informatif
- 🌐 **Simulasi Online** - Dapat diuji tanpa hardware fisik menggunakan WOKWI
- 💾 **Backup Daya RTC** - Menggunakan baterai backup sehingga waktu tetap akurat meski listrik mati

## 🛠️ Komponen yang Digunakan

| Komponen | Spesifikasi | Fungsi |
|----------|-----------|--------|
| **Arduino UNO** | ATmega328P | Mikrokontroler utama |
| **LCD Display** | 20x4 (LiquidCrystal) | Menampilkan waktu, tanggal, hari |
| **RTC Module** | DS3231 | Penyimpan waktu akurat |
| **Buzzer/Speaker** | 8Ω-16Ω | Menghasilkan suara beep |
| **I2C Komunikasi** | SDA, SCL | Untuk RTC (Pins A4, A5) |

## 📍 Konfigurasi Pin

```
Arduino UNO Pin Configuration:
┌─────────────────────────────────────┐
│ DISPLAY (LiquidCrystal)             │
├─────────────────────────────────────┤
│ RS (Register Select)    → Pin 7     │
│ EN (Enable)             → Pin 6     │
│ D4 (Data 4)             → Pin 5     │
│ D5 (Data 5)             → Pin 4     │
│ D6 (Data 6)             → Pin 3     │
│ D7 (Data 7)             → Pin 2     │
├─────────────────────────────────────┤
│ RTC (DS3231) I2C                    │
├─────────────────────────────────────┤
│ SDA (I2C Data)          → Pin A4    │
│ SCL (I2C Clock)         → Pin A5    │
├─────────────────────────────────────┤
│ BUZZER                              │
├─────────────────────────────────────┤
│ Buzzer/Speaker          → Pin 8     │
│ GND                     → GND       │
└─────────────────────────────────────┘
```

## 🚀 Cara Memulai

### Prasyarat
- [PlatformIO IDE](https://platformio.org/install) (VS Code Extension)
- [WOKWI Simulator](https://wokwi.com/) (Online, gratis)
- Arduino IDE atau Editor teks apapun

### Opsi 1: Simulasi dengan WOKWI (Recommended)

1. **Clone atau download proyek ini**
   ```bash
   git clone <url-repository>
   cd "Latihan Projek Jam Digital Arduino dengan Buzzer menggunakan Simulator Online WOKWI"
   ```

2. **Buka proyek di WOKWI**
   - Masuk ke [WOKWI](https://wokwi.com/)
   - Upload file `diagram.json` atau buka link simulator
   - Klik tombol "Play" untuk menjalankan simulasi

3. **Atau gunakan PlatformIO**
   ```bash
   # Build project
   pio run
   
   # Build dan upload untuk simulator
   pio run --environment uno
   ```

### Opsi 2: Upload ke Arduino UNO Fisik

1. **Persiapan Hardware**
   - Sambungkan komponen sesuai dengan konfigurasi pin di atas
   - Pastikan baterai backup RTC terpasang

2. **Build dan Upload**
   ```bash
   # Build project
   pio run
   
   # Upload ke Arduino
   pio run -t upload
   ```

3. **Kalibrasi Waktu** (Jika pertama kali)
   - RTC akan otomatis disesuaikan dengan waktu kompilasi
   - Untuk menyesuaikan waktu sesuai waktu saat ini, gunakan waktu sistem saat upload

## 📝 Struktur Kode

### Main Function (main.cpp)

```cpp
// Setup:
- Inisialisasi LCD 20x4
- Inisialisasi RTC DS3231
- Cek apakah RTC kehilangan daya
- Tampilkan pesan pembuka

// Loop:
- Baca waktu dari RTC
- Tampilkan hari, tanggal, waktu di LCD
- Generate nada di buzzer (50ms setiap detik)
- Update setiap 250ms
```

### Fitur Khusus

#### 🌍 Dukungan Bahasa Indonesia
```cpp
char nameDay[7][12] = {"Ahad", "Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu"};
```

#### 📊 Format Display 20x4
```
[Senin, 01/02/2026]    <- Baris 0
[       11:25,30]      <- Baris 1
[                ]     <- Baris 2
[SMP BQ Islamic...]   <- Baris 3
```

#### 🔔 Buzzer Control
- **Frekuensi**: 1000 Hz
- **Durasi**: 50 milidetik
- **Trigger**: Setiap update detik (selama 250ms loop)

## 📦 Library Dependency

```
Platform: ATMega AVR
Board: Arduino UNO

Dependencies:
- LiquidCrystal (fmalpartida) v1.5.0
- RTClib (Adafruit) v2.1.4
```

Instalasi otomatis via PlatformIO.

## 🔧 Konfigurasi Project

File `platformio.ini`:
```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
lib_deps = 
    fmalpartida/LiquidCrystal@^1.5.0
    adafruit/RTClib@^2.1.4
```

## 📚 Penjelasan Algoritma

### Flow Diagram

```
┌─────────────────┐
│     START       │
└────────┬────────┘
         │
    ┌────▼────────────────┐
    │ Inisialisasi Hardware│
    └────┬────────────────┘
         │
    ┌────▼────────────────┐
    │ Tampil Intro Screen │
    │ (1 detik)           │
    └────┬────────────────┘
         │
    ┌────▼────────────────┐
    │  Loop utama ◄─────┐ │
    │  (Setiap 250ms)   │ │
    └────┬────────────┬──┘ │
         │            │    │
    ┌────▼──┐  ┌──────▼──┐ │
    │Baca   │  │Buzzer ON│ │
    │RTC    │  └─────────┘ │
    └────┬──┘              │
         │                 │
    ┌────▼──────────────┐  │
    │Tampil ke LCD      │  │
    │- Hari, tanggal    │  │
    │- Waktu (HH,MM,SS) │  │
    │- Nama Sekolah     │  │
    └────┬──────────────┘  │
         │                 │
    ┌────▼────────────────┐│
    │ Delay 250ms         ││
    └────┬────────────────┘│
         │        Kembali ▼┘
         ▼
    [LOOP SELAMANYA]
```

### Pseudocode

```
PROCEDURE setup()
    SET Pin 10 as OUTPUT
    INITIALIZE LCD (20 columns, 4 rows)
    INITIALIZE RTC DS3231
    
    IF RTC kehilangan daya THEN
        ADJUST RTC dengan waktu kompilasi
    END IF
    
    PRINT "JAM DIGITAL" di LCD baris 0
    PRINT "LAB ROBOTIK" di LCD baris 1
    WAIT 1000 ms
    CLEAR LCD
END PROCEDURE

PROCEDURE printAngka(digits)
    IF digits < 10 THEN
        PRINT "0"
    END IF
    PRINT digits
END PROCEDURE

PROCEDURE loop()
    LOOP FOREVER
        now = GET_CURRENT_TIME_FROM_RTC()
        
        SET LCD cursor to (2, 0)
        PRINT day name
        PRINT ", "
        PRINT date (DD)
        PRINT "/"
        PRINT month (MM)
        PRINT "/"
        PRINT year (YYYY)
        
        SET LCD cursor to (5, 1)
        PRINT hour (HH)
        PRINT ","
        PRINT minute (MM)
        PRINT ","
        PRINT second (SS)
        
        SOUND buzzer at 1000 Hz for 50ms
        
        SET LCD cursor to (2, 3)
        PRINT "SMP BQ Islamic BS Bogor"
        
        WAIT 250 ms
    END LOOP
END PROCEDURE
```

## 🧪 Testing & Debugging

### Tes Unit
```bash
# Build dan test
pio run
pio test

# Atau gunakan monitor serial
pio device monitor --baud 9600
```

### Troubleshooting

| Masalah | Penyebab | Solusi |
|---------|---------|--------|
| LCD tidak menampilkan apa-apa | Kontras LCD tidak tepat | Adjust potentiometer di LCD |
| RTC selalu reset ke jam kompilasi | Baterai habis atau RTC tidak terhubung | Ganti baterai RTC atau cek koneksi I2C |
| Buzzer tidak bunyi | Pin 8 tidak terhubung atau frekuensi salah | Cek koneksi pin 8 dan GND |
| Build error "library not found" | Library belum diinstall | Jalankan `pio lib install` |

## 📋 Format Output LCD

### Contoh Display

```
Senin, 06/05/2026     (Baris 0)
       11:25,30       (Baris 1)
                      (Baris 2 - kosong)
SMP BQ Islamic BS Bogor (Baris 3)
```

### Update Rate
- **LCD Update**: Setiap 250 milidetik
- **Buzzer Beep**: Setiap detik (50ms tone)
- **RTC Read**: Setiap 250 milidetik

## 🎓 Materi Pembelajaran

Proyek ini mengajarkan konsep-konsep:

1. **Embedded Systems**
   - Inisialisasi hardware
   - I2C Communication (untuk RTC)
   - Digital Output (LCD, Buzzer)

2. **Real-Time Systems**
   - Pemeliharaan waktu akurat
   - Backup daya (RTC dengan baterai)
   - Time formatting

3. **User Interface**
   - LCD character display
   - Formatting waktu dan tanggal
   - Localization (Bahasa Indonesia)

4. **Arduino Programming**
   - Delay dan timing
   - Serial communication
   - Library integration

## 📄 Lisensi & Kredit

- **Proyek**: Latihan SMP BQ Islamic BS Bogor
- **Laboratorium**: Lab Robotik SMP BQ Islamic BS Bogor
- **Framework**: Arduino
- **Simulator**: [WOKWI.com](https://wokwi.com/)
- **IDE**: [PlatformIO](https://platformio.org/)

## 🤝 Kontribusi

Untuk meningkatkan proyek, Anda dapat:
1. Menambahkan fitur alarm
2. Menambahkan temperature sensor (DS3231 sudah punya)
3. Membuat pengaturan waktu via button
4. Menambahkan EEPROM untuk menyimpan preferensi

## 📞 Support

Jika mengalami masalah:
1. Periksa koneksi kabel
2. Pastikan library terinstall dengan baik
3. Verify konfigurasi pin di `main.cpp`
4. Coba dengan simulator WOKWI terlebih dahulu
5. Gunakan Serial Monitor untuk debug

---

**Happy Coding!** 🎉

*Selamat belajar dengan Arduino - Dari SMP BQ Islamic BS Bogor* 🚀
