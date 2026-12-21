# SIGNALINK MVP-1 — Validation record

This document is a test-planning and evidence template. Blank fields mean that a test has not yet been recorded; they must not be interpreted as a pass.

## Purpose

Evaluate whether the current three-gesture proof of concept is technically consistent, understandable and useful in a narrowly defined interaction.

The prototype currently maps:
- Open hand → HELLO
- Closed fist → STOP
- Thumb up → YES

It is not a sign-language translator and is not intended for urgent or high-stakes communication.

## Before testing with people

- Explain what the prototype does and does not do.
- Obtain informed, voluntary consent; participation must be optional.
- Do not record or publish identifiable images, video, names or personal stories without separate, explicit permission.
- Allow participants to stop at any time.
- Do not describe a participant's feedback as endorsement.
- Where possible, involve Deaf and hard-of-hearing participants and accessibility practitioners in deciding what should be tested and how.

## Test record

Copy this section for each test session.

| Field | Record |
| --- | --- |
| Test ID | |
| Date / build version | |
| Test environment | |
| Device / browser | |
| Gesture tested | |
| Conditions (lighting, distance, background) | |
| Expected output | |
| Observed output | |
| Correct recognition? | |
| Delay / stability notes | |
| Failure or ambiguity | |
| Follow-up action | |

Avoid collecting personal information that is not necessary for the test.

## Technical test checklist

### Browser gesture path

- [ ] Camera permission prompt is clear.
- [ ] The app handles permission denial gracefully.
- [ ] Each supported gesture can be tested independently.
- [ ] Recognition stabilisation reduces accidental repeated events.
- [ ] Incorrect or uncertain recognition is visible to the tester.
- [ ] Text output matches the recognised gesture.
- [ ] Speech output can be enabled and is understandable.
- [ ] The app remains usable when camera access is unavailable.

### BLE text path

- [ ] Actual BLE peripheral model is recorded.
- [ ] Service and characteristic UUIDs are verified.
- [ ] Connection and disconnection states are handled.
- [ ] A known test string is received correctly.
- [ ] Reconnection behaviour is recorded.
- [ ] OLED output is checked independently of gesture recognition.

### Audio path

- [ ] Audio input level is checked.
- [ ] Amplifier supply and speaker connection are verified.
- [ ] Speech is audible and intelligible at the intended test distance.
- [ ] Noise, distortion and power limitations are recorded.

## Evidence summary

Do not report an accuracy percentage unless the number of trials, test conditions, success definition and raw counts are recorded.

| Measure | Result |
| --- | --- |
| Total trials | |
| Correct recognitions | |
| Incorrect recognitions | |
| Missed recognitions | |
| Conditions with most errors | |
| Participant usability feedback summary | |
| Known limitations | |
| Next change to test | |

## Decision after testing

Choose one and explain the evidence:

- **Continue:** current behaviour is adequate for the next controlled test.
- **Revise:** specific issues need correction before further testing.
- **Pause:** the current interaction is not sufficiently clear, reliable or appropriate.

A successful technical test does not by itself establish accessibility or real-world impact. Those require user-centred evaluation.
