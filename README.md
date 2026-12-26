# Impy

A one-knob MOSFET booster, named after impedance. A VST3, Audio Unit (Mac) and standalone app by Umberfield. Turn the knob and the puck climbs the tower;
when the transistor runs out of voltage, the bell rings.

It is our own model of the well-known one-transistor booster circuit (a BS170 on 9 volts, two 10M resistors at the gate, 5.1k at the
drain, a 5k reverse-log knob at the source), worked out from circuit theory and published measurements. No maker's name, art or
code is used, and no original pedal has been measured.

## Controls
* **Boost**: the original's one knob, from no boost to about 37 dB. It starts at 60 %: about 23 dB, and still clean with ordinary
  pickups. Above that the 9 volts start to run out on hard playing.
* **Hardwired**: a builder's variation. The knob comes out and the transistor goes straight to ground: 38 dB, all the time.
* **Pickup loading**: *Off*, *Single coil* or *Humbucker*. This input is about 3.3 megohms with the knob down but only about
  120 kilohms at full boost, which takes the edge off a guitar's pickups. A guitar recorded straight into an interface missed that;
  this puts it back. It assumes the interface's instrument input was 1 megohm.
* **Match loudness**: on, the extra level is taken back so you judge the tone. It starts off, so you hear the boost.
* **Input**: -24 to +12 dB, ahead of the transistor. Turn it down for a cleaner and quieter boost, which suits *Hardwired*, or up to
  push it harder. At 0, where it starts, everything sounds as it did before 0.1.3. Presets leave it and Output where you set them.
* **Output**: -36 to +12 dB. It starts at -13 dB, so switching the pedal in is about a 10 dB jump. Turn it up to 0 to send the whole
  boost into the amp or pedal after it. That can be very loud.

Full scale (0 dBFS) counts as 1 volt from the guitar. The real pedal turns the signal upside down; this one keeps it upright, so it
can be mixed with a dry track. No added latency is reported (the curve costs about half a sample).

## Build
```
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel 4
ctest --test-dir build -C Release --output-on-failure
```
GitHub Actions builds the Windows, Mac and Linux installers on every push. JUCE 8.0.12 is AGPLv3 or commercial; see juce.com. The
ASIO headers it carries have Steinberg's own terms. Fonts: Old Standard TT and Barlow, SIL Open Font License (texts in `assets`).

The shared Umberfield Uninstaller's product list here is version 1.0.5, which adds Impy.

## Bookends

The strip along the bottom puts the two amplifiers of Umberto's hand-built pedal around the whole plugin: a MOSFET booster with a
fixed 5k resistor in front and a Fetzer Valve JFET stage behind, with a volume knob ahead of the JFET. It is off by default and then a plain wire, so songs
saved before it sound the same. **Volume** at 0 dB is as loud as without Bookends; higher is louder and warmer. Switched on, the
two stages add about one sample of delay (0.02 ms), which is not reported to the host. Factory presets leave the strip as it is.
