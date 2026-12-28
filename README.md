# Orbit

A dual-engine granular effect. Two orbiting grain engines read from a
rolling buffer of your audio, modulate and chop it, and feed each other
through cross-feedback. You play it by dragging the orbits around the
canvas.

By Joel Eaton.

macOS on Apple Silicon (M1/M2/M3/M4), macOS 11 or later.
Ships as **Audio Unit**, **VST3** and **Standalone**.

---

## Download

Get the latest version from **[Releases](https://github.com/joeleaton/orbit/releases/latest)**.

Direct link to the current version:
**[Orbit-1.2.1.zip](https://github.com/joeleaton/orbit/releases/download/v1.2.1/Orbit-1.2.1.zip)**

Unzip it and follow the install steps below (they're also in the bundled README).

---

## Documentation

- **[User Guide](docs/USER_GUIDE.md):** first five minutes, the
  interface, playing the canvas, gravity wells, sound-design recipes,
  troubleshooting.
- **[Reference](docs/REFERENCE.md):** every parameter with ranges and
  defaults, DSP details, canvas mappings, factory presets, changelog.

---

## What's new in 1.2.1

- **Pan Mod now moves the sound.** Each engine drifts slowly between the centre and one side: negative goes left, positive goes right, and higher settings travel further. The ring on the canvas moves in time with it. Before, Pan Mod only moved the graphics.
- **Pan Mod arc fixed.** The dashed arc around each ring now shows the correct side.

**Updating from 1.2:** the factory presets all use Pan Mod, so they now have gentle stereo movement. Set Pan Mod to 0 for the previous sound.

### Also new since 1.1

- **Gravity wells you can hear.** Wells now pull on the grains as well as the graphics. Place one above an orbit to bend its pitch up, below to bend it down, or to the side to pull its panning and Position. Closer wells pull harder, and **Bypassed** switches the effect off.
- **Position responds straight away.** Drag a ring and you hear the new spot in the buffer at once, at any grain size. Before, it could take half a minute or more to get there.
- **Chops lock to the bar.** While your DAW is playing, the gate stays on the beat grid wherever you press play, including loops and odd time signatures. Freq and Jitter still run free of the tempo, so the grains can speed up and slow down against the locked chops.
- **Fuller Dry/Wet.** The blend is now equal-power with a louder wet signal, and the output is soft-clipped.
- **Fewer clicks.** Grains no longer click when they meet the point where new audio is being recorded.

**Updating from 1.1:** existing projects may sound different. The wet signal is up to 6 dB louder, presets now start at their saved Position, and any gravity wells you've placed will affect the sound.

---

## Install (short version)

Unzip `Orbit-1.2.1.zip` and drag from its `Plug-ins/` folder:

- `Orbit.component` → `~/Library/Audio/Plug-Ins/Components/` (Logic, MainStage, GarageBand)
- `Orbit.vst3` → `~/Library/Audio/Plug-Ins/VST3/` (Ableton Live, Cubase, Reaper, Bitwig, Studio One, …)
- `Orbit.app` → `/Applications` (Standalone, no DAW needed)

### First-run gotcha (important)

Orbit is ad-hoc signed, so macOS marks it as quarantined. **The
plug-ins will silently fail to load in your DAW** until you remove the
quarantine flag. In Terminal, after copying the files into place:

```
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/Orbit.component
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/Orbit.vst3
xattr -dr com.apple.quarantine /Applications/Orbit.app
```

For the Standalone you can instead use
**System Settings → Privacy & Security → Open Anyway** after the first
launch attempt is refused. Plug-in bundles don't get that prompt, so
the `xattr` command is the only fix for those.

---

## Credits

- DSP, UI, plug-in: Joel Eaton.
- Built with [JUCE](https://juce.com).
