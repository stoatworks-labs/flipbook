# Flipbook user guide

Flipbook is a sprite sheet player for [Resolume](https://resolume.com) Arena and Avenue, as a
pair of FFGL plugins, and the same thing again as an OpenFX plugin for Resolve, Nuke, Natron and
Vegas. Point it at a page of stills, tell it the grid, and it plays the cells as an animation.

![Nine copies of a burst on a ring, each one frame behind the last](hero.png)

*Nine copies on a ring with a one-frame stagger, so the burst travels round the circle and cools
as it goes.*

> **Before you rely on this:** it's verified offline and measured rather than asserted. The cell
> on screen matched an independent prediction at 23 sampled times across 5 configurations, in
> Loop, Ping-Pong, Once and a run that wraps off the end of the sheet. Every copy of 9, 8, 16 and
> 25 landed where the solver said, showing the frame the stagger said; a square cell stays square
> to within 2% at four aspect ratios; and no pixel of an interior cell carries any of its
> neighbour's colour under either filter. All 39 parameters change the picture.
>
> **From v1.0.11 it's been loaded into Resolume:** Arena 7.29 on macOS, where all 22 presets
> recall exactly and the transparency was measured, and Arena 7.27.1 on Windows with software
> rendering, where both plugins register and every control matches. Still open: how the parameter
> groups land in the inspector, whether Beat and Bar lock against a real transport, and how usable
> *Sheet From: Input Clip* is once a real clip transform is in the way. Try it on a spare layer
> first.
>
> This is **v1.0.11**, which hands Resolume straight colour from the generator, reads the input
> clip as a sheet without dimming it twice, and puts the presets in Resolume's own menu.
> v1.0.9's OpenFX build was the first to render on DaVinci Resolve's Fusion page, with Free
> playback running at the composition's frame rate and the generator moving; v1.0.8's failed every
> frame there. Only the Fusion page has been tried, not Resolve's Edit or Color page, Vegas, Nuke
> or Natron.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

---

## Installing

Drop both plugins into `~/Documents/Resolume Arena/Extra Effects` (or the Avenue equivalent) and
restart Resolume. macOS builds are signed and notarised; the Windows builds are unsigned, and only
the installer trips SmartScreen.

`example-sheet.png` in this folder is a 5×4 burst that ships with the repo. Load it, set Columns 5
and Rows 4, and it plays. That's the quickest way to prove the path works before you go looking
for your own material.

### OpenFX hosts

Copy `Flipbook.ofx.bundle` into `/Library/OFX/Plugins` (macOS),
`C:\Program Files\Common Files\OFX\Plugins` (Windows) or `/usr/OFX/Plugins`
(Linux). One bundle carries both plugins.

It isn't a reimplementation: the sheet decoding, the frame selection, the placement and the
parameter curves are the same source files. Only the per-pixel work is written twice, because the
FFGL build does that on the GPU.

There are two differences, both on purpose: **Sync offers Free and Manual only**, because OFX
carries no tempo, and there's **no "Sheet From: Input Clip"**, because an OFX host already has a
file browser and a media pool, so the mode has nothing to offer there.

---

## What it plays

Anything laid out on a uniform grid, which is most of what's out there.

- **VFX sheets:** explosions, muzzle flashes, impacts, smoke. Usually 5×5 or 8×8, and often on
  white or black rather than with an alpha channel, which is what the **Luma** key is for.
- **Game sprite sheets:** a character's walk, run and idle on separate rows. **Start Frame** and
  **Frame Count** pick out one run, so a 4-frame idle and an 8-frame run are two parameter sets on
  the same sheet.
- **Pixel art, kept as pixel art.** Set **Sampling** to Pixel and a 32 px sprite scales to a metre
  of LED wall with its edges intact.
- **Pages of whole frames:** rendered backdrops, geometric tiles. *Fit: Fill* covers the raster
  preserving the cell's aspect; *Stretch* maps one cell onto it exactly, which is right when the
  cells are already the output's shape.
- **Animated GIFs.** The file already knows its own frame count, so it brings its own grid and
  Columns and Rows are ignored.

## Two plugins

| | |
|---|---|
| **Flipbook** | A generator. The sheet over its own background. |
| **Flipbook Over** | An effect. The sheet over the incoming clip — or the incoming clip *as* the sheet. |

**"Sheet From: Input Clip" is the interesting half of the effect.** Point it at a clip that's
itself a sheet and Resolume's own media management does the file handling: the sheet lives in the
composition, moves with it, can be swapped from the deck, and can be a moving image rather than a
still.

What you give up is exactness. The host has already scaled the sheet into the layer's raster by
the time the plugin sees it, so the cell boundaries are only as true as the clip's transform. **Use
a file when the grid has to be right.**

---

## Why the loop point never drifts

The frame on screen is a **pure function of the clock**. Nothing is advanced, there's no counter,
and no state is carried between frames.

That matters more than it sounds. Twelve frames at twelve frames a second is one second of
animation, and if you've cued that against a bar you expect the loop to land on the bar line
every time. A player that advanced a counter once per rendered frame would instead run at whatever
rate Resolume managed that night: fine in the preview, a quarter of a frame short per bar once
the show gets heavy, and visibly adrift by the end of the track.

The same property is why *Sync: Beat* and *Sync: Bar* are one line rather than a second code path.

---

## The controls

**Sheet:** the file, `Columns` × `Rows`, and which cells to play. **Start Frame** is the first
cell, counting left to right then top to bottom from 0. **Frame Count** is how many, with **0
meaning "to the end of the sheet"**. A run is allowed to pass the last cell and come round to the
first, which is what a sheet whose animation straddles the last row needs. **Sampling** is Smooth
(bilinear) or Pixel (nearest).

**Playback:** **Rate** in frames per second, or per beat or per bar under those Sync modes.
**Mode** is Loop, Ping-Pong or Once. **Sync: Manual** ignores the clock entirely and lets **Phase**
drive the sequence, which is the mode for keyframing against an edit. **Reset** restarts the run,
which is what *Once* wants.

**Layout:** **Fit** decides what "actual size" means for this sheet: *Native* keeps the cell's own
proportions on the frame's short edge, *Fill Frame* covers the raster and crops, *Stretch* maps one
cell onto the raster exactly. **Scale** then multiplies whichever it was, so 1.0 always means "the
size Fit said".

**Copies:** up to 64, arranged in a Grid, a Ring or a Scatter. **Stagger** offsets each copy's
position in the run by a fixed number of frames, which turns a field of sprites into a chase
travelling through them. **It's the control worth finding first.**

**Key:** how the background comes off:

| | |
| --- | --- |
| **Alpha** | Trusts the file. Right for almost every PNG. |
| **Luma** | Removes what matches the key colour's *brightness* — the white-backed JPEG sheets VFX packs ship as. |
| **Colour** | Removes what matches the key colour itself — a pixel-art sheet's one flat backdrop. |
| **None** | The whole cell, opaque. |

**Opacity** fades the sprites. On **Flipbook Over** it's called **Sprite Opacity**, because Arena
puts an Opacity of its own on every effect, which fades the whole effect against the clip, and a
plugin control with the same name can't be reached past it. The generator keeps the name Opacity.

---

## Presets in Resolume's own menu

From v1.0.11 the presets are also in **Resolume's own preset menu**, the dropdown at the top of the
panel, on both plugins. There's nothing to install: the first time Arena or Avenue loads Flipbook,
it writes them into `Documents/Resolume Arena/Presets/Sources/SW Flipbook/` and
`Presets/Video Effects/SW Flipbook Over/`, before Resolume reads those folders.

| Preset | What it is |
|---|---|
| As Exported, Full Frame, One Shot, Swarm, Carousel, Pixel Nine, Ghost | The Preset control's seven |
| Silhouette | The sprites in solid black, soft edges and all, for a bright layer underneath |
| Green Screen | A colour key on a chroma-green backdrop; a soft glow rendered over green keeps a green fringe, because there's no spill suppression |
| Wallpaper | Thirty copies on a grid, each a frame behind the last |
| Pixel Field | Pixel Nine's nearest-neighbour look, twenty-five copies scattered |

The seven from the Preset control also set the Preset control, so the two always agree. Like it,
none of them touches the sheet (the file, Sheet From, Columns, Rows, Start Frame, Frame Count),
Position, the flips, Seed, Sync, Phase or Mix, and on Flipbook Over they leave Arena's Opacity alone
too.

They're ordinary Resolume presets. Flipbook only replaces one it wrote and you haven't changed:
edit one and yours stays, and delete one and it stays gone. Delete the whole folder to get them all
back. Set `STOATWORKS_ARENA_PRESETS=off` in the environment to stop it writing anything.

---

## If it looks wrong

**A sliver of the neighbouring cell down one edge.** The grid doesn't divide the sheet exactly.
The log records this (see below).

**Nothing appears and nothing errored.** A sheet that wouldn't load looks, from the outside,
just like a plugin that does nothing. Check the log; it names the file and why.

**Pixel art is blurry.** Sampling is Smooth. Set it to Pixel.

**The animation plays the wrong frames.** Start Frame counts from 0, left to right then top to
bottom, and Frame Count of 0 means "to the end".

**Copies all show the same frame.** Stagger is 0. That's the control that turns a field into a
chase.

**Soft edges look dark and thin, or a half-transparent background looks too faint.** Fixed in
v1.0.11. Arena reads a generator's pixels as straight colour and Flipbook handed it premultiplied
ones, so the alpha was applied twice: a 50% Background Alpha came out a quarter. Flipbook Over had
the same fault with **Sheet From: Input Clip**, where it also kept the Colour and Luma keys off the
clip's soft edges. Sprites from a file over the incoming clip were always right.

---

## Diagnostics

```
~/Library/Logs/flipbook/flipbook.YYYY-MM-DD.log
```

It records which file wouldn't load and why, and when the grid doesn't divide the sheet
exactly, which is the usual reason a sprite plays with a sliver of its neighbour down one edge.
