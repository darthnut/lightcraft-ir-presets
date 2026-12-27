# Changelog

## 1.3.0

- **For LightCraft 0.24.0 and newer, with Infrared camera look on.** 0.24.0 added a per-photo **Infrared camera
  look** (Profile section) that starts an IR raw from the colour the camera saw, as the presets assume. Tick it on
  each IR photo before applying a preset. The README's install and usage steps say so, and the IR playground and
  pull-request build instructions are gone now that the Channel Mixer is in LightCraft releases.
- **New preset: Amber Forest, Teal Sky** (Wild group): amber-gold foliage under a teal sky. Its mixer rows don't add
  up to 100 %, so the pick may refuse on some photos; see the README.
- **A guide to editing infrared photos in LightCraft** ([GUIDE.md](GUIDE.md)).
- **White Foliage, Gold Foliage, Mars Holiday and Day for Night re-fitted** for Infrared camera look. With it on,
  their old settings came out darker and duller, and Day for Night almost black. Their mixer rows still add up to
  100 %, so the pick is still guaranteed; Day for Night's tone curve is lighter. The other eleven are unchanged.
- **A new contact sheet** with all sixteen, rendered in LightCraft 0.24 with Infrared camera look on.

## 1.2.0

- **A download for each group:** `ir-presets-classic.lcpreset`, `ir-presets-wild.lcpreset` and
  `ir-presets-silly.lcpreset`, alongside the single presets and the file with all fifteen.
- **The preset list in the README is grouped** (Classic, Wild, Silly) with a download link for each group and each
  preset. The presets themselves are unchanged.

## 1.1.1

- **Hood River Pink is now Mt Hood Pink** (file `mt-hood-pink.lcpreset`). Same settings.

## 1.1.0

- **Presets replace each other cleanly.** Every preset now sets the same settings: the mixer, white balance and every
  tone and colour setting any preset uses, at zero when it doesn't use one. Before, a preset left behind whatever an
  earlier one set that it didn't: Day for Night's grading and darkening, Night Vision's vignette and grain, a picked
  preset's 2000 K under IR Mono. The no-pick presets now set the camera's own white balance.
- **No preset changes Exposure.** Day for Night got its darkness from Exposure −1.8, which stayed behind after
  switching and overwrote the Exposure you'd set after a pick. It's now dark through the tone curve and colour
  grading instead, at about the same brightness.

## 1.0.0

The first release: fifteen presets in three groups (Classic, Wild, Silly), as one file to install everything and
one file each, moved here from
[darthnut/lightcraft-ir-recipes](https://github.com/darthnut/lightcraft-ir-recipes), which keeps the browser
playground.

- Made for the Channel Mixer in [storytold/lightcraft#3579](https://github.com/storytold/lightcraft/pull/3579) as of
  its "Neutral picker keeps the spot's own brightness" change: the picker never changes Exposure, so after a pick
  you set Exposure yourself.
