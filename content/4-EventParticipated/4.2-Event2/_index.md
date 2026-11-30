---
title: "Event 2"
date: 2026-10-26
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Smart Plushies for Children

### Event Purpose

**Smart Plushies for Children** (held on **Monday, October 26, 2026**, from **1:30 PM – 3:30 PM** at **EC2 36th Floor, Bitexco Tower, Ho Chi Minh City**) is a hands-on STEM and physical-computing workshop focused on turning ordinary stuffed toys into interactive, responsive smart plushies for children using the **BBC micro:bit V2**, **micro:bit CreateAI**, and **Microsoft MakeCode**.

### Key Highlights

#### Hardware & Platform Setup (BBC micro:bit V2)
- Explored the **BBC micro:bit V2** hardware capabilities tailored for soft toys without invasive wiring: built-in **speaker**, **capacitive touch logo**, **accelerometer**, **microphone**, and **5×5 LED matrix**, powered via USB during testing or a compact battery pack when placed inside a plushie.
- Introduced **micro:bit CreateAI** (`createai.microbit.org`) for collecting labeled accelerometer motion data (`Petting`, `Tapping`, `Resting`) and training lightweight gesture-recognition models alongside **Microsoft MakeCode** (Blocks and JavaScript).

#### Designing Interactive Plushie Behaviors
- Programmed responsive interactions in MakeCode JavaScript so the smart teddy bear reacts naturally to how a child plays with it:
  - **Petting / stroking the head:** Touching the golden capacitive logo (`input.onLogoEvent(TouchButtonEvent.Touched)`) shows a happy icon and plays a playful `giggle` sound.
  - **Tapping / knocking the head:** Detecting a sharp `3g` impact (`input.onGesture(Gesture.ThreeG)`) shows a sad expression and plays a `sad` sound.
  - **Voice greeting ("Hello!"):** Detecting a voice via the onboard microphone (`input.onSound(DetectedSound.Loud)`) scrolls `"HI"` on the LED matrix and responds with a `hello` sound.

#### Hands-On Troubleshooting & Calibration
- **Firmware flashing workflow:** Verified that clicking **Download** in MakeCode only saves a `.hex` file locally unless paired via **WebUSB** (`Connect device`), or manually dragged onto the `MICROBIT` drive until the rear yellow LED finishes blinking.
- **Fixing the mic–speaker feedback loop:** Because the micro:bit V2 microphone and speaker sit right next to each other, the toy initially re-triggered itself in an endless audio loop. Resolved by introducing an `isBusy` state flag with a short `basic.pause(...)` cooldown after each sound and raising `input.setSoundThreshold(SoundThreshold.Loud, 160)` to filter out background room noise.

### Key Takeaways

#### Embedded Sensors & Edge AI Basics
- **Sensor mapping matters:** Choosing the right sensor for each physical action (capacitive touch for gentle petting, accelerometer threshold for tapping, microphone loudness threshold for voice cues) makes interactions feel intuitive and reliable.
- **Data-driven vs rule-based logic:** Seeing both **micro:bit CreateAI** (ML-based motion classification) and direct MakeCode event handlers clarified when simple threshold rules suffice versus when ML gesture training adds flexibility.

#### Practical Hardware Debugging
- **Physical constraints shape code:** Real hardware introduces issues simulators don't show such as speaker-to-mic acoustic feedback, ambient noise sensitivity, and physical placement of the board inside plush fabric so capacitive touch still registers.
- **State guards prevent race conditions:** Using a simple `isBusy` lock and cooldown period keeps overlapping sensor triggers from colliding.

### Applying to Work

- **Event-driven mindset:** Reinforced how event handlers, debounce/cooldown guards, and clean state flags apply equally to embedded microcontrollers and cloud/IoT backend pipelines.
- **IoT & edge awareness:** Understanding sensor calibration and noise filtering on edge devices provides better context when designing cloud ingestion and filtering workflows for IoT backends.

### Event Experience

Participating in the **Smart Plushies for Children** session on October 26, 2026 was a refreshing, hands-on break from purely screen-based cloud labs—bringing together hardware tinkering, quick iteration, and practical problem-solving.

#### Hands-on prototyping with micro:bit V2
- Starting from a blank MakeCode workspace, it was satisfying to test how quickly a compact board could turn a regular teddy bear into an interactive toy that reacts to touch, taps, and voice.
- Switching between **Blocks** and **JavaScript** in MakeCode made it straightforward to prototype logic quickly and debug sensor parameters cleanly.

#### Memorable debugging moment
- One of the most useful moments during the session was figuring out why the plushie kept playing sounds on its own right after flashing the voice-response,code-discovering, the speaker–microphone feedback loop and fixing it with an `isBusy` flag and a higher loudness threshold (`160`).

#### Lessons learned
- Even small embedded projects require careful attention to physical environment factors (background noise, fabric thickness over the touch sensor, and flashing steps).
- Testing directly on physical hardware early exposes real edge cases much faster than relying solely on browser simulators.

#### Some event photos

<div style="display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; align-items: start; margin: 1.5rem 0;">
  <img src="/images/4-EventParticipated/4.2-Event2/1795860457422_192939739005777189_4149877939920958495_c2f1ec099be994b0621857ca63d87970.jpg" alt="Plushie shell and battery pack before assembling the micro:bit V2 inside" style="width: 100%; height: auto; margin: 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);">
  <img src="/images/4-EventParticipated/4.2-Event2/1795860457383_192939739005777189_4149877939920958495_e6b961e26c8c76eaf80405893473e322.jpg" alt="Finished smart teddy bear with embedded micro:bit V2" style="width: 100%; height: auto; margin: 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);">
  <img src="/images/4-EventParticipated/4.2-Event2/1795860457447_192939739005777189_4149877939920958495_ae793874ff44cf7f6bbed406463cf883.jpg" alt="Check-in selfie during the Smart Plushies for Children session" style="width: 100%; height: auto; margin: 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);">
</div>

> Overall, the session was a fun, meaningful, and practical hands-on experience combining creative hardware prototyping with simple AI/sensor logic for children’s smart toys.
