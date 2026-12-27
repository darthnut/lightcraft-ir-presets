# Editing infrared photos in LightCraft

A guide to turning an infrared raw into a finished photo in [LightCraft](https://github.com/storytold/lightcraft):
from the red mess the camera records to a classic blue-sky IR look, and from there to false colour or black and
white. It uses the **Channel Mixer** (LightCraft 0.23.0 and newer) and the **Infrared camera look** (0.24.0 and
newer).

The [presets](README.md) in this repo are shortcuts to the looks below. This guide explains what they do, so you can
adjust them or build your own.

## What you need

- **LightCraft 0.24.0 or newer.** Look for a **Channel Mixer** section near the bottom of the Edit panel, just above
  **Calibration**, and an **Infrared camera look** checkbox in the **Profile** section. If either is missing, your
  LightCraft is too old.
- **Raw files.** Shoot raw. A JPEG has the camera's white balance and colour already baked in, and IR pushes those so
  far that there's little left to work with. Keep the camera's own raw format (ARW, NEF, CR3, RAF and the like):
  Infrared camera look isn't offered for DNGs, and LightCraft won't convert a photo that uses it to DNG.
- **An infrared-converted camera, or an IR filter on the lens.** Everything here applies to any filter that lets
  some visible light through (roughly 550–720 nm) and to full-spectrum cameras behind such a filter. At 830–850 nm
  and beyond there's almost no colour left: skip to [Black and white](#black-and-white).

## Why an IR raw looks red, and why white balance can't fix it

An infrared photo records mostly near-infrared light, which the sensor's red, green and blue pixels all see, plus a
little visible light that depends on the filter. Foliage reflects infrared very strongly, so it comes out bright.
Blue sky reflects very little, so it comes out dark. Most of the signal lands in the red channel. So the raw opens as
a mostly red or magenta picture.

White balance can only scale each channel up or down. It can't move one channel's signal into another. Even at its
lowest (2000 K), LightCraft's white balance leaves most IR photos too red or too pink. The classic IR look also
needs blue sky, which means taking the little colour difference there is between sky and foliage and *swapping* it:
the job of a channel mixer.

## The two-minute workflow

This gives the classic look: white or pale-gold foliage under a blue sky.

1. **Import and open the photo.** Leave white balance alone for now.
2. **Turn on Infrared camera look** in the **Profile** section. LightCraft colours these raws with a look fitted to the
   JPEG preview the camera saved inside the file, but it normally refuses a fit as extreme as an IR camera's and falls
   back to a plain one, which leaves the photo very red. With Infrared camera look on, it uses the fit, so the photo
   starts much closer to what you saw on the camera's screen. It belongs to the photo, so turn it on for each IR photo.
3. **Open the Channel Mixer section** in the Edit panel.
4. **Click the picker** (the eyedropper at the top of the section), then **click some bright foliage**: leafy trees or
   sunlit grass. LightCraft sets the mixer so that spot comes out neutral grey and the whole photo turns roughly
   colourless.
5. **Click Swap Red and Blue.** The sky turns blue and the foliage stays white or picks up a pale gold.
6. **Set Exposure.** The picker keeps the spot's brightness. When a strong mix has to be scaled down to fit the
   sliders' ±200 % range, it says so ("Darker by 0.6 EV…"): raise Exposure by about that much. Or press Auto Tone,
   which measures the photo after the Channel Mixer.

That's the whole basic edit. Everything below is fine-tuning.

**Picking something else.** The picker makes *whatever you click* neutral. Picking foliage gives white trees. Picking
something that really is grey or white, like snow, cloud or concrete, keeps more of the false colour in the
foliage, usually gold, pink or orange depending on the filter. Try both on the same photo: it's one click each.
After a pick, Swap Red and Blue still works the same way.

## Fine-tuning with the Channel Mixer

The mixer has three groups of sliders: **Red Output**, **Green Output** and **Blue Output**. Each group says how
much of the original red, green and blue goes into that output channel. At the start (no mix), Red Output is 100 %
Red, 0 % Green, 0 % Blue, and so on. **Swap Red and Blue** simply sets Red Output to 100 % Blue and Blue Output to
100 % Red.

In an IR photo the original **Red** channel carries most of the infrared, so it's brightest in foliage. The original
**Blue** carries the most of what little visible light got through, so it's relatively strongest in the sky. That
gives a way to read any slider: more original Red in an output colours the *foliage* with that output's colour;
more original Blue colours the *sky* with it. For example, after a swap, adding some **Red** to **Green Output** sends
foliage from pink toward gold; adding **Blue** to **Green Output** pushes the sky from blue toward cyan.

Three rules of thumb:

- **Keep each output's three sliders adding up to about 100 %.** Then whites stay white. A row that adds up to more
  makes that colour stronger everywhere; less makes it weaker.
- **Negative values are fine, and needed for false colour.** They're how you take one channel's signal *out* of
  another.
- **Pick again after big changes.** If you've wandered off and the whites aren't white any more, click the picker
  and click your neutral spot again. It rescales the mixer you've built instead of starting over.

## Shaping the colours

Once the mixer has done the big move, use the regular tools:

- **Color Mixer (HSL)**: change one hue at a time. Turn gold foliage more yellow, darken just the blue sky, or calm a
  cyan cast in the water.
- **Calibration**: subtle global shifts of the red, green and blue primaries. Small moves here can pull sky from cyan
  to a deeper blue without touching foliage much.
- **Color Grading**: split-tone the shadows and highlights, for example cool shadows and warm highlights for a
  film-like IR look.
- **Vibrance and Saturation**: IR photos often look best a little less saturated than you'd think.

## False colour

False-colour looks send foliage and sky to new hues: red foliage in the style of Kodak Aerochrome film, teal
forests, magenta landscapes. They all come from the Channel Mixer, with bigger and more negative values than a swap
needs. The easiest way in is to start from one of the [Wild presets](README.md#ir-recipes-2--wild), pick a neutral
spot, then nudge the sliders and watch where the foliage goes.

To build one from scratch, use the rule from the last section: original Red paints the foliage, original Blue paints
the sky. Decide which output colours you want each in, move the sliders, then pick a neutral spot so the whites stay
white. The pick rescales the whole mixer, so expect to go back and forth a few times.

For reference, these are the mixer settings of some of the presets, with Infrared camera look on, each followed by a
pick on snow or cloud:

| Preset | Red Output (R / G / B) | Green Output (R / G / B) | Blue Output (R / G / B) |
| --- | --- | --- | --- |
| Classic Swap | 0 / 0 / 100 | 0 / 100 / 0 | 100 / 0 / 0 |
| Gold Foliage, Blue Sky | 48 / −41 / 93 | 140 / −42 / 2 | 200 / 77 / −177 |
| Teal Forest, Orange Sky | 80 / 90 / −70 | 10 / −10 / 100 | −150 / 50 / 200 |
| Lava Fields | 80 / −30 / 50 | −70 / 100 / 70 | 130 / 50 / −80 |
| Alien Planet | 0 / 20 / 80 | 130 / 110 / −140 | 30 / −10 / 80 |

They were fitted on one 590 nm camera, so on yours the same numbers may land on a different hue: treat them as
starting points.

## Black and white

Infrared black and white is the easiest IR edit and works at any filter: foliage glows white, the sky goes nearly
black, and haze disappears.

1. Turn the photo black and white (the **B&W** button at the top of the Edit panel, next to Auto).
2. In the Channel Mixer, choose which channel the picture is built from. The red channel usually has the most
   infrared and the most contrast; green and blue are softer. For a red-only source, set **Red Output**,
   **Green Output** and **Blue Output** each to 100 % Red and 0 % Green and Blue.
3. Add Contrast or Clarity for punch, or negative Clarity for the soft glow that IR film was known for.

At 830–850 nm the photo is already almost colourless, so a plain B&W conversion is usually all you need.

## Filters and cameras

Each filter and sensor gives a different starting point, so the same settings land differently on different
cameras. As a rough guide:

| Filter | What you get | Good starting point |
| --- | --- | --- |
| 550–590 nm | The most colour: strong swaps, gold or pink foliage | Picker + swap, then the Wild presets |
| 630–665 nm | Less colour; pale gold or white foliage | Picker + swap |
| 720 nm | Little colour: classic white foliage, blue sky | Picker on foliage + swap, then Color Mixer |
| 830–850 nm and beyond | Essentially monochrome | Black and white |

These are general tendencies. Your sensor and the light on the day matter just as much.

## Problems you might meet

- **Everything is far too red, or the presets don't look like their descriptions.** Infrared camera look is
  probably off: tick it in the **Profile** section. If the box isn't there, the photo is a DNG, or an imported camera
  profile (DCP) is chosen in Profile.
- **"This spot can't be made neutral: pick a brighter, less saturated area."** The spot is too dark, or one of its
  channels is almost empty. Pick something brighter: sunlit foliage, a cloud, a pale wall. On very red raws it
  helps to set white balance to its lowest Temperature (2000 K) first. The pick cancels white balance anyway, so this
  doesn't change the final colours.
- **The photo went dark after a pick.** The mix was scaled down to fit. Raise Exposure by the amount the message
  showed, or use Auto Tone.
- **A bright or coloured spot in the middle of the frame.** That's a lens *hot spot*: some lenses reflect infrared
  inside the barrel. It isn't something the editor causes. A Radial Gradient mask with lowered Exposure and
  Saturation can hide a mild one; a strong one needs a different lens or aperture.
- **Swap Red and Blue gave a strange colour cast.** Swap works best after a neutral pick. Undo, pick first, then swap.

## Saving your look

When you've got a look you like, save it as your own preset with **Create Preset…** in the **Presets** panel (Ctrl+Shift+P). Leave the pick to later:
when you apply the preset to another photo, click the picker on that photo's own foliage or neutral spot, since every
photo's light is different.

If you've worked out IR mixer settings you'd like to share, [send them in](../../issues/new?template=share-recipe.yml).
Good ones may become presets here, credited.

---

Made by darthnut with Claude (Anthropic). Licensed MIT or Apache-2.0, like the rest of this repo.
