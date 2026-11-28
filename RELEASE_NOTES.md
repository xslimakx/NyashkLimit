## NyashkLimit 1.1.0

- New design in the style of the new NyashkEQ: flat dark panels instead of pink glass, the Inter font, thin ring knobs, neat buttons. All Nyashk plugins now look like one family.
- A calmer display: the output in grey-blue, what the limiter cuts in red, loudness in amber.
- Sound and all features unchanged.

## NyashkLimit 1.0.4

- No more random crackles caused by other copies of the plugin: the audio thread took a global lock (left over from the screenshot demo mode) shared by all copies. When Bitwig processed several tracks in parallel, one audio thread could wait for another and miss its deadline. The check is now lock-free. The audio thread also no longer waits for the GUI while it saves settings.

## NyashkLimit 1.0.3

- Several copies of the plugin in one project now open instantly: before, the second window took up to 1.5 s to open, and closing any window blocked the DAW for up to 1 s (a window waited for every window of our plugins in the process to close, not just its own). Because of this the first window in Bitwig could disappear for a second.

## NyashkLimit 1.0.2

- The top end is no longer dulled: with oversampling (2x–32x) or True Peak at 44.1 kHz it was ≈ −6 dB at 20 kHz and −0.7 dB at 18 kHz. Now flat up to 20 kHz in every mode.
- More accurate True Peak: the detector reads the highest frequencies too, the inter-sample peak counts for both neighbouring samples, 8x instead of 4x at 176–192 kHz.
- Vectorised oversampling filters: even with longer (better) filters it is faster than before (4x: 22x real time instead of 21x, 32x: 6x instead of 5x on one core).
- Protection against NaN / inf in the input and the sidechain. The latency is slightly higher (by 1–2 ms) and is reported to the host.

## NyashkLimit 1.0.1

- **A hot input keeps its shape:** when the input (with Gain) goes over 0 dB the display adds headroom above 0 (+3 / +6 / +9 ...), so the waveform is no longer a flat line at the top.
- **Gain reduction is shown where it happens:** the red band between the output and the input level is exactly what the limiter took away; the peak labels sit on its crests.
- **No more jitter:** the history scrolls smoothly and is no longer re-sampled every frame, so the waves and the GR labels stay still while they move.
- Smoother, anti-aliased curves.

## NyashkLimit 1.0.0

First release.

**Limiting**
- 8 styles.
- Look-ahead, attack, release and channel linking.
- True peak limiting with up to 32x oversampling.
- Output ceiling, Unity Gain and Audition.
- DC filter, external side chain and dither with noise shaping.

**Display and meters**
- Scrolling display with gain-reduction peak labels.
- K-System and loudness meters: M / S / I, LRA, targets.
- Compact view.

**Workflow**
- Presets, A/B, undo/redo.
