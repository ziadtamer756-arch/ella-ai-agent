# ELLA — an Arabic AI voice agent on ESP32

ELLA is an Arabic-first voice assistant built on a low-cost ESP32 board. Hold the button,
ask in Arabic, and hear the answer out loud. It is a graduation project at New Mansoura
University (Egypt), entered in the Egypt AI & IoT Challenge, 11th edition — graduation
project track.

Live page: https://ziadtamer756-arch.github.io/ella-ai-agent/

## How it works

1. Hold the push-to-talk button and ask in Arabic. The analog microphone captures the voice.
2. The ESP32 streams the recorded audio over Wi-Fi to an AI service that turns speech into text.
3. The question goes to a language model, which answers in Arabic.
4. The reply comes back as audio and plays through the I2S amplifier and speaker.

## Hardware

| Part | Function | Connection |
| --- | --- | --- |
| ESP32 WROOM-32 DevKit (4 MB flash) | firmware, audio capture, Wi-Fi | 5V, GND, USB |
| Analog electret microphone | voice capture (needs bias network + divider) | GPIO34 |
| INMP441 (planned upgrade) | digital I2S microphone | SCK 26, WS 25, SD 33 |
| MAX98357A | I2S audio amplifier | BCLK 27, LRC 14, DIN 22 |
| Speaker, 3 W | plays the answer | amp output |
| Push-to-talk button | talk while held; BOOT held 3 s = Wi-Fi setup mode | GPIO4, GND |
| Power | 5 V 2 A USB charger, 1000 uF on the 5 V rail | USB 5V |
| Enclosure | acrylic case, 12 x 8 x 4 cm | — |

## Status

Working: board bring-up and firmware flashing, Wi-Fi connection and setup mode, microphone
capture and speaker output, push-to-talk and I2S amplifier wiring.

In progress: cleaner capture with a digital I2S microphone, shorter round trip between
question and spoken answer, acrylic enclosure.

Next: tuning the assistant for Egyptian Arabic in everyday use, a repeatable build guide,
field testing.

## Team

- Ziad Tamer — team lead, hardware and firmware
- Dr. Mohamed Fathy
- Osama M. Ramadan
- Ahmed M. Abdel Aal

## Contact

- LinkedIn: https://www.linkedin.com/in/ziad-tamer44/
- Portfolio: https://ziadtamer756-arch.github.io/portfolio/
