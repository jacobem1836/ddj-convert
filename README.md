# DDJ-SR2 Standalone Conversion

Turning a Pioneer **DDJ-SR2 + Serato** setup into an integrated, **XDJ-RX3-style** unit – a screen mounted on the controller and the computer hidden – without modifying the controller and without leaving Serato.

## The idea

The DDJ-SR2 needs a laptop running Serato. This project hides a small computer and mounts a screen **on** the controller (centred above the mixer, like an XDJ), so the whole thing reads as one standalone piece and you browse/load tracks from the controller itself.

## Key facts (verified during research)

- **Serato DJ Pro runs only on x86-64 Windows/macOS** – not Linux, not Raspberry Pi/ARM. So the hidden brain is a small **x86 mini PC**; "no laptop" means no *visible, general-purpose* laptop, not "no x86 PC."
- **The DDJ-SR2 is not USB bus-powered** – it needs its own 12 V/2 A (24 W) adapter (barrel 5.0 × 3.3 mm); USB-B 2.0 carries data only, needs the Pioneer driver, no hubs.
- **The SR2 already browses Serato:** its rotary selector + Load buttons navigate and load tracks, so the mounted screen can be **non-touch** – it just displays Serato.
- Connecting the DDJ-SR2 hardware-unlocks Serato DJ Pro for free; it runs fully offline after a one-time activation.

## Approach

- **Brain:** a hidden compact **Ryzen 5 mini PC** running Serato (small enough to tuck behind the screen, strong enough for occasional stems – where a cheaper N100 is a gamble).
- **Screen:** a **10.1" non-touch HDMI monitor** centred above the mixer.
- **Mount:** a **clamp-on bridge** gripping the rear lip with padded jaws – fully removable, no mods to the controller.
- **Interaction:** browse/load with the SR2's own rotary selector + Load buttons.

The make-or-break question for any build like this: **can a small x86 machine run Serato – including occasional stems – with zero audio dropouts?** Prove that on the bench before buying the screen or building the bracket.

## Status

Research and planning complete; build pending. Detailed design notes, mechanical drawings, BOM, and decision records are kept locally and not published here.

---

*Estimates target Brisbane / AUD. Not affiliated with Pioneer DJ / AlphaTheta or Serato. A personal DIY project.*
