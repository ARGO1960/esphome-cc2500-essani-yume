# ESPHome CC2500 2.4 GHz RF Bridge voor Essani / YUME Kastverlichting

Met dit project bestuur je **Essani / YUME kastverlichting** (gebaseerd op de `LT1825` 2.4 GHz GFSK-transceiver) volledig lokaal vanuit **Home Assistant** met een **ESP32-C3 SuperMini (0.42" OLED)** en een **CC2500 RF-module (`1826-V1.0`)**—zonder externe libraries, rechtstreeks via SPI in ESPHome!

## Benodigde Hardware
* **ESP32-C3 SuperMini** met ingebouwd **0.42" OLED-scherm** (`72x40` SH1106/SSD1306 op `GPIO5`/`GPIO6`)
* **CC2500 2.4 GHz transceiver module** (PCB-versie `1826-V1.0`, let op de pinout!)
* Dunne soldeerdraadjes (3.3V voeding, **géén 5V gebruiken!**)

## Aansluitschema (`1826-V1.0` CC2500 -> ESP32-C3 SuperMini)
> **Let op:** Bij de veelvoorkomende `1826-V1.0` CC2500-module zit **GND op pin 6** (en niet op pin 2). Controleer dit altijd met een multimeter vóór je spanning aansluit.

| Pin `1826-V1.0` (links -> rechts) | Pin-naam | ESP32-C3 Pin | Functie |
| :--- | :--- | :--- | :--- |
| **1** | **VCC** | **3V3** | Voeding (strikt 3.3V) |
| **2** | **SI** (MOSI) | **GPIO 7** | SPI Data Out |
| **3** | **SCLK** (SCK) | **GPIO 4** | SPI Clock |
| **4** | **SO** (MISO) | **GPIO 2** | SPI Data In |
| **5** | **GDO2** | *Niet aansluiten* | Ongebruikt |
| **6** | **GND** | **GND** | Massa |
| **7** | **GDO0** | **GPIO 3** | Optioneel / Interrupt |
| **8** | **CSn** | **GPIO 10** | SPI Chip Select |

## Protocol-details (`LT1825` / Essani YUME)
* **Frequentie:** `2452.000 MHz`
* **Modulatie:** `GFSK`, `125 kbps`, `~47 kHz` frequentiezwaai
* **Sync-word:** `0x6B 0x7D` (16-bit)
* **Pakketlengte:** `18 bytes` vaste lengte (TX FIFO via SPI)
* **Opbouw pakket:** `91 71 AA 10 01 00 50 [ID1] [ID2] [CMD] 00 8A 00 34 [SEQ] [CRC1] [CRC2] [CRC3]`
  * `ID1 ID2`: Uniek kast-ID (bijv. `05 A5` of `04 FF`)
  * `CMD`: `0xE1` = Aan, `0xD2` = Uit, `0xC5` = Max (100%), `0xC6` = Min (10%)

## Functionaliteiten
* **Twee aparte lamp-entiteiten** (`YUME TV-Kast` en `YUME Dressoir`) in Home Assistant.
* **Directe eindstanden** (`Max 100%` en `Min 10%`) per kast voor gebruik in automatiseringen.
* **0.42" OLED-display:** Toont standaard de status (`AAN`/`UIT`) van beide kasten.
* **Ingebouwde diagnoseknop (`KEY2` / `GPIO9`):** Druk op de knop rechts op de ESP32-C3 om 10 seconden lang het verbonden WiFi-netwerk, de RSSI en het IP-adres op het schermpje te tonen.

## Eigen kast-codes uitlezen (Sniffer-modus)
Heb je een andere Essani/YUME-kast met een eigen afstandsbediening? Gebruik dan het meegeleverde `cc2500-sniffer.yaml` bestand:
1. Flash `cc2500-sniffer.yaml` en open de ESPHome-logs.
2. Houd je afstandsbediening op ~20 cm van de CC2500 en druk op **Aan**, **Uit**, **Lichter (vasthouden)** en **Donkerder (vasthouden)**.
3. Kopieer de 18-byte hex-reeksen uit de log (`[CC2500_RX]`) naar de `send_yume_pkt`-regels in `cc2500-rf-bridge.yaml`.
