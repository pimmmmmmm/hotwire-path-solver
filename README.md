# Hot-wire path solver

Single-file prototype (open `index.html` in a browser, no build step) that works backwards from a target form to a hot-wire path and a current profile for fused-nylon forms.

- Elastic net fitted to the target volume, then moved onto the medial axis
- Forward model: fused radius `r = 1.6 mm/A * I * sqrt(t / 90 s) * (nylon / 80 %)`, current limited to 4 to 14 A
- Reports volume match (IoU), overgrown and undergrown share, and the current along the wire
- Copy the wire path as CSV (x, y, z, current)

The growth constants are placeholders. They need fitting to measured samples.

Author: Pim Brueren
