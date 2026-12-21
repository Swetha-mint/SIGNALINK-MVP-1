# SIGNALINK MVP-1

> **Sense. Process. Communicate. Assist.**

SIGNALINK MVP-1 is an early browser-based proof of concept exploring one focused accessibility interaction: detecting a small set of hand gestures and presenting the recognised meaning as readable text and optional speech.

The project is being developed around a practical question: **can a simple, accessible interface make a few common communication intents easier to express in a supported interaction?** This prototype is an engineering starting point—not a claim that the wider communication needs of Deaf and hard-of-hearing people have been solved.

<p align="center">
  <a href="https://swetha-mint.github.io/SIGNALINK-MVP-1/"><strong>Open the live MVP-1 demo</strong></a>
  ·
  <a href="hardware-implementation.html">Hardware implementation record</a>
</p>

## 1. Current capability

The current prototype supports three selected gesture labels:

| Hand input | Prototype output |
| --- | --- |
| Open hand | HELLO |
| Closed fist | STOP |
| Thumb up | YES |

A typical interaction:

1. Open the web app directly or use an NFC tag that points to its URL.
2. Grant camera permission when prompted.
3. The browser uses MediaPipe Hand Landmarker to track hand landmarks.
4. The prototype classifies supported gestures from the landmark observations.
5. A recognised output is shown as text and can be spoken using browser text-to-speech.
6. If a compatible BLE UART peripheral is available, the recognised text can be sent to it.

**Scope boundary:** this is a limited, controlled gesture vocabulary. It is not a sign-language translator, does not interpret unrestricted signing, and should not be used as a substitute for a qualified interpreter or other communication support.

## 2. Why this prototype exists

Communication access can be difficult in everyday service and learning environments when people do not share a language or communication method. SIGNALINK explores whether a compact, low-friction assistive interface could support selected interactions in settings such as reception desks, counters and school offices.

These are intended application contexts, not validated deployments. The next step is to learn from Deaf and hard-of-hearing people and accessibility practitioners whether the interaction is understandable, useful and appropriate.

## 3. Implemented features

- **Hand-landmark visualisation:** the interface presents a landmark representation rather than a visible camera preview.
- **Gesture stabilisation:** a gesture must remain consistent across multiple observations before it is accepted as an event.
- **Short output buffer:** up to three recognised gesture events can be combined into a short communication output.
- **Speech output:** browser speech synthesis can read the current communication output aloud.
- **Optional BLE text bridge:** recognised text can be sent to a compatible BLE UART peripheral.
- **Installable web app:** a service worker caches the application shell and attempts to cache the MediaPipe runtime and model.

Offline behaviour depends on successful caching of external runtime/model assets and browser support. First-time setup may require an internet connection. Camera access requires permission and a supported browser context.

## 4. System overview

```text
Camera input
    |
MediaPipe Hand Landmarker
    |
Hand landmark observations
    |
Supported gesture classification
    |
Recognised text output
    |----------------------|
    |                      |
On-screen text        Browser speech
    |
Optional BLE UART
    |
Compatible peripheral
```

The NFC tag is an access point: it opens the web app URL. It does not detect gestures or transmit recognised gesture data.

## 5. Technology

- HTML, CSS and JavaScript
- Browser MediaDevices camera API
- MediaPipe Tasks Vision — Hand Landmarker
- Web Speech API — speech synthesis
- Web Bluetooth API — optional BLE UART communication
- Service Worker and Web App Manifest — application caching and installation

The MediaPipe runtime and hand-landmarker model are loaded from external CDN/model-hosting locations. Review their respective terms and licences when redistributing or deploying this project.

## 6. Hardware implementation record

The repository includes a separate page documenting the proposed demonstrator architecture:

- **Text path:** browser gesture output → BLE UART → ATmega328P → SSD1306 I²C OLED.
- **Audio path:** browser text-to-speech → phone audio output → analogue audio connection → LM386 amplifier → speaker.
- **NFC role:** opens the web app URL only.

The hardware page records component choices, responsibilities and a verification checklist. **A documented design or assigned task is not proof of a completed subsystem.** Hardware status should be updated only when the relevant physical test and evidence are available.

[Read the hardware implementation notes](hardware-implementation.html).

## 7. Limitations and responsible use

- Only three selected gesture labels are currently in scope: HELLO, STOP and YES.
- Recognition can vary with lighting, camera quality, hand position, movement and individual differences.
- The prototype does not understand grammar, context, facial expression or unrestricted sign-language use.
- It has not yet been established as reliable or useful through structured testing with intended users.
- BLE requires a compatible peripheral and matching service/characteristic configuration.
- Offline operation depends on successful caching and browser compatibility.
- Do not rely on the prototype for urgent, medical, legal or other high-stakes communication.

The project should be evaluated with the participation and guidance of Deaf and hard-of-hearing people. Feedback should be voluntary, informed and used to improve the design—not treated as endorsement of the product.

## 8. Validation priorities

The next development milestone is evidence, not a larger feature list.

1. **Recognition reliability:** test each supported gesture across varied lighting, distances, backgrounds and users; record successes, failures and conditions.
2. **Usability:** ask intended users whether the interaction, labels and feedback are understandable and comfortable.
3. **Communication usefulness:** assess whether the three outputs help in a clearly defined interaction, and identify where they do not.
4. **Accessibility:** review visual clarity, speech behaviour, instructions and alternatives when camera input is unavailable.
5. **Hardware integration:** test BLE transfer, OLED display and audio output as separate subsystems before claiming end-to-end operation.

A structured test-record template is provided in [VALIDATION.md](VALIDATION.md).

## 9. Project status

**Stage:** Early prototype / proof of concept.

**Demonstrated scope:** browser-based detection of three selected gesture labels with text output and optional speech; optional BLE text path is implemented in the software interface and depends on compatible hardware.

**Not yet established:** broad sign-language interpretation, real-world accessibility impact, general recognition accuracy, and complete hardware-system validation.

Specific, reproducible technical feedback is welcome through GitHub Issues. User-experience feedback should be gathered respectfully from people with relevant lived experience and accessibility expertise.

## Licence

This project is licensed under the **Apache License 2.0**. See [LICENSE](LICENSE) for the licence text.

Copyright © 2026 Swetha Senthilkumar.
