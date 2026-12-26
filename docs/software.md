# Software setup

There is no code for this project here yet. It is still being written and tested, and will be added later. This page lists what the board needs, so you can get it ready or write your own.

## What to install

| What | Why | Where |
|---|---|---|
| Arduino IDE 2 | Writes and uploads code | [arduino.cc/en/software](https://www.arduino.cc/en/software) |
| ESP8266 Arduino core | Adds the NodeMCU to the Arduino IDE. It brings the compiler, the Espressif SDK and the upload tool, so no separate SDK is needed | [github.com/esp8266/Arduino](https://github.com/esp8266/Arduino) |
| CP210x USB driver | Only if the board does not show up as a serial port. It is for boards with a CP2102 USB chip | [Silicon Labs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) |

You also need a micro-USB cable that carries data. Some cables only charge.

## Set up the board

1. In the Arduino IDE, open **File > Preferences** and add this to the additional boards manager URLs:
   `https://arduino.esp8266.com/stable/package_esp8266com_index.json`
2. Open the **Boards Manager** and install **esp8266 by ESP8266 Community**.
3. Choose **Tools > Board > NodeMCU 1.0 (ESP-12E Module)** and the board's serial port.
4. Upload **File > Examples > 01.Basics > Blink** to check that everything works. Do this with the motor supply switched off.

Prefer [PlatformIO](https://docs.platformio.org/en/latest/platforms/espressif8266.html)? Use platform `espressif8266`, board `nodemcuv2` and framework `arduino`.

## Useful libraries

Both of these compile for the NodeMCU, but have not been tested with this hardware.

- **Encoders:** [Encoder](https://github.com/PaulStoffregen/Encoder) by Paul Stoffregen, also in the Arduino Library Manager. It counts all four edges of each encoder cycle using interrupts.
- **Motor driver:** [SparkFun TB6612FNG library](https://github.com/sparkfun/SparkFun_TB6612FNG_Arduino_Library). It is good for learning how the driver works, but it **does not fit this wiring as it is**. It sets the speed on separate PWM pins, and here PWMA and PWMB are tied to 3.3 V. No library is needed, though: `analogWrite` on the AIN and BIN pins sets both speed and direction.

## If you write your own code

- **Pins:** use the [pin table in the wiring guide](wiring.md#pins).
- **Driver on and off:** D2 (STBY) must be high for the motors to run. Keep it low while the board starts.
- **Encoder pins:** turn on the internal pull-ups for D1, D5, D6 and D7.
- **Interrupts:** the ESP8266 has no hardware encoder counters, so every edge needs an interrupt. Mark those functions with `IRAM_ATTR`, or the board will crash.
- **Wi-Fi:** switch it off if you do not need it. It takes processor time away from counting.
- **Travel limits:** the motors can force the mount. Keep to the limits in the [KC1T](../hardware/kc1t/README.md#travel-limit) and [KM100](../hardware/km100/README.md#travel-limit) guides.
- **First tests:** run the motors off the mount.

## Reference

- [ESP8266 Arduino core documentation](https://arduino-esp8266.readthedocs.io/en/latest/)
- [SparkFun TB6612FNG hookup guide](https://learn.sparkfun.com/tutorials/tb6612fng-hookup-guide)
