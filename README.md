# DDJ-SR2 Standalone Conversion

Turning a Pioneer **DDJ-SR2 + Serato** setup into a portable, "standalone-like" rig that removes the **laptop logistics** – without modifying the controller and without leaving Serato.

## The idea

The DDJ-SR2 is a great controller, but it needs a laptop running Serato. This project replaces the *general-purpose laptop and its setup ritual* with a dedicated, pre-configured, mounted x86 brain plus a screen and power, so the rig is effectively "power on and play."

## Key constraints (verified during research)

- **Serato DJ Pro runs only on x86-64 Windows/macOS** – not Linux, not Raspberry Pi/ARM, not Windows-on-ARM. So any Serato-preserving build uses an x86 PC; "no laptop" really means "no laptop *logistics*."
- **The DDJ-SR2 is not USB bus-powered.** It needs its own 12 V / 2 A (24 W) adapter (barrel 5.0 × 3.3 mm); USB-B 2.0 carries data only, requires the Pioneer driver, and should not go through a hub.
- Connecting the DDJ-SR2 hardware-unlocks Serato DJ Pro for free; it runs fully offline after a one-time activation.

## Approach

A refurbished **Intel i5 laptop as a dedicated brain** running Serato: proven lid-open first, then run lid-closed behind an 11.6" touchscreen for the standalone look. The controller stays unmodified on its own 12 V rail, the music library lives pre-analysed on a USB SSD, and power comes from mains with an optional AC power station as a battery bonus.

The make-or-break question for any build like this: **can a cheap x86 machine run Serato – including occasional stems – with zero audio dropouts?** Prove that on the bench before buying anything else.

## Status

Research and planning complete; build pending. Detailed design notes, BOM, and decision records are kept locally and are not published here.

---

*Estimates target Brisbane / AUD. Not affiliated with Pioneer DJ / AlphaTheta or Serato. A personal DIY project.*
