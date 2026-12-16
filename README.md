# TOI-277b transit simulator

An interactive page that builds a synthetic light curve of the TOI-277b transit as [ExoClock](https://www.exoclock.space/) predicts it, and shows whether it would be detectable.

[![TOI-277b transit simulator](docs/screenshot.png)](https://isastro.github.io/toi277-sim/)

*Default view: night of 13 Dec 2026, transit at the ExoClock prediction; bins, gaps and companion star are off until you tick them.*

**Open it:** https://isastro.github.io/toi277-sim/ — the GitHub Pages link of this repository (`index.html`, one self-contained file, no install, works offline).

## Motivation
On 13 Dec 2026 I observed TOI-277b for the full window in which ExoClock predicts the transit (the original ephemeris shifted by the current O-C of +367 min). My light curve showed no transit: the transit SNR was 1.29, with a scatter of 5.6 ‰ per frame.

This simulator builds a synthetic light curve with the same cadence, noise, systematic errors, autofocus gaps and companion star as that night, places the transit where you choose, and shows the transit SNR a real transit would have given. It shows whether I should have seen the transit with my telescope.

## What you can change
- Cadence (10–300 s), random noise per frame (‰), size and kind of systematic error (slow wiggles, airmass trend, step at a meridian flip, steps at autofocus runs), transit depth (Rp/Rs)².
- Where the real transit is: at the ExoClock prediction (with the current O-C drift of +367 min), at the original ephemeris, or at a custom offset.
- The observing window (UTC).
- A nearby co-moving companion star (36.6 px / 17.2″ away, 1.41× brighter): aperture radius, sky-ring size and seeing.

## What it shows
- Frames, optional 10-minute bins, the simulated transit and the ExoClock prediction (curves can be hidden).
- Expected transit SNR, transit SNR at the predicted time and with the mid-time free, fitted depth, Δχ², best mid-time, and a mid-time search chart.
- Transit SNR is defined as ExoClock does: fitted depth (Rp/Rs)² divided by its error.

## What is ExoClock?
[ExoClock](https://www.exoclock.space/) is a project to monitor the ephemerides (predicted transit times) of transiting exoplanets, run by the Ariel Ephemerides Working Group. Its aim is to keep the transit times of the targets of ESA's [Ariel](https://www.cosmos.esa.int/web/ariel) space mission up to date, so that Ariel (planned to study about 1000 exoplanets) can schedule its observations efficiently.

## Model
- Planet parameters from ExoClock: P 3.993422 d, T0 2458704.5116 BJD_TDB, a/Rs 18.75, i 88.9°, Rp/Rs 0.0675.
- 4-coefficient limb darkening for TOI-277 in Luminance as computed by HOPS; transit shape checked against HOPS' pylightcurve (agreement better than 0.01 ‰).
- Fit: ExoClock transit shape with free depth plus a straight-line baseline (linear least squares).
- Companion: Moffat profile (β 2.66) with the width taken from the per-frame PSF of the night of 13 Dec 2026; sky = median of the sky ring with pixel noise. Calibrated on real frames of that night (sky leak at aperture 9 / 11 / 13 px: model 2.1 / 4.7 / 7.5 ‰, measured 2.4 / 5.2 / 8.1 ‰).
- Times are UTC on 13 Dec 2026; the ~1 min difference between BJD_TDB and UTC is ignored.

## License
Public domain: CC0 1.0 Universal, no rights reserved. See [LICENSE](LICENSE).

## Disclaimer
This is a vibe-coding project: the simulator was written with an AI coding assistant (Claude) in a conversation, not by a trained developer, and it has not been reviewed by anyone else. The model was checked against HOPS' transit model and against real frames of one night, but errors are possible. Use the results as an illustration, not as a scientific analysis.
