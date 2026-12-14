# LED strip thermometer

A micro:bit thermometer. The warmer it gets, the more LEDs light up, and the strip turns from blue to red.

- Connect a NeoPixel strip to pin **P0**. The code expects 10 LEDs.
- By default the strip covers 10 to 30 °C. Change `fromNum`, `toNum` and `numberOfLeds` at the top of `main.ts`.
- Press **A** to read the temperature on the micro:bit's own screen.

## Open it in MakeCode

1. Go to [makecode.microbit.org](https://makecode.microbit.org/).
2. Click **Import**, then **Import URL**.
3. Paste `https://github.com/adrian-sliacky-gymzv/led-strip-thermometer` and import it.
