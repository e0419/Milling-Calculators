# Milling Calculators

A milling calculator that runs entirely in the browser: speeds and feeds, drilling, material removal rate, power, and finishing cusp height. It's a single HTML file with no dependencies.

## Use it

Just go to https://e0419.github.io/Milling-Calculators/

or

Open `index.html` in any modern browser. Values update as you type. The **Inch / Metric** switch at the top converts the values already entered.

Speeds & feeds, Drilling and Cusp height are separate tabs. Each has its own link, such as https://e0419.github.io/Milling-Calculators/#drilling, and values are kept when you switch.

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
Lead factor        = sin(lead angle)                   (high feed / face mill only)
Max chip thickness = feed per tooth × radial factor × axial or lead factor
```

The maximum chip thickness is always shown. Set **Chip thinning** to **Compensate** to treat the chip load you enter as the chip thickness to hold; the feed is raised to match. A custom effective diameter gets the radial factor only.

**High feed / face mill.** This profile adds a lead angle, measured from the machined face: usually 10–15° for high feed, 45° for a common face mill and 90° for a square shoulder. Some catalogs measure from the other side and call a square shoulder 0°; for those, enter 90 minus the listed number. The cut must stay on the insert's straight angled edge. Enter the maker's effective diameter if it lists one. Power and torque are averages: upward thrust, insert entry shock and wear are not included.

**Spindle limits.** Seven spindles are built in and checked against their torque curves at the RPM in use. The Takumi is the default.

| Spindle | Drive | Rating | Power | Peak torque |
|---|---|---|---|---|
| Takumi 15000 RPM CT40 (FANUC αiL8/15000 motor) | Direct | Continuous | 15 kW (20.1 hp) | 95.5 N·m (70.4 ft·lbf) |
| | | S3-25% (about 25% of each cycle) | 18.5 kW (24.8 hp) | 143.6 N·m (105.9 ft·lbf) |
| Hurco VM20i/VM30i 12000 RPM CAT40 | Belt | Continuous | 11.2 kW (15 hp) | 61.4 N·m (45.3 ft·lbf) |
| | | 1 minute | 15 kW (20 hp) | 82 N·m (60.4 ft·lbf) |
| Hurco VMX6030i 12000 RPM CAT40 | Belt | Continuous | 11 kW (14.8 hp) | 116.7 N·m (86.1 ft·lbf) |
| | | 15 minutes | 15 kW (20 hp) | 198.9 N·m (146.7 ft·lbf) |
| Heller HF5500 13000 RPM HSK100 (HSU-SC100) | Direct | Continuous | 35 kW (46.9 hp) | 180 N·m (132.8 ft·lbf) |
| | | S6-40% (about 40% of each cycle) | 45 kW (60.3 hp) | 228 N·m (168.2 ft·lbf) |
| Kitamura Bridge 6G 12000 RPM CT50 | Gear | Continuous | 22 kW (29.5 hp) | 322.3 N·m (237.7 ft·lbf) |
| | | 15 minutes | 40 kW (53.6 hp) | 585.9 N·m (432.1 ft·lbf) |
| OKK VM76R 12000 RPM CT50, up to 1,200 RPM | Direct | Continuous | 15 kW (20.1 hp) | 204.5 N·m (150.8 ft·lbf) |
| | | 10 minutes | 22 kW (29.5 hp) | 300 N·m (221.3 ft·lbf) |
| OKK VM76R 12000 RPM CT50, above 1,200 RPM | Direct | Continuous | 25 kW (33.5 hp) | 119.3 N·m (88 ft·lbf) |
| | | 30 minutes | 30 kW (40.2 hp) | 143.2 N·m (105.6 ft·lbf) |
| SMART SM1370-50 6000 RPM CT50, up to 1,000 RPM | Gear | Continuous | 22 kW (29.5 hp) | 567 N·m (418.2 ft·lbf) |
| | | 30 minutes | 26 kW (34.9 hp) | 670.1 N·m (494.2 ft·lbf) |
| SMART SM1370-50 6000 RPM CT50, above 1,000 RPM | Gear | Continuous | 22 kW (29.5 hp) | 140.1 N·m (103.3 ft·lbf) |
| | | 30 minutes | 26 kW (34.9 hp) | 165.6 N·m (122.1 ft·lbf) |

The results show the load against both ratings, with a warning when either is exceeded. **Show torque curve** draws the selected spindle's torque and power curves with your cut marked on them; point at a curve to read the values at any speed.

- **Takumi:** from 3,000 to about 4,000 RPM torque is reduced and the spindle cannot reach full power. The 4,000 RPM corner is read from the chart.
- **Hurco VM20i/VM30i:** power falls in a straight line above 9,000 RPM, to about 8.7 kW continuous and 12.5 kW for 1 minute at 12,000 RPM. Those end values are read from the chart.
- **Hurco VMX6030i:** power falls in a straight line above 7,200 RPM, to about 3.6 kW continuous and 5.9 kW for 15 minutes at 12,000 RPM. Those end values are read from the chart. Its 1-minute rating of 18 kW (24 hp) is not used.
- **Heller HF5500:** full power is available from about 1,900 RPM to 13,000 RPM.
- **Kitamura Bridge 6G:** full power is available from 652 RPM to 12,000 RPM.
- **OKK VM76R:** two windings change over at 1,200 RPM, and the short-term rating changes from 10 to 30 minutes there. Full power is available from 2,000 to 7,000 RPM, then falls in a straight line to 15 kW continuous and 18 kW for 30 minutes at 12,000 RPM. The higher 25% ED and 50% ED torque ratings are not used.
- **SMART SM1370-50:** the low and high ranges change over at 1,000 RPM. Full power is available from 371 to 1,000 RPM and from 1,500 to 6,000 RPM; in between it drops to about 14.7 kW continuous and 17.3 kW for 30 minutes. The higher S3-25% rating (35 kW) is not used.

Choose **Other** to enter a maximum speed, rated motor power and maximum torque instead; blank fields are not checked. Those limits approximate a spindle as constant torque, then constant power, so a real curve may dip below them.

In every case RPM is capped at the maximum speed and the feed drops with it, so chip load stays the same.

**Drive efficiency** is the share of motor power that reaches the cutter. It is set by the drive type: 95% for direct drive, 90% for belt drive and 80% for a gearbox. These are typical figures, not maker's data. Built-in machines are locked to their drive type. For **Other**, pick the drive type and type over the percentage if you know your machine's figure.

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

## Drilling

Inputs: drill type, drill diameter, effective flutes, tip angle, optional existing hole, full-diameter depth, material, plus either surface speed and feed per revolution, or spindle speed and feed rate. The spindle, its limits and drive efficiency are shared with Speeds & feeds. **Show torque curve** marks the drill on that spindle's curves.

Results: spindle speed, feed rate, feed per flute, material removal rate, power, drill torque, spindle load, depth-to-diameter ratio, tip length, total Z depth to program and time in the cut.

The drill type fills in the flutes and tip angle, and both can be changed:

| Drill type | Effective flutes | Tip angle |
|---|---|---|
| Solid carbide (default) | 2 | 140° |
| Indexable, two insert | 1 | 180° (flat) |
| HSS twist drill | 2 | 118° |

| Quantity | Formula |
|---|---|
| Feed rate | `RPM × feed per revolution` |
| Feed per flute | `feed per revolution ÷ effective flutes` |
| Material removal rate | `π/4 × (drill diameter² − existing hole²) × feed rate` |
| Net cutting power | `MRR (in³/min) × drilling unit horsepower` |
| Tip length | `drill radius ÷ tan(tip angle ÷ 2)` |
| Total Z depth | `full-diameter depth + tip length` |
| Time in the cut | `(full-diameter depth + tip travel) ÷ feed rate` |

Drilling uses its own unit horsepower, as power at the cutter with a sharp drill:

| Material | Source basis | hp/(in³/min) |
|---|---|---|
| A36 mild steel | Carbon steel, 85–200 HB | 0.832 |
| 6061 aluminum | Aluminum alloys, 30–150 HB | 0.128 |
| 65-45-12 ductile iron | Cast irons, 110–190 HB | 0.768 |
| Gray cast iron | Cast irons, 110–190 HB | 0.768 |
| 304 / 316 stainless | Stainless, 135–275 HB | 0.896 |
| Steel, 35–40 HRC | Steels, 35–40 HRC | 1.088 |
| Brass | Copper alloys, 10–80 HRB | 0.384 |

The source table lists motor power at 80% efficiency for dull HSS drills, so its values are divided by 1.25 and multiplied by 0.8. A worn drill takes about 25% more. Tip angle does not change power or torque here. Thrust, indexable side load, chip packing, coolant, breakthrough, pecks and rapid moves are not included.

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
- [Hurco VM30i power and torque curve, Stone Machinery](https://stonemachinery.com/wp-content/uploads/2021/06/Hurco-VM30i-Machine-Overview-Power-and-Capacity.pdf)
- [Hurco VMX6030 spindle ratings, Hurco product catalog](https://cms.hurco.com/uploads/Hurco_Product_Catalog_1_48fa89a5ec.pdf#page=13)
- [Drilling unit power table, Enerpac](https://www.enerpac.com/en-us/training/e/cutting-technology)
- [Sandvik Coromant drilling formulas](https://www.sandvik.coromant.com/en-us/knowledge/machining-formulas-definitions/drilling-formulas-definitions)
- [Sandvik Coromant milling formulas](https://www.sandvik.coromant.com/en-gb/knowledge/machining-formulas-definitions/milling-formulas-definitions)
- [HKUST cusp height and stepover geometry](https://mdmf.hkust.edu.hk/sites/default/files/2021-10/Machining%20Technology%20Seminar.pdf#page=11)

## License

[MIT](LICENSE)
