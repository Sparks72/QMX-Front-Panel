# QMX Front Panel

A simple, one-screen front panel for the **QRP Labs QMX / QMX+**, running in your web browser. A big tuning knob, frequency display, meters and a scope with waterfall — including a **48 kHz IQ wide view with a built-in PC receiver**.

It is the light alternative to [Radio Room for QMX](https://sparks72.github.io/QMX-Radio-Room/): fewer features, one screen, made for tuning around the band.

**Open it here:** https://sparks72.github.io/QMX-Front-Panel/

## Features

- **Big tuning knob** that turns exactly with your mouse (200 steps per turn at the chosen step size), plus the mouse wheel for fine tuning. Steps 1 Hz to 10 kHz.
- **Frequency display**, VFO A/B, split, RIT, mode buttons (CW / DIGI / USB / LSB) and band buttons.
- **Meters:** S-meter, audio level and SWR (while transmitting).
- **AF and RF gain** sliders.
- **Scope and waterfall** with four views:
  - **Audio 0–3 kHz** (default): the radio's receive audio fills the screen.
  - **Audio 0–6 kHz** and **Audio 0–24 kHz** for a wider look.
  - **IQ 48 kHz wide view**: the panel switches the QMX to IQ mode (`Q91;`), shows 48 kHz of the band with real frequency labels, and its PC receiver (from Radio Room) demodulates the station on the dial in USB, LSB, CW or DIGI. **Click any signal to tune to it.** When you leave IQ view, stop audio or close the page, the radio is put back to normal audio (`Q90;`).
- The scope scales itself to the noise floor, so weak signals stand out.
- Monitor to speakers with volume and loudness boost.

## What you need

- A QMX or QMX+ connected by USB.
- **Chrome or Edge** on a PC (Web Serial is needed for CAT control).
- No installation and no baud rate to set: the QMX is a USB virtual COM port.

## How to use

1. Open the page and click **Connect CAT**, then choose the QMX's COM port.
2. Choose the QMX's audio device under **Audio input device** and click **Connect Audio**.
3. Tick **Monitor to speakers** if you want to listen through the PC.
4. Drag the knob to tune. Pick a **Scope view** to suit what you are doing.

### IQ view tips

- In CW mode the QMX shifts its IQ band by the CW pitch. Set **CW pitch** to the same value as the QMX's own CW sidetone setting.
- If signals move the wrong way when you tune, tick **Swap I/Q**.

## Offline use

Download `index.html` and open it in Chrome or Edge. Everything is in the one file.

## License

Apache 2.0

---

## ☕ Support

If this tool has been useful to you, you're welcome to buy me a coffee: **[paypal.me/PaulHarrison810](https://paypal.me/PaulHarrison810)**

More of my free browser tools: **[sparks72.github.io](https://sparks72.github.io/)**
