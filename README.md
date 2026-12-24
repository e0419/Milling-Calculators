# Milling Calculators

A milling calculator that runs entirely in the browser: speeds and feeds, material removal rate, power, and finishing cusp height. It's a single HTML file with no dependencies.

## Use it

Just go to https://e0419.github.io/Milling-Calculators/

or

Open `index.html` in any modern browser. Values update as you type. The **Inch / Metric** switch at the top converts the values already entered.

## Speeds & feeds

Inputs: cutter profile, cutter diameter, effective teeth, axial depth and radial width of cut, workpiece material, plus either surface speed and chip load, or spindle speed and feed rate. Chip thinning compensation and spindle limits are optional.

Results: spindle speed, feed rate, material removal rate, net cutting power, estimated motor power, spindle torque and maximum chip thickness. When solving from spindle speed and feed, it also shows the resulting surface speed and chip load.

| Quantity | Formula |
|---|---|
| Spindle speed | `RPM = surface speed ÷ (π × Deff)`, in matching units |
| Feed rate | `RPM × effective teeth × chip load` |
| Material removal rate | `axial depth × radial width × feed` |
| Net cutting power | `MRR (in³/min) × unit horsepower`, shown in kW in metric mode |
| Motor power | `net power ÷ drive efficiency` |
| Spindle torque | `net power (hp) × 5252 ÷ RPM` in ft·lbf, shown in N·m in metric mode |

**Effective diameter.** A ball-nose or corner-radius tool cutting shallower than its corner radius `r` cuts at a smaller diameter:

```
Deff = D − 2r + 2·√(aₚ·(2r − aₚ))
```

You can also enter a custom effective diameter directly.

**Chip thinning.** Below half-diameter radial engagement, or when a rounded tool cuts shallower than its corner radius, the thickest part of the chip is thinner than the feed per tooth:

```
Radial factor      = 2·√(x·(1 − x)),  x = aₑ ÷ Deff    (1 when x ≥ 0.5)
Axial factor       = 2·√(y·(1 − y)),  y = aₚ ÷ 2r      (1 when aₚ ≥ r)
Max chip thickness = feed per tooth × radial factor × axial factor
```

The maximum chip thickness is always shown. Set **Chip thinning** to **Compensate** to treat the chip load you enter as the chip thickness to hold; the feed is raised to match. A custom effective diameter gets the radial factor only. Lead-angle thinning on face mills is not included.

**Spindle limits.** Enter any of maximum spindle speed, rated motor power and maximum spindle torque. The defaults are 15,000 RPM and 20 hp, with no torque limit; blank fields are not checked. Above the maximum speed, RPM is capped and the feed drops with it so chip load stays the same. If the cut needs more power or torque than the machine has, a warning says how much the material removal rate must drop. The power and torque limits together approximate the spindle curve (constant torque, then constant power); a real curve may dip below that at the ends.

**Material** sets the unit horsepower used for the power estimate. Pick one of the materials below, or choose **Custom unit horsepower** to type your own value (always in hp per in³/min, in both unit modes):

| Material | Source basis | hp/(in³/min) |
|---|---|---|
| A36 mild steel | Handbook · carbon steel, 85–200 HB | 0.88 |
| 6061 aluminum | Handbook · aluminum alloys | 0.256 |
| 65-45-12 ductile iron | TMX · ductile iron | 0.80 |
| Gray cast iron | TMX · cast iron below 200 HB | 0.67 |
| 304 / 316 stainless | Handbook · stainless, 135–275 HB | 1.12 |
| Steel, 35–40 HRC | Handbook · carbon, alloy, and tool steels | 1.20 |
| Brass | TMX · general brass | 0.33 |

These are milling averages for power at the cutter; drive efficiency is applied afterwards. Handbook values assume sharp tools. The Handbook lists motor power for an 80% efficient machine, so its values are multiplied by 0.8 here. TMX values are used as listed. Tool geometry, chip load, hardness and wear all change real power.

MRR assumes a rectangular cut section, so profile cuts and variable engagement will change the estimate. Very thin chips also take more power per volume than the table values assume.

## Cusp height

Inputs: ball-nose or corner-radius tool, diameter, corner radius, and the surface slope across the passes. Spacing can be given as XY stepover, Z stepdown, or distance along the surface.

It works in two directions:
- **Cusp height from spacing.** The cusp is measured perpendicular to the surface.
- **Spacing from target cusp.** A target of zero returns the widest spacing that leaves no theoretical cusp, which is the flat band `D − 2r` for a corner-radius tool on a flat floor.

On a flat floor, a ball nose of radius `r` at spacing `s` leaves:

```
h = r − √(r² − (s/2)²)
```

On a slope, each pass is placed tangent to the surface and the neighbouring tool outlines are intersected exactly, so no sampling error is involved. Spacing along the slope projects to XY by cos θ and to Z by sin θ. A to-scale plot shows the cut profile, the target surface and the spacing.

**Limits:** the cutter axis is vertical, the surface is locally flat, the passes are straight and parallel, and the slope is below 90°. Cusps taller than the corner radius are flagged. Tool tilt, surface curvature, runout and feed marks are not modelled.

## Sources

- [Machining Data Handbook, via Cutting Tool Engineering](https://ctemag.com/articles/new-mill/)
- [Efficiency basis of the Handbook values, Cutting Tool Engineering](https://ctemag.com/articles/face/)
- [TMX Cutting Tools milling catalog](https://kar.ca/pdf/catalog/en/2015_TMXCTCatalogIndexableRound_LoRes.pdf#page=71)
- [Sandvik Coromant milling formulas](https://www.sandvik.coromant.com/en-gb/knowledge/machining-formulas-definitions/milling-formulas-definitions)
- [HKUST cusp height and stepover geometry](https://mdmf.hkust.edu.hk/sites/default/files/2021-10/Machining%20Technology%20Seminar.pdf#page=11)

## License

[MIT](LICENSE)
