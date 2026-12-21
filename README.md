# SIGNALINK MVP-1

> **Sense. Process. Communicate. Assist.**

SIGNALINK MVP-1 is a browser-based assistive communication proof of concept. It explores how selected hand gestures can be detected and converted into readable and spoken communication outputs, with an optional Bluetooth Low Energy (BLE) text bridge to a microcontroller display.

**Live demo:** https://swetha-mint.github.io/SIGNALINK-MVP-1/  
**Source code:** https://github.com/Swetha-mint/SIGNALINK-MVP-1

---

## What this prototype demonstrates

1. A user opens the web app directly or through an NFC tag that points to its URL.
2. The user grants camera permission.
3. MediaPipe Hand Landmarker tracks hand landmarks in the browser.
4. The prototype classifies a limited set of supported gestures.
5. Recognised gesture events are displayed and can be spoken using browser text-to-speech.
6. When a compatible BLE UART device is connected, recognised gesture text can be sent to the device.

### Supported gesture vocabulary

| Hand input | Recognised output |
| --- | --- |
| Open hand | HELLO |
| Closed fist | STOP |
| Thumb up | YES |

This is a limited, controlled vocabulary for a proof of concept. **It is not a complete sign-language translator and does not interpret unrestricted signing.**

## Prototype features

- **Hand-landmark visualisation:** the camera feed is used as an input sensor; the interface displays the landmark representation rather than a visible camera preview.
- **Gesture stabilisation:** a gesture must remain consistent across multiple observations before it is accepted as an event.
- **Temporal buffer:** up to three recognised gesture events can be combined into a short communication output.
- **Speech output:** browser speech synthesis can read the current communication output aloud.
- **BLE text bridge:** the app can connect to a compatible BLE UART peripheral and send recognised text.
- **Installable web app:** a service worker caches the application shell and attempts to cache the MediaPipe runtime and model for offline use.

Offline behaviour depends on successful caching of the external runtime and model on the device. First-time setup and browser support may require an internet connection.

## Technology

- HTML, CSS and JavaScript
- Browser MediaDevices camera API
- MediaPipe Tasks Vision — Hand Landmarker
- Web Speech API — speech synthesis
- Web Bluetooth API — optional BLE UART communication
- Service Worker and Web App Manifest — application caching and installation

The MediaPipe runtime and hand-landmarker model are loaded from external CDN/model hosting locations. Review their respective terms and licences when redistributing or deploying this project.

## Hardware implementation

The repository also contains a hardware implementation record describing a demonstrator architecture:

- **Text path:** browser gesture output → BLE UART → ATmega328P → SSD1306 I²C OLED.
- **Audio path:** browser text-to-speech → phone audio output → analogue audio connection → LM386 amplifier → speaker.
- **NFC role:** opens the web app URL; it does not transmit recognised gesture data.

The hardware page documents the intended integration and verification checklist. Component selection or documentation should not be interpreted as proof that the complete hardware system has been built and validated.

[Read the hardware implementation notes](hardware-implementation.html).

## Run locally

Use a local HTTP server so the browser can access camera and other secure-context features.

    python -m http.server 8000

Then open:

    http://localhost:8000

Use a supported browser and grant camera permission. BLE support depends on browser, operating system and peripheral compatibility; Web Bluetooth is not available in every browser.

## Current scope and limitations

- Three selected gestures: HELLO, STOP and YES.
- Camera permission is required for gesture input.
- Gesture recognition is a controlled proof of concept, not general sign-language understanding.
- Recognition performance can vary with camera quality, lighting, hand position and movement.
- BLE communication requires a compatible peripheral and matching service/characteristic configuration.
- The hardware integration is documented separately and must be validated subsystem by subsystem.

## Development direction

Future work may explore a broader validated gesture vocabulary, improved recognition robustness, more accessible interaction, and a compact offline hardware interface. These are development directions, not capabilities claimed as complete in MVP-1.

## Project status

**Stage:** Prototype / proof of concept.

Feedback on usability, recognition reliability, accessibility and the hardware communication path is welcome. Please use GitHub Issues for specific, reproducible feedback.

## Licence

This project is licensed under the **GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)**. See [LICENSE](LICENSE) for the licence text.

Copyright © 2026 Swetha Senthilkumar.
