# One slice, any tilt

An interactive page that explains why light scattering from a red blood cell can be
computed on a 2D slice, for light arriving from any direction, when the cell itself is
a 3D object.

**Open the page:** https://provodavis.github.io/one-slice-any-tilt/

The page is one file, `index.html`. It also works offline: download it and open it in
any browser.

## The question

A model red blood cell is about 8 µm across, roughly eight to sixteen wavelengths of
red or near-infrared light in blood plasma. A full 3D finite-element simulation of
the light it scatters needs about ten million unknowns, and the average over all
orientations of the cell needs many directions of the light. That is too expensive.

The same problem can be solved on a 2D slice through the cell's axis, at a small
fraction of the cost. It is not obvious why this is allowed, because light arriving at
an angle does not share the cell's symmetry. This page shows why it works.

## The answer in brief

Seen face-on, the model cell is a circle: its biconcave outline turned around an axis.

1. Walk around any ring that circles the axis. The incoming light rises and falls in a
   pattern that returns to its starting value after each full turn.
2. Any such pattern is a sum of simple ones (harmonics): the same all the way round,
   up and down once per turn, twice per turn, and so on. For a plane wave the amounts
   are Bessel functions.
3. Because the cell is round, each harmonic scatters only into the same harmonic.
   Maxwell's equations split into one separate equation per harmonic, with only the
   distance from the axis and the height left in it. That is a 2D problem.
4. Adding the solved harmonics gives the full 3D field.
5. Tilting the light changes how much of each harmonic is present. It changes the source
   in each harmonic's equation but not the operator, so the costly part of each solve
   is done once per wavelength and reused for every direction.

## What is on the page

- **Figure 1:** the cell in side view and top view, with the tilted wave moving
  across it and the coordinates drawn in.
- **Figure 2:** the light's field around a ring, and the sum of harmonics converging
  to it as more are kept.
- **Figure 3:** how much of each harmonic the light contains, with sliders for the
  tilt, the ring radius and the number of harmonics kept.
- **Figure 4:** the field as a sum of known patterns around the axis times unknown
  fields on the slice.
- Nine numbered equations, each placed beside the figure it describes, with
  click-to-expand derivations for the steps that are usually skipped.

## Limits

The method holds only while the cell is round seen face-on. A swollen, cup-shaped cell
still qualifies. Oval, spiky or bent cells, or cells touching each other, need a full
3D model.

The figures follow one fixed direction of the electric field. A solver works with field
components along, around and outward from the axis, which moves each harmonic number
up or down by one. The page notes this where it matters.

## Details

- The cell outline is the measured average shape of Evans and Fung (1972): diameter
  7.82 µm, thickness 0.81 µm at the centre and 2.57 µm at the rim.
- Wave numbers use a refractive index of 1.345 for blood plasma.
- The page needs no installation and no data files. It loads its fonts from Google
  Fonts and falls back to system fonts without a connection.

## Background

The page was written at Brigham Young University (Department of Physics and Astronomy)
while planning simulations of how red blood cells scatter light. It was built with
Claude, Anthropic's AI model, in conversation with Robert Davis: the explanations
were revised until each step could be followed without gaps.
