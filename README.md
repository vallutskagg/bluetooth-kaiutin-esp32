# ESP32 Bluetooth -kaiutin PCM5102-DACilla

Tämä projekti tekee ESP32:sta Bluetooth A2DP -vastaanottimen. Puhelin lähettää äänen Bluetoothilla ESP32:lle, ESP32 purkaa äänen digitaaliseksi I2S-dataksi, PCM5102 muuttaa sen analogiseksi audioksi ja Logitech-kaiutin toistaa äänen AUX-sisääntulosta.

## Arkkitehtuuri

```text
Puhelin
  |
  | Bluetooth A2DP
  v
ESP32
  |
  | I2S, digitaalinen audio
  v
PCM5102 DAC
  |
  | analoginen audio
  v
Logitech-kaiutin / AUX
```

ESP32 ei anna analogista ääntä tästä kytkennästä. Se lähettää vain digitaalisen I2S-signaalin PCM5102-DACille.

Tässä projektissa käytetään ESP32-A2DP-kirjaston oletus-I2S-ulostuloa. Älä lisää `i2s_pin_config_t`-määritystä tai `a2dp_sink.set_pin_config(...)`-kutsua, koska se voi joissain ESP32-A2DP + PCM5102 -kokoonpanoissa johtaa tilanteeseen, jossa Bluetooth-yhteys toimii mutta ääni ei kuulu.

## Osat

- ESP32 DevKit
- PCM5102 I2S DAC -moduuli
- Logitech-kaiutin tai muu AUX-sisääntulolla toimiva vahvistin/kaiutin
- 3,5 mm audiokaapeli tai johdot vasemmalle/oikealle kanavalle ja maalle
- Hyppyjohtoja

## Kytkentä

### ESP32 -> PCM5102

| ESP32 | PCM5102 | Merkitys |
| --- | --- | --- |
| GPIO26 | BCK | I2S bit clock |
| GPIO25 | WS / LRCK / LCK | vasen/oikea kanavakello |
| GPIO22 | DIN | digitaalinen äänidata |
| 3.3V | VCC / VIN | käyttöjännite |
| GND | GND | yhteinen maa |

### PCM5102 ohjauspinnit

| PCM5102 | Kytkentä | Merkitys |
| --- | --- | --- |
| XSMT / XMT | 3.3V | avaa DACin ulostulon |
| SCK | GND, jos moduulissa pinni on näkyvissä | PCM5102 voi muodostaa kellon BCK:sta |
| FMT | GND, jos moduulissa pinni on näkyvissä | I2S-formaatti |

Kaikissa PCM5102-moduuleissa kaikkia ohjauspinniä ei ole tuotuna ulos. Tärkein on XSMT/XMT: jos se jää alas tai kellumaan, ääni voi olla täysin mykkä.

### PCM5102 -> Logitech-kaiutin

| PCM5102 | AUX / kaiutin |
| --- | --- |
| L / LOUT | AUX vasen kanava |
| R / ROUT | AUX oikea kanava |
| GND | AUX maa |

Jos käytät 3,5 mm stereoplugia:

- kärki = vasen kanava
- rengas = oikea kanava
- kanta = maa

## Ohjelma

Koodi on tiedostossa `src/main.cpp`. Se:

1. käynnistää sarjamonitorin nopeudella `115200`
2. käynnistää ESP32-A2DP-kirjaston oletus-I2S-ulostulon:
   - BCK = GPIO26
   - WS/LRCK = GPIO25
   - DIN = GPIO22
3. käynnistää Bluetooth-laitteen nimellä `ESP32 Speaker`

Puhelimessa laite näkyy Bluetooth-listassa nimellä `ESP32 Speaker`.

Koodin pitää pysyä näin yksinkertaisena:

```cpp
#include <Arduino.h>
#include "BluetoothA2DPSink.h"

BluetoothA2DPSink a2dp_sink;

void setup() {
  Serial.begin(115200);

  a2dp_sink.start("ESP32 Speaker");
}

void loop() {}
```

## Asennus ja lähetys ESP32:lle

Asenna ensin VS Code ja PlatformIO-lisäosa. Avaa tämä projektikansio PlatformIO:ssa.

Komentoriviltä projektin voi rakentaa ja lähettää näin:

```powershell
pio run
pio run --target upload
pio device monitor
```

Jos PowerShell sanoo, että `pio`-komentoa ei löydy, käytä PlatformIO:n koko polkua:

```powershell
& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" run
& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" run --target upload
& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" device monitor
```

Jos käytät VS Codea, voit myös painaa PlatformIO:n:

- Build
- Upload
- Monitor

Sarjamonitorin nopeus on määritetty tiedostossa `platformio.ini`:

```ini
monitor_speed = 115200
```

## Käyttö

1. Kytke ESP32 ja PCM5102 taulukon mukaan.
2. Kytke PCM5102:n analoginen ulostulo Logitech-kaiuttimen AUX-sisääntuloon.
3. Lähetä ohjelma ESP32:lle.
4. Avaa puhelimen Bluetooth-asetukset.
5. Yhdistä laitteeseen `ESP32 Speaker`.
6. Toista musiikkia puhelimesta.

## Vianhaku

- Ei ääntä: tarkista erityisesti `XSMT/XMT -> 3.3V`.
- Ei ääntä: varmista, että ESP32:n GND ja PCM5102:n GND ovat yhdessä.
- Ei ääntä: tarkista, että AUX-maa on samassa maassa PCM5102:n kanssa.
- Rätisee: käytä lyhyempiä johtoja I2S-signaaleille.
- Puhelin ei löydä laitetta: resetoi ESP32 ja avaa Bluetooth-haku uudestaan.
- Ääni kuuluu vain toisesta kanavasta: tarkista PCM5102:n L/R-johdot ja 3,5 mm plugi.


